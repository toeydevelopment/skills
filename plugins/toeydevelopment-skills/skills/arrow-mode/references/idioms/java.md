# Arrow idioms: Java (21+)

## Contract skeleton

```java
import java.time.Instant;
import java.util.List;

public final class OrderContract {
    private OrderContract() {}

    public sealed interface Result<T, E> {
        record Ok<T, E>(T value) implements Result<T, E> {}
        record Err<T, E>(E error) implements Result<T, E> {}
    }

    public sealed interface DomainError {
        record BlankOrderId() implements DomainError {}
        record NotPayable() implements DomainError {}
    }

    /** Non-blank order identifier. The constructor enforces the invariant. */
    public record OrderId(String value) {
        public OrderId {
            if (value == null || value.isBlank() || !value.equals(value.strip())) {
                throw new IllegalArgumentException("OrderId must be non-blank and trimmed");
            }
        }

        /**
         * parse(" o-1 ") -> Ok(OrderId("o-1"))
         * parse("   ")   -> Err(BlankOrderId)
         */
        public static Result<OrderId, DomainError> parse(String raw) {
            if (raw == null || raw.isBlank()) {
                return new Result.Err<>(new DomainError.BlankOrderId());
            }
            return new Result.Ok<>(new OrderId(raw.strip()));
        }
    }

    /** Integer minor units of one currency. */
    public record Money(long minor, String currency) {}

    public sealed interface OrderState {
        record None() implements OrderState {}
        record Created(OrderId id, Money total, Instant createdAt) implements OrderState {}
        record Paid(OrderId id, Money total, Instant paidAt) implements OrderState {}
    }

    public sealed interface OrderCommand {
        record Pay(Money amount, Instant now) implements OrderCommand {}
    }

    public sealed interface OrderEvent {
        record Paid(OrderId id, Instant at) implements OrderEvent {}
    }

    /**
     * decide(Created{total 500 THB}, Pay{500 THB, t}) -> Ok([Paid{at t}])
     * decide(Paid{...}, Pay{...})                     -> Err(NotPayable)
     *
     * Invariants:
     *  1. Paid accepts no command.
     */
    public static Result<List<OrderEvent>, DomainError> decide(OrderState state, OrderCommand command) {
        throw new UnsupportedOperationException("ARROW-STUB");
    }

    /** Applies one event. An event that does not apply returns state unchanged. */
    public static OrderState evolve(OrderState state, OrderEvent event) {
        throw new UnsupportedOperationException("ARROW-STUB");
    }
}
```

Nesting everything in one class keeps the contract in one file. Split into one
file per type if that is how the repo is laid out.

## Limits to state at Gate 1

- **A record's canonical constructor is public.** The invariant goes in the
  compact constructor and throws, which is a programmer error. `parse` returns
  the typed error for untrusted input.
- **Records are shallowly immutable.** Wrap collections with `List.copyOf` in
  the compact constructor.

## Core rules

- A `switch` over a sealed interface with patterns and no `default`, so a new
  variant breaks the build.
- `static` pure methods. Return `List.of(...)` or `List.copyOf(...)`.
- No Spring, JPA, Jackson, or Lombok annotations in the domain package. No
  `Instant.now()`, `LocalDate.now()`, `UUID.randomUUID()`, or `System.getenv`.
- Return `Result` for business rejections. Throw only for broken invariants.
- If the repo already has Vavr or its own `Either`, use it and drop `Result`.

## Property tests

`jqwik` on JUnit 5.

```java
@Property
void invariant1_paidAcceptsNoCommand(@ForAll("commandSequences") List<OrderCommand> commands) {
    OrderState state = new OrderState.None();
    for (OrderCommand command : commands) {
        var result = decide(state, command);
        if (state instanceof OrderState.Paid) {
            assertThat(result).isInstanceOf(Result.Err.class);
        }
        if (result instanceof Result.Ok<List<OrderEvent>, DomainError> ok) {
            for (OrderEvent event : ok.value()) {
                state = evolve(state, event);
            }
        }
    }
}
```

## Commands

| Check | Command |
|---|---|
| Gate 1 type-check | `./mvnw -q test-compile` or `./gradlew testClasses` |
| Gate 2 tests | `./mvnw test -Dtest='<Domain>*'` or `./gradlew test --tests '<Domain>*'` |
| Purity grep (expect no output) | `grep -nE '\.now\(\)|randomUUID|System\.(getenv|out|currentTimeMillis)|springframework|jakarta\.persistence|javax\.persistence|jackson|java\.(io|net|sql)\.' <core files>` |
| Stub grep (expect no output) | `grep -rn ARROW-STUB src` |
| Stage 3 | `./mvnw verify` or `./gradlew check` |
