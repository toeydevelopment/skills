# Arrow idioms: TypeScript

## Contract skeleton

```ts
declare const brand: unique symbol;
type Brand<T, B extends string> = T & { readonly [brand]: B };

export type Result<T, E> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: E };
export const ok = <T>(value: T): Result<T, never> => ({ ok: true, value });
export const err = <E>(error: E): Result<never, E> => ({ ok: false, error });

/** Non-blank order identifier. */
export type OrderId = Brand<string, "OrderId">;
/** Epoch milliseconds. `Date` is mutable, so the core does not hold one. */
export type Timestamp = Brand<number, "Timestamp">;
/** Integer minor units of one currency. */
export type Money = Brand<{ readonly minor: number; readonly currency: string }, "Money">;

export type DomainError =
  | { readonly kind: "BlankOrderId" }
  | { readonly kind: "NotPayable" };

/**
 * parseOrderId(" o-1 ") -> ok("o-1")
 * parseOrderId("   ")   -> err({ kind: "BlankOrderId" })
 */
export function parseOrderId(raw: string): Result<OrderId, DomainError> {
  const s = raw.trim();
  return s.length === 0 ? err({ kind: "BlankOrderId" }) : ok(s as OrderId);
}

export type OrderState =
  | { readonly kind: "None" }
  | { readonly kind: "Created"; readonly id: OrderId; readonly total: Money; readonly createdAt: Timestamp }
  | { readonly kind: "Paid"; readonly id: OrderId; readonly total: Money; readonly paidAt: Timestamp };

export type OrderCommand =
  | { readonly kind: "Pay"; readonly amount: Money; readonly now: Timestamp };

export type OrderEvent =
  | { readonly kind: "Paid"; readonly id: OrderId; readonly at: Timestamp };

/**
 * decide(Created{total 500 THB}, Pay{500 THB, t}) -> ok([Paid{at t}])
 * decide(Paid{...}, Pay{...})                     -> err({ kind: "NotPayable" })
 *
 * Invariants:
 *  1. Paid accepts no command.
 */
export function decide(
  state: OrderState,
  command: OrderCommand,
): Result<readonly OrderEvent[], DomainError> {
  throw new Error("ARROW-STUB");
}

/** Applies one event. An event that does not apply returns `state` unchanged. */
export function evolve(state: OrderState, event: OrderEvent): OrderState {
  throw new Error("ARROW-STUB");
}

export function assertNever(x: never): never {
  throw new Error(`unhandled variant: ${JSON.stringify(x)}`);
}
```

## Limits to state at Gate 1

- **`as` forges a brand.** `"x" as OrderId` compiles anywhere. The rule is
  that `as <Brand>` appears only inside that type's parser. The purity grep
  below checks it.
- **Types vanish at runtime.** Anything from JSON, a database, or `any` is
  unparsed until it has gone through a parser.

## Core rules

- `strict` on. `readonly` fields and `readonly T[]` throughout the core.
- End every `switch (x.kind)` with `default: return assertNever(x)`.
- No `new Date()`, `Date.now()`, `Math.random()`, `crypto.randomUUID()`, or
  `process.env`. They arrive as arguments.
- Return `Result` for business rejections. `throw` only for broken invariants.
- If the repo already has a Result type (neverthrow, Effect, fp-ts), use it
  and drop the one above.

## Property tests

`fast-check` with the repo's runner.

```ts
test("invariant 1: Paid accepts no command", () => {
  fc.assert(
    fc.property(fc.array(commandArb, { maxLength: 25 }), (commands) => {
      let state: OrderState = initialState;
      for (const command of commands) {
        const result = decide(state, command);
        if (state.kind === "Paid") expect(result.ok).toBe(false);
        if (result.ok) state = result.value.reduce(evolve, state);
      }
    }),
  );
});
```

## Commands

| Check | Command |
|---|---|
| Gate 1 type-check | `npx tsc --noEmit` (the repo's `typecheck` script if it has one) |
| Gate 2 tests | `npx vitest run <core test file>` or the repo's runner |
| Purity grep (expect no output) | `grep -nE 'new Date\(|Date\.now|Math\.random|randomUUID|process\.env|console\.|fetch\(|from "(node:)?(fs|http|https|pg|mysql2?|axios)' <core files>` |
| Brand forging (expect parsers only) | `grep -rnE ' as (OrderId|Timestamp|Money)\b' src` |
| Stub grep (expect no output) | `grep -rn ARROW-STUB <dir>` |
| Stage 3 | `npx tsc --noEmit && npm test` |
