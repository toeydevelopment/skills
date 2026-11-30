# Arrow idioms: Dart and Flutter (Dart 3+)

## Contract skeleton

```dart
sealed class Result<T, E> {
  const Result();
}

final class Ok<T, E> extends Result<T, E> {
  final T value;
  const Ok(this.value);
}

final class Err<T, E> extends Result<T, E> {
  final E error;
  const Err(this.error);
}

sealed class DomainError {
  const DomainError();
}

final class BlankOrderId extends DomainError {
  const BlankOrderId();
}

final class NotPayable extends DomainError {
  const NotPayable();
}

/// Non-blank order identifier. The constructor is private to this library.
final class OrderId {
  final String value;
  const OrderId._(this.value);

  /// `OrderId.parse(' o-1 ')` -> `Ok(OrderId('o-1'))`
  /// `OrderId.parse('   ')`   -> `Err(BlankOrderId())`
  static Result<OrderId, DomainError> parse(String raw) {
    final s = raw.trim();
    return s.isEmpty ? const Err(BlankOrderId()) : Ok(OrderId._(s));
  }

  @override
  bool operator ==(Object other) => other is OrderId && other.value == value;

  @override
  int get hashCode => value.hashCode;
}

/// Integer minor units of one currency.
final class Money {
  final int minor;
  final String currency;
  const Money._(this.minor, this.currency);
}

sealed class OrderState {
  const OrderState();
}

final class NoOrder extends OrderState {
  const NoOrder();
}

final class CreatedOrder extends OrderState {
  final OrderId id;
  final Money total;
  final DateTime createdAt;
  const CreatedOrder({required this.id, required this.total, required this.createdAt});
}

final class PaidOrder extends OrderState {
  final OrderId id;
  final Money total;
  final DateTime paidAt;
  const PaidOrder({required this.id, required this.total, required this.paidAt});
}

sealed class OrderCommand {
  const OrderCommand();
}

final class Pay extends OrderCommand {
  final Money amount;
  final DateTime now;
  const Pay({required this.amount, required this.now});
}

sealed class OrderEvent {
  const OrderEvent();
}

final class Paid extends OrderEvent {
  final OrderId id;
  final DateTime at;
  const Paid({required this.id, required this.at});
}

/// `decide(CreatedOrder(total: 500 THB), Pay(500 THB, t))` -> `Ok([Paid(at: t)])`
/// `decide(PaidOrder(...), Pay(...))`                      -> `Err(NotPayable())`
///
/// Invariants:
///  1. `PaidOrder` accepts no command.
Result<List<OrderEvent>, DomainError> decide(OrderState state, OrderCommand command) {
  throw UnimplementedError('ARROW-STUB');
}

/// Applies one event. An event that does not apply returns [state] unchanged.
OrderState evolve(OrderState state, OrderEvent event) {
  throw UnimplementedError('ARROW-STUB');
}
```

## Limits to state at Gate 1

- **Privacy is per library.** `OrderId._` is callable from any code in the
  same file or `part`. Keep each value type's file small.
- **No structural equality.** Tests compare values, so write `==` and
  `hashCode` by hand, or use the repo's `freezed` or `equatable` if it already
  has one. Do not add either for Arrow alone.
- **Extension types are not opaque.** `extension type OrderId(String _)` can
  be bypassed with a cast. Use a `final class` where the invariant matters.

## Core rules

- A `switch` expression over a sealed class with no `default` or `_` arm, so
  the analyzer reports a missing variant.
- No `package:flutter`, `dart:io`, `dart:ui`, HTTP client, `DateTime.now()`,
  or `Random()` in the domain library. Pure Dart only.
- `final` fields, `const` constructors, `List.unmodifiable` on returned lists.
- If the repo already uses `dartz` or `fpdart`, use its `Either` and drop the
  `Result` above.

## Property tests

`glados` if the repo has it. Otherwise a seeded loop in `package:test`, which
needs no new dependency:

```dart
test('invariant 1: PaidOrder accepts no command', () {
  for (var seed = 0; seed < 200; seed++) {
    final rng = Random(seed);
    OrderState state = const NoOrder();
    for (var step = 0; step < 25; step++) {
      final result = decide(state, randomCommand(rng));
      if (state is PaidOrder) {
        expect(result, isA<Err<List<OrderEvent>, DomainError>>(), reason: 'seed $seed');
      }
      if (result case Ok(:final value)) {
        state = value.fold(state, evolve);
      }
    }
  }
});
```

## Commands

| Check | Command |
|---|---|
| Gate 1 type-check | `dart analyze <domain dir>` (`flutter analyze` in a Flutter app) |
| Gate 2 tests | `dart test <core test file>` (`flutter test` in a Flutter app) |
| Purity grep (expect no output) | `grep -nE "DateTime\.now|Random\(\)|dart:io|dart:ui|package:flutter|package:(http|dio)|print\(" <core files>` |
| Stub grep (expect no output) | `grep -rn ARROW-STUB lib` |
| Stage 3 | `dart analyze && dart test` |
