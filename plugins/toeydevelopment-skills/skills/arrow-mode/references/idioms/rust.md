# Arrow idioms: Rust

## Contract skeleton

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum DomainError {
    BlankOrderId,
    NotPayable,
}

/// Non-blank order identifier. The field is private to this module.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct OrderId(String);

impl OrderId {
    /// `OrderId::parse(" o-1 ")` -> `Ok(OrderId("o-1"))`
    /// `OrderId::parse("   ")`   -> `Err(DomainError::BlankOrderId)`
    pub fn parse(raw: &str) -> Result<Self, DomainError> {
        let s = raw.trim();
        if s.is_empty() {
            return Err(DomainError::BlankOrderId);
        }
        Ok(Self(s.to_owned()))
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}

/// Epoch milliseconds, supplied by the shell.
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub struct Timestamp(pub i64);

/// Integer minor units of one currency.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Money {
    minor: i64,
    currency: String,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct CreatedOrder {
    pub id: OrderId,
    pub total: Money,
    pub created_at: Timestamp,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct PaidOrder {
    pub id: OrderId,
    pub total: Money,
    pub paid_at: Timestamp,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum OrderState {
    None,
    Created(CreatedOrder),
    Paid(PaidOrder),
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum OrderCommand {
    Pay { amount: Money, now: Timestamp },
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum OrderEvent {
    Paid { id: OrderId, at: Timestamp },
}

/// `decide(Created{total 500 THB}, Pay{500 THB, t})` -> `Ok([Paid{at t}])`
/// `decide(Paid{..}, Pay{..})`                       -> `Err(NotPayable)`
///
/// Invariants:
///  1. `Paid` accepts no command.
pub fn decide(state: &OrderState, command: &OrderCommand) -> Result<Vec<OrderEvent>, DomainError> {
    todo!("ARROW-STUB")
}

/// Applies one event. An event that does not apply returns `state` unchanged.
pub fn evolve(state: OrderState, event: &OrderEvent) -> OrderState {
    todo!("ARROW-STUB")
}
```

`cargo check` warns about unused parameters while the bodies are stubs. That
is expected at Gate 1 and gone after Stage 2.

## Two transition styles

- **Decider**, as above: an enum of states, `match` checked for
  exhaustiveness.
- **Transition functions** that consume the previous stage, so a stale value
  cannot be reused:
  `pub fn pay(order: CreatedOrder, amount: Money, now: Timestamp) -> Result<PaidOrder, DomainError>`.

## Core rules

- No `tokio`, `sqlx`, `reqwest`, `std::fs`, `std::env`, or `SystemTime::now()`
  in the domain module.
- No `serde` derives on domain types. The shell owns DTOs and converts with
  `TryFrom<Dto> for Domain`, which runs the parsers.
- No wildcard `_ =>` arm in a `match` over a domain enum. A new variant must
  break the build.
- No `unwrap`, `expect`, or `panic!` for business rejections.

## Property tests

`proptest`.

```rust
proptest! {
    #[test]
    fn invariant_1_paid_accepts_no_command(cmds in prop::collection::vec(command_strategy(), 1..25)) {
        let mut state = OrderState::None;
        for cmd in &cmds {
            let result = decide(&state, cmd);
            if matches!(state, OrderState::Paid(_)) {
                prop_assert!(result.is_err());
            }
            if let Ok(events) = result {
                state = events.iter().fold(state, evolve);
            }
        }
    }
}
```

## Commands

| Check | Command |
|---|---|
| Gate 1 type-check | `cargo check --all-targets` |
| Gate 2 tests | `cargo test <domain_module>` |
| Purity grep (expect no output) | `grep -nE 'SystemTime::now|Instant::now|rand::|std::(fs|env|net)|tokio|sqlx|reqwest|println!|serde' <core files>` |
| Stub grep (expect no output) | `grep -rn ARROW-STUB src` |
| Stage 3 | `cargo clippy --all-targets -- -D warnings && cargo test` |
