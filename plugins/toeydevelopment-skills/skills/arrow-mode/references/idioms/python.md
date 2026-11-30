# Arrow idioms: Python (3.11+)

## Contract skeleton

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import assert_never


@dataclass(frozen=True, slots=True)
class BlankOrderId:
    pass


@dataclass(frozen=True, slots=True)
class NotPayable:
    pass


DomainError = BlankOrderId | NotPayable


@dataclass(frozen=True, slots=True)
class OrderId:
    """Non-blank order identifier. Build it with `parse_order_id`."""

    value: str

    def __post_init__(self) -> None:
        if not self.value or self.value != self.value.strip():
            raise ValueError("OrderId must be non-blank and trimmed")


def parse_order_id(raw: str) -> OrderId | BlankOrderId:
    """
    parse_order_id(" o-1 ") -> OrderId("o-1")
    parse_order_id("   ")   -> BlankOrderId()
    """
    cleaned = raw.strip()
    return OrderId(cleaned) if cleaned else BlankOrderId()


@dataclass(frozen=True, slots=True)
class Timestamp:
    """Epoch milliseconds, supplied by the shell."""

    epoch_ms: int


@dataclass(frozen=True, slots=True)
class Money:
    """Integer minor units of one currency."""

    minor: int
    currency: str


@dataclass(frozen=True, slots=True)
class NoOrder:
    pass


@dataclass(frozen=True, slots=True)
class CreatedOrder:
    id: OrderId
    total: Money
    created_at: Timestamp


@dataclass(frozen=True, slots=True)
class PaidOrder:
    id: OrderId
    total: Money
    paid_at: Timestamp


OrderState = NoOrder | CreatedOrder | PaidOrder


@dataclass(frozen=True, slots=True)
class Pay:
    amount: Money
    now: Timestamp


OrderCommand = Pay


@dataclass(frozen=True, slots=True)
class Paid:
    id: OrderId
    at: Timestamp


OrderEvent = Paid


def decide(state: OrderState, command: OrderCommand) -> tuple[OrderEvent, ...] | DomainError:
    """
    decide(CreatedOrder(total=500 THB), Pay(500 THB, t)) -> (Paid(at=t),)
    decide(PaidOrder(...), Pay(...))                     -> NotPayable()

    Invariants:
      1. PaidOrder accepts no command.
    """
    raise NotImplementedError("ARROW-STUB")


def evolve(state: OrderState, event: OrderEvent) -> OrderState:
    """Applies one event. An event that does not apply returns `state` unchanged."""
    raise NotImplementedError("ARROW-STUB")


def describe(state: OrderState) -> str:
    """Shows the exhaustive match form. Not part of a real contract."""
    match state:
        case NoOrder():
            return "none"
        case CreatedOrder():
            return "created"
        case PaidOrder():
            return "paid"
        case _:
            assert_never(state)
```

## Limits to state at Gate 1

- **Nothing is private.** Any caller can run `OrderId("x")`. `__post_init__`
  keeps the invariant on every construction and raises on a broken one. The
  parser returns the typed error for untrusted input.
- **Types are checked only if a checker runs.** Arrow needs `mypy --strict` or
  `pyright` in the loop. If the repo has neither, say so at Gate 1 and treat
  the tests as the only guard.

## Core rules

- `@dataclass(frozen=True, slots=True)` for every domain type. Tuples, not
  lists, in fields and return types.
- Close every `match` over a union with `case _: assert_never(x)`.
- No `datetime.now()`, `time.time()`, `random`, `uuid.uuid4()`, `os.environ`,
  or I/O in core modules.
- No SQLAlchemy or Django models and no Pydantic or FastAPI schemas in the
  core. Pydantic models are shell DTOs, converted through the parsers.
- Return the error value for business rejections. Raise only for broken
  invariants.

## Property tests

`hypothesis` with `pytest`.

```python
@given(st.lists(command_strategy(), max_size=25))
def test_invariant_1_paid_accepts_no_command(commands: list[OrderCommand]) -> None:
    state: OrderState = NoOrder()
    for command in commands:
        result = decide(state, command)
        if isinstance(state, PaidOrder):
            assert isinstance(result, NotPayable)
        if isinstance(result, tuple):
            for event in result:
                state = evolve(state, event)
```

## Commands

| Check | Command |
|---|---|
| Gate 1 type-check | `mypy --strict <domain dir>` or `pyright <domain dir>` |
| Gate 2 tests | `pytest <core test file>` |
| Purity grep (expect no output) | `grep -nE 'datetime\.now|time\.time|import random|uuid4|os\.environ|open\(|print\(|import (requests|httpx|sqlalchemy|logging)' <core files>` |
| Stub grep (expect no output) | `grep -rn ARROW-STUB <dir>` |
| Stage 3 | type-check the whole project, then `pytest` |
