# Database Retry — Go Examples

Concrete example using `database/sql`. For the pattern overview, exception classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: no retry around the query

```go
type Repository struct {
    db *sql.DB
}

func (r *Repository) Execute(ctx context.Context, fn func(*sql.Tx) error) error {
    tx, err := r.db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    defer tx.Rollback()

    // ❌ Any dropped connection here is a hard failure for every caller
    if err := fn(tx); err != nil {
        return err
    }
    return tx.Commit()
}
```

## CORRECT: retry wrapper around the gateway method

```go
import (
    "context"
    "database/sql"
    "database/sql/driver"
    "errors"
    "log/slog"
    "net"
    "time"
)

const (
    maxRetries = 3
    baseDelay  = 500 * time.Millisecond
)

var ErrRetryExhausted = errors.New("db retry: exhausted retries due to connection issues")

// isTransient classifies connection-level failures as retriable.
// Constraint violations and business errors are NOT included here.
func isTransient(err error) bool {
    if errors.Is(err, driver.ErrBadConn) {
        return true
    }
    var netErr net.Error
    if errors.As(err, &netErr) && netErr.Timeout() {
        return true
    }
    return false
}

type Repository struct {
    db     *sql.DB
    logger *slog.Logger
}

func (r *Repository) Execute(ctx context.Context, fn func(*sql.Tx) error) error {
    var lastErr error

    for attempt := 1; attempt <= maxRetries; attempt++ {
        err := r.tryOnce(ctx, fn)
        if err == nil {
            return nil
        }
        if !isTransient(err) {
            return err // permanent error - propagate immediately
        }

        lastErr = err
        if attempt < maxRetries {
            r.logger.Warn("db connection error, retrying", "attempt", attempt, "max_retries", maxRetries)
            time.Sleep(baseDelay * time.Duration(1<<attempt)) // 1s, 2s, ...
        }
    }
    return errors.Join(ErrRetryExhausted, lastErr)
}

func (r *Repository) tryOnce(ctx context.Context, fn func(*sql.Tx) error) error {
    tx, err := r.db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    defer tx.Rollback() // no-op once Commit succeeds

    if err := fn(tx); err != nil {
        return err
    }
    return tx.Commit()
}
```

**Domain repositories delegate via closures — no retry needed there:**

```go
type OrderRepository struct {
    repo *Repository
}

func (r *OrderRepository) CreateOrder(ctx context.Context, customerID uuid.UUID, total float64) (uuid.UUID, error) {
    orderID := uuid.New()

    err := r.repo.Execute(ctx, func(tx *sql.Tx) error {
        _, err := tx.ExecContext(ctx,
            `INSERT INTO orders (order_id, customer_id, total_amount) VALUES ($1, $2, $3)`,
            orderID, customerID, total,
        )
        return err
    }) // ✅ retry is inside Execute()

    return orderID, err
}
```

## Testing Patterns

```go
func TestExecute_RetriesThenSucceeds(t *testing.T) {
    calls := 0
    fn := func(tx *sql.Tx) error {
        calls++
        if calls < 3 {
            return driver.ErrBadConn
        }
        return nil
    }

    repo := newTestRepository(t)
    err := repo.Execute(context.Background(), fn)

    require.NoError(t, err)
    require.Equal(t, 3, calls)
}

func TestExecute_RaisesAfterExhaustingRetries(t *testing.T) {
    fn := func(tx *sql.Tx) error { return driver.ErrBadConn }

    repo := newTestRepository(t)
    err := repo.Execute(context.Background(), fn)

    require.ErrorIs(t, err, ErrRetryExhausted)
}

func TestExecute_DoesNotRetryPermanentError(t *testing.T) {
    calls := 0
    permanentErr := errors.New("unique constraint violation")
    fn := func(tx *sql.Tx) error { calls++; return permanentErr }

    repo := newTestRepository(t)
    err := repo.Execute(context.Background(), fn)

    require.ErrorIs(t, err, permanentErr)
    require.Equal(t, 1, calls) // no retry on a permanent error
}
```

## Go-Specific Tips
- Classify transient errors with `errors.Is`/`errors.As` against driver sentinel errors (`driver.ErrBadConn`) or `net.Error.Timeout()` — never by matching error strings.
- `defer tx.Rollback()` right after `BeginTx` is a safe no-op once `tx.Commit()` succeeds, and guarantees rollback on any early return.
- Keep the retry helper generic (`func(*sql.Tx) error`) so every domain repository method reuses the same `Execute` — don't copy the retry loop into each method.
- If using an ORM (e.g. GORM), wrap its transaction function (`db.Transaction(...)`) the same way rather than reimplementing transactions manually.
