# Arrow idioms: any other language

Translate each construct with the strongest feature the language has, and
state at Gate 1 which guarantees the language cannot give.

| Construct | Use |
|---|---|
| Opaque value type | A distinct immutable type with one validating constructor or parser. Not an alias that stays interchangeable with the primitive. Kotlin `@JvmInline value class` with a private constructor, Swift `struct` with a failable `init`, C# `readonly record struct`, Scala 3 `opaque type`, F# single-case union with a private case, Elixir `@opaque` plus a struct. |
| Closed union | Sealed classes or interfaces, enums with payloads, discriminated unions. Kotlin `sealed interface`, Swift `enum` with associated values, C# sealed records with a `switch` expression, Scala 3 `enum`, F# and OCaml variants. |
| Exhaustive match | A match or switch with no default arm where the compiler checks coverage. Otherwise a default arm that fails loudly, plus a test that walks every variant. |
| Result | The language's or repo's own `Result` or `Either`. Otherwise a two-variant closed union. Not exceptions for business rejections. |
| Stub | A body that throws or aborts with the literal text `ARROW-STUB`. |
| Property tests | The ecosystem's library (Kotest, SwiftCheck, FsCheck, ScalaCheck, StreamData, PropEr). Otherwise a loop over at least 100 fixed seeds that generates command sequences and asserts each invariant after every step. |

## Dynamically typed languages

Without a type checker the contract is enforced by constructors and tests
alone. Make constructors validate and freeze their objects, tag each variant
with a `kind`, and write a test per example pair before anything else. Say at
Gate 1 that the contract is not machine-checked.

## Commands to settle before Stage 1

Write these four in the classification lines:

- Type-check or compile command for the domain directory.
- Test command for one file.
- Purity grep: a pattern for the language's clock, RNG, environment, I/O, and
  logging calls, run over core files, expecting no output.
- Stub grep: `grep -rn ARROW-STUB <dir>`, expecting no output after Stage 2.
