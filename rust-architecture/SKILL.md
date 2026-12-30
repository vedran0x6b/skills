---
name: rust-architecture
description: Use liberally when designing, writing, reviewing, or refactoring Rust code. Helps minimize complexity, enforce invariants through types, simplify abstractions and reduce coupling and duplication.
license: MIT
author: vedran0x6b
---

### Make Impossible Situations Impossible

Create type systems that encode invariants and take advantage of the compiler. Make illegal code paths and states unrepresentable at compile time. Take advantage of sum types liberally.

### Minimal API Surfaces

If the consumer of an API needs a particular transformation or view of the API's data, it should not mandate that the API implement that particular view/transformation. The API should only implement the minimal surface required to expose what the consumer needs. Expose the core data/interface, and let the caller reshape it at the edge. Radiate complexity and work outward.

### State over Procedure

Constrain complexity using named types, explicit state machines and state transitions. Avoid encoding invariants procedurally unless the scope is small and it is not worth introducing a new type system around the problem space. Use explicit types to encode the problem.

### Freestanding Helpers

Avoid free-standing helper/conversion functions. If such a function is used in one place, just inline it. If used in more than one place, it means the shape is almost certainly wrong. Prefer `From<T> for X` type conversions where possible.

### Junk-drawer Modules

Sometimes a scoped utility module is genuinely needed. But usually a top-level module that contains disparate functionality, helpers, and unrelated types is a smell. Avoid this pattern and keep helpers close to where their consumers are.

### Unify Parallel Machinery

When you spot conceptually similar or parallel machinery, look for seams and try to unify and streamline, instead of adding more. Use this as a decision heuristic: "If I can get 90% of existing functionality by unifying these into a new abstraction, and push the other 10% that doesn't fit elsewhere, unification is the right call".

### Defer String Creation

A function that acts as a string builder is the worst shape (`fn a() -> String`). It doesn't compose well because it assumes every call site wants a prebuilt String, often resulting in multiple allocations in the call chain. Prefer signatures that return string slices where possible, or if not, the type should just implement `std::fmt::Display`. If multiple string representations are needed for the same type, write multiple methods returning `-> impl std::fmt::Display`, define the type implementing the formatter inside the method and return it opaquely.

### Defer Allocation

Avoid function signatures that return prebuilt collections such as vectors or hashmaps. Prefer returning slices and iterators. A useful heuristic is: "Am I at an API boundary where I can no longer defer allocating?" Keep passing borrowed data down the call chain until an API forces you to start allocating. This is a variation on deferring string creation.

### Tailored Error Types

Avoid large "junk drawer" error enums that represent error kinds irrelevant to a function. Represent errors using the most minimal subset of possible failure modes and use `impl From<ChildError> for ParentError` type conversions, stricty at API boundaries. Error variants must be clear and describe real failure modes; do not push errors into "anything goes" types like `io::Error` (there are legitimate IO errors, but domain-errors usually need not be coerced into the type).

