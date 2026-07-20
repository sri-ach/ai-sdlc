# Transactional Outbox — Go Examples

Concrete example using `database/sql` for an order-processing service. For the pattern overview, decision tree, and common mistakes, see the parent [SKILL.md](../SKILL.md) — this file only covers language-specific code.

## Domain Models

```go
type OrderStatus string

const (
    OrderStatusPending   OrderStatus = "PENDING"
    OrderStatusConfirmed OrderStatus = "CONFIRMED"
    OrderStatusCancelled OrderStatus = "CANCELLED"
)

type Order struct {
    OrderID     uuid.UUID
    CustomerID  uuid.UUID
    TotalAmount float64
    Status      OrderStatus
}

// OutboxEvent is a row written in the SAME transaction as the domain change.
type OutboxEvent struct {
    ID            uuid.UUID
    AggregateType string
    AggregateID   uuid.UUID
    EventType     string
    Payload       []byte // JSON-encoded
    Topic         string
    CreatedAt     time.Time
    ProcessedAt   *time.Time
}
```

## WRONG: dual-write problem

```go
func CreateOrder(ctx context.Context, db *sql.DB, broker MessageBroker, customerID uuid.UUID, total float64) (uuid.UUID, error) {
    order := Order{OrderID: uuid.New(), CustomerID: customerID, TotalAmount: total, Status: OrderStatusPending}

    // Step 1: commit the database write
    if _, err := db.ExecContext(ctx,
        `INSERT INTO orders (order_id, customer_id, total_amount, status) VALUES ($1, $2, $3, $4)`,
        order.OrderID, order.CustomerID, order.TotalAmount, order.Status,
    ); err != nil {
        return uuid.Nil, err
    }
    // Transaction already committed here!

    // Step 2: separate operation - if this fails, the order exists with no event
    payload, _ := json.Marshal(order)
    if err := broker.Publish("orders", payload); err != nil {
        log.Printf("failed to publish order event: %v", err) // too late to roll back
    }

    return order.OrderID, nil
}
```

## CORRECT: write the domain row + outbox row atomically

```go
type OrderRepository struct {
    db *sql.DB
}

func (r *OrderRepository) CreateOrder(ctx context.Context, customerID uuid.UUID, total float64) (uuid.UUID, error) {
    order := Order{OrderID: uuid.New(), CustomerID: customerID, TotalAmount: total, Status: OrderStatusPending}

    tx, err := r.db.BeginTx(ctx, nil)
    if err != nil {
        return uuid.Nil, err
    }
    defer tx.Rollback() // no-op once Commit succeeds; covers early returns/panics

    if _, err := tx.ExecContext(ctx,
        `INSERT INTO orders (order_id, customer_id, total_amount, status) VALUES ($1, $2, $3, $4)`,
        order.OrderID, order.CustomerID, order.TotalAmount, order.Status,
    ); err != nil {
        return uuid.Nil, err
    }

    payload, err := json.Marshal(order)
    if err != nil {
        return uuid.Nil, err
    }
    if _, err := tx.ExecContext(ctx,
        `INSERT INTO transaction_outbox (id, aggregate_type, aggregate_id, event_type, payload, topic)
         VALUES ($1, $2, $3, $4, $5, $6)`,
        uuid.New(), "order", order.OrderID, "CREATED", payload, "orders",
    ); err != nil {
        return uuid.Nil, err
    }

    if err := tx.Commit(); err != nil {
        return uuid.Nil, err
    }
    // Both inserts commit together, or neither does.

    return order.OrderID, nil
}

func (r *OrderRepository) CancelOrder(ctx context.Context, orderID uuid.UUID) error {
    tx, err := r.db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    defer tx.Rollback()

    if _, err := tx.ExecContext(ctx,
        `UPDATE orders SET status = $1 WHERE order_id = $2`, OrderStatusCancelled, orderID,
    ); err != nil {
        return err
    }

    payload, _ := json.Marshal(map[string]string{"order_id": orderID.String(), "status": string(OrderStatusCancelled)})
    if _, err := tx.ExecContext(ctx,
        `INSERT INTO transaction_outbox (id, aggregate_type, aggregate_id, event_type, payload, topic)
         VALUES ($1, $2, $3, $4, $5, $6)`,
        uuid.New(), "order", orderID, "CANCELLED", payload, "orders",
    ); err != nil {
        return err
    }

    return tx.Commit()
}
```

## Relay process: poll the outbox and publish

```go
func RelayOutboxEvents(ctx context.Context, db *sql.DB, broker MessageBroker, batchSize int) {
    ticker := time.NewTicker(time.Second)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            relayBatch(ctx, db, broker, batchSize)
        }
    }
}

func relayBatch(ctx context.Context, db *sql.DB, broker MessageBroker, batchSize int) {
    rows, err := db.QueryContext(ctx,
        `SELECT id, topic, payload FROM transaction_outbox WHERE processed_at IS NULL LIMIT $1`, batchSize)
    if err != nil {
        log.Printf("failed to query outbox: %v", err)
        return
    }
    defer rows.Close()

    for rows.Next() {
        var id uuid.UUID
        var topic string
        var payload []byte
        if err := rows.Scan(&id, &topic, &payload); err != nil {
            continue
        }

        if err := broker.Publish(topic, payload); err != nil {
            log.Printf("failed to publish outbox event %s: %v", id, err) // retried next poll
            continue
        }

        if _, err := db.ExecContext(ctx,
            `UPDATE transaction_outbox SET processed_at = now() WHERE id = $1`, id,
        ); err != nil {
            log.Printf("failed to mark outbox event %s processed: %v", id, err)
        }
    }
}
```

## Testing Patterns

```go
func TestCreateOrder_WritesDomainRowAndOutboxRow(t *testing.T) {
    db := setupTestDB(t) // e.g. sqlite in-memory or testcontainers Postgres
    repo := &OrderRepository{db: db}

    orderID, err := repo.CreateOrder(context.Background(), uuid.New(), 42.0)
    require.NoError(t, err)

    var count int
    err = db.QueryRow(`SELECT COUNT(*) FROM transaction_outbox WHERE aggregate_id = $1`, orderID).Scan(&count)
    require.NoError(t, err)
    require.Equal(t, 1, count)
}

func TestCreateOrder_RollsBackBothOnFailure(t *testing.T) {
    db := setupFailingOutboxInsertDB(t) // fails the second INSERT
    repo := &OrderRepository{db: db}

    _, err := repo.CreateOrder(context.Background(), uuid.New(), 42.0)
    require.Error(t, err)

    var count int
    err = db.QueryRow(`SELECT COUNT(*) FROM orders`).Scan(&count)
    require.NoError(t, err)
    require.Equal(t, 0, count) // order insert rolled back too
}
```

## Go-Specific Tips
- Use `*sql.Tx` (or your ORM's transaction handle, e.g. GORM's `db.Transaction(...)`) so both inserts share one commit/rollback.
- `defer tx.Rollback()` right after `BeginTx` is a safe no-op once `tx.Commit()` succeeds, and guarantees rollback on any early return or panic.
- Run the relay as its own goroutine/binary or a `cron`-triggered job — never inline with request handling.
- Marshal the event payload to `[]byte` (JSON) before writing it in the same transaction as the domain row.
