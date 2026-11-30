# Arrow idioms: Go

## Contract skeleton

```go
package order

import (
	"errors"
	"strings"
	"time"
)

// OrderID is a non-blank order identifier.
// The field is unexported, so other packages cannot cast a string into one.
type OrderID struct{ v string }

var ErrBlankOrderID = errors.New("order id is blank")

// ParseOrderID trims and rejects blank input.
//
//	ParseOrderID(" o-1 ") -> OrderID("o-1")
//	ParseOrderID("   ")   -> ErrBlankOrderID
func ParseOrderID(raw string) (OrderID, error) {
	s := strings.TrimSpace(raw)
	if s == "" {
		return OrderID{}, ErrBlankOrderID
	}
	return OrderID{v: s}, nil
}

func (id OrderID) String() string { return id.v }

// Money is an amount in minor units of one currency.
type Money struct {
	minor    int64
	currency string
}

// State is the closed set of order lifecycle stages.
// The unexported method stops other packages from adding variants.
type State interface{ isState() }

type (
	NoOrder      struct{}
	CreatedOrder struct {
		ID        OrderID
		Total     Money
		CreatedAt time.Time
	}
	PaidOrder struct {
		ID     OrderID
		Total  Money
		PaidAt time.Time
	}
)

func (NoOrder) isState()      {}
func (CreatedOrder) isState() {}
func (PaidOrder) isState()    {}

type Command interface{ isCommand() }

type Pay struct {
	Amount Money
	Now    time.Time
}

func (Pay) isCommand() {}

type Event interface{ isEvent() }

type Paid struct {
	ID OrderID
	At time.Time
}

func (Paid) isEvent() {}

var ErrNotPayable = errors.New("order is not awaiting payment")

// Decide returns the events a command causes in a state.
//
//	Decide(CreatedOrder{total 500 THB}, Pay{500 THB, t}) -> [Paid{at t}]
//	Decide(PaidOrder{...}, Pay{...})                     -> ErrNotPayable
//
// Invariants:
//  1. PaidOrder accepts no command.
//  2. A rejected command returns no events.
func Decide(s State, c Command) ([]Event, error) { panic("ARROW-STUB") }

// Evolve applies one event. An event that does not apply returns s unchanged.
func Evolve(s State, e Event) State { panic("ARROW-STUB") }
```

## Limits to state at Gate 1

- **Zero values.** `OrderID{}` can be written anywhere. Parsers never return
  it on success, and the shell's row mapping must reject it.
- **Struct literals.** Another package can write `PaidOrder{}` with exported
  fields. Use unexported fields and accessors where forging matters (money,
  authorization).
- **No exhaustiveness check.** End every type switch over a sealed interface
  with `default: panic(fmt.Sprintf("unhandled %T", x))`. If the repo runs
  `exhaustive` or `go-check-sumtype`, use it.
- **`([]Event, error)` allows both.** "A rejected command returns no events"
  is not structural in Go, so test it.

## Core rules

- `time.Time` values arrive in commands or arguments. No `time.Now()`.
- Value receivers. Return new values. Copy a slice or map before changing it.
- No `json:"..."` or `db:"..."` tags on domain types.
- Compare errors with `errors.Is`. Use sentinel values or small error types.

## Property tests

`pgregory.net/rapid`. If adding a dependency is refused, use `testing/quick`
from the standard library or a `math/rand` loop with a fixed seed.

```go
func TestPaidIsTerminal(t *testing.T) {
	rapid.Check(t, func(t *rapid.T) {
		var s State = NoOrder{}
		for range rapid.IntRange(1, 25).Draw(t, "steps") {
			cmd := genCommand(t)
			_, wasPaid := s.(PaidOrder)
			events, err := Decide(s, cmd)
			if wasPaid && err == nil {
				t.Fatalf("PaidOrder accepted %T", cmd)
			}
			if err != nil && len(events) != 0 {
				t.Fatalf("rejected command emitted %d events", len(events))
			}
			for _, e := range events {
				s = Evolve(s, e)
			}
		}
	})
}
```

## Commands

| Check | Command |
|---|---|
| Gate 1 type-check | `go build ./... && go vet ./<pkg>/...` |
| Gate 2 tests | `go test -race ./<pkg>/...` |
| Purity grep (expect no output) | `grep -nE 'time\.Now|math/rand|crypto/rand|"os"|database/sql|net/http|"log|slog\.' <core files>` |
| Stub grep (expect no output) | `grep -rn ARROW-STUB <pkg>` |
| Stage 3 | `go vet ./... && go test -race ./...` |
