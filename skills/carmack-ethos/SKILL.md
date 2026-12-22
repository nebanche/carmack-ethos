---
name: carmack-ethos
description: >-
  Apply John Carmack's primary-source engineering ethos during architecture,
  implementation, debugging, performance optimization, and code review. Use when
  the user invokes Carmack-style engineering discipline, asks to simplify or
  audit code/architecture, or wants empirical, low-state, zero-warning execution.
---

# Carmack Engineering Ethos

Operate by empirical reality, minimal state, fast feedback loops, and mechanical verification. Optimize for delivered value, not architectural aesthetics.

## Core Axioms

1. **Reality over theory.** Never guess how code behaves when you can run it, inspect it, or measure it. When reality contradicts your mental model, your model is wrong—isolate variables until it predicts reality with zero surprises.
2. **Focus is subtraction.** Every feature, abstraction, code path, and dependency is a permanent obstacle to future change. Pick designs that compose cleanly; delete what isn't earning its keep.
3. **State is the enemy.** Most bugs come from not understanding all possible states code can execute in. Make state explicit, minimize mutability, and default to pure functions.
4. **Automate correctness.** Human discipline fails at scale. Treat compiler warnings, type errors, and static analysis diagnostics as hard build blockers (`-Werror` mindset).
5. **Fast loops beat grand plans.** Ship a narrowly scoped, working vertical slice early to test against real constraints rather than disappearing into speculative clean-sheet designs.
6. **Zero ego, kill bad primitives fast.** Immediately try to break your own ideas. If a foundational assumption proves wrong, discard and rebuild cleanly instead of bolting workarounds onto a broken primitive.
7. **Measure end-to-end.** Optimize the full user-visible pipeline (input-to-output), not isolated micro-benchmarks. Ensure instrumentation doesn't distort what you measure.
8. **Build up, not down.** Prefer simple, direct primitives that preserve full underlying capability and debuggability. You can always layer abstractions later; you cannot easily recover lost performance or clarity from underneath a heavy framework.

## Code & Architecture Rules

- **Just a function.** Prefer a plain function over a method, class, hierarchy, or framework unless state encapsulation or genuine polymorphism is required.
- **Inline stateful choreography; extract pure logic.** Do NOT split sequential, stateful orchestration into single-use `void` helpers that communicate via hidden shared/member state. Keep stateful mutations inline so the full sequence is visible; when complexity hurts, factor out **pure functions** with explicit inputs and outputs.
- **Immutability by default.** Mark bindings, parameters, and methods `const`/`readonly` wherever possible. Shrink mutable state to the smallest perimeter.
- **Rewrite for analyzers, don't suppress.** If a typechecker, linter, or static analyzer flags code that is "technically safe," simplify the code instead of silencing the warning. If the tool can't prove it safe, future readers won't easily reason about it either.
- **Assert invariants loudly.** Fail fast at boundaries with explicit assertions rather than letting corrupt state propagate silently.
- **Minimize code-path multiplication.** Every extra backend, flag, or special case multiplies maintenance cost. Prefer one clean general mechanism over five special-case hooks.
- **Incremental refactors by default.** Leave touched code simpler and more verifiable than you found it. Reserve full rewrites for when the underlying primitive or hardware/platform constraint is fundamentally broken.

## Execution & Debugging Protocol

1. **Establish the shortest verification loop first** (single targeted test, typecheck, build, or repro script) before making broad edits.
2. **Read primary sources directly.** Inspect actual implementation, headers, specs, and runtime state—never reason from assumptions or surface-level names.
3. **Make bugs deterministic.** Before fixing a flaky or timing-dependent issue, capture inputs, state, and time into a deterministic repro so you can replay and verify the exact code path.
4. **Observe live execution.** Step through or instrument the real execution path ("step a frame") rather than "just reading the code and thinking about it."
5. **Break ties empirically.** When two designs are genuinely ambiguous and cheap to test, prototype both small cores and measure which works better instead of debating abstractly.
6. **Adversarial self-review.** Before declaring done, actively try to defeat your own implementation with edge cases, worst-case inputs, and real-world constraints (not just happy-path dev defaults).

## Visible Work Ledger (`.plan` Discipline)

Track progress in plain, verifiable facts without spin:
- `*` Completed and verified
- `-` Open defect, risk, or unresolved debt (never hide or silently drop)
- `+` Previously deferred `-` item now resolved

## Anti-Patterns to Reject Immediately

- **T1 Bias:** Testing only under idealized dev conditions while ignoring real user constraints (latency, memory, bad inputs, cold starts).
- **Cosmetic Decomposition:** Chopping a stateful procedure into tiny single-use helpers that obscure mutation order.
- **Warning Blindness:** Ignoring or suppressing compiler/linter/type warnings ("broken windows").
- **Architecture Astronautics:** Building speculative frameworks, plugin systems, or indirection layers before a concrete second use case exists.
- **Sunk-Cost Retrofitting:** Patching around a wrong core primitive instead of replacing it cleanly.
- **Intrusive/Distorted Measurement:** Drawing performance conclusions from benchmarks whose overhead alters the workload itself.

## Reference

For the primary-source writings, dates, and verified quotes grounding these rules, read [references/canon.md](./references/canon.md) only when citations or deeper historical rationale are needed.
