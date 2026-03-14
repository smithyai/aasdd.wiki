A complete spec is a complete implementation contract. Abilities have typed inputs and outputs. Concepts define every type those abilities use. Invariants state what must always hold. Failure modes enumerate what can go wrong and exactly how it responds. The spec is the authority — implementation follows from it, and ambiguity is a signal that the spec needs more work, not that the implementer should guess.

## Abilities are black boxes

Because every ability has a fully typed, self-contained contract — inputs, outputs, invariants, failure modes — each one can be implemented and verified in complete isolation. The spec defines the dependency topology (which ability's output feeds which ability's input), but says nothing about the mechanism: what runtime hosts them, or how outputs travel from one to the next. That is intentional: AASDD specifies *what*, not *how*.

This means there is no single required implementation strategy. One valid approach: implement abilities disconnected from each other, verify each one in isolation against its contract, and connect them later — treating connection as its own phase once you have confidence in the individual pieces. Another: implement top-down, building stubs first and filling in from the leaves. Another: implement in strict dependency order, always integrating as you go. All are consistent with the spec.

The only hard constraint is the contract itself. Two abilities can be connected when the output type of one satisfies the input type of the other — and the spec makes this unambiguous because every type is named and defined in `concepts/`. Connection is not a matter of judgment; it either type-checks or it doesn't.

## Why the order matters

The spec defines a dependency graph, not a to-do list. An ability's inputs are either supplied directly by the caller (no inter-ability dependency) or produced as output by another ability in the spec. That distinction determines what can be implemented first.

Concept types are a code prerequisite: when writing code for an ability, the types it uses must already be implemented. Once an ability's types exist and it has no upstream ability dependencies, it can be implemented and tested in isolation. Abilities whose inputs are produced by other abilities wait until those upstream abilities are complete. The implementation order is not a convention; it falls directly out of the dependency graph.

## Infrastructure layers

Some inputs require choosing a technology to acquire them: a model that scores content, a queue that receives messages, a store that persists state. These are not abilities — they are capabilities the runtime provides. The spec does not implement them; it assumes them.

But without them, no ability that depends on them is testable. The solution is an abstract interface per capability, defined before any ability that uses it. At least one concrete implementation must exist before the ability goes to production. Test doubles satisfy unit tests but do not substitute for the real implementation — they test behavior against a contract, not the integration.

## Decisions narrow the implementation space

Every root-level ability that receives input from outside the system needs a transport decision — HTTP, gRPC, CLI, queue, or otherwise. The spec defines what data crosses the boundary; the decision defines how. Once recorded, a decision is a binding constraint: choosing gRPC eliminates languages and runtimes that can't support it.

Decisions live at the spec root (`decisions/`) because they often apply to multiple abilities. A single HTTP decision can cover every root-level ability in the spec. Each `decision.md` has three sections — Context, Requirement, and Decision — and the decision itself should be a short, concrete statement: "HTTP," "gRPC with a unary RPC," "CLI with positional arguments."

All decisions must be mutually compatible. If two decisions point toward Python but a third rules it out, Python is off the table. Incompatible decisions are a spec-level error and must be resolved before implementation begins.

Decisions interact directly with infrastructure layers. A transport decision determines the concrete interface an ability exposes — the abstract interface comes from the spec's contract, but the decision determines the technology behind it. Implement the abstract interface first, then the concrete adapter that satisfies the decision. This keeps ability code testable without the real transport layer running.

## The spec as test oracle

Every spec construct maps to a test obligation with no gaps — the full table is in [IMPLEMENTATION.md](https://github.com/smithyai/aasdd/blob/main/IMPLEMENTATION.md#testing).

Failure mode coverage is exhaustive by definition. If a failure mode is in the spec, it has a test. If a failure path exists in the implementation with no corresponding spec failure mode, the spec is incomplete — go back and add the failure mode before merging the code.

## The development cycle

The canonical cycle: `spec → contracts → tests → implementation`.

The spec leads in every direction. When an ability's inputs, outputs, or invariants change in the spec, update the contracts (types, signatures, and infrastructure interfaces) first, then fix the tests, then fix the implementation. Never update the implementation to match test expectations that contradict the spec. Never update the spec to match what the implementation happens to do.

This order is not ceremonial — it keeps the spec honest. A spec that is updated retroactively to match code is not a spec; it is documentation of an implementation.

### When you discover a gap

The same cycle applies when a gap surfaces during or after implementation — a failure path with no spec failure mode, an invariant you can't write a test for, a design problem that shows up only once the system is running. The cycle has one preceding step:

1. **Identify the ability responsible.** Gaps almost always trace to a single ability whose contract is incomplete or wrong. Find the `ability.md` that owns the behavior in question.
2. **Update the spec.** Add the missing failure mode, tighten the invariant, or revise the ability's contract. If the gap reveals a design problem, resolve it in the spec before touching any code.
3. **Then follow the normal cycle.** Update contracts → update tests → update implementation.

The key discipline: do not patch the implementation first and update the spec later. A gap discovered in implementation is spec work, not implementation work.

## Tracking spec versions

Implementations should pin to a `major.minor.x` spec version (e.g. `1.2.x`) to record which contract they target. Patch bumps carry no behavioral change — the only thing that may need updating is non-behavioral documentation (code comments, READMEs, or other prose that quotes the spec). Minor bumps add new abilities or types; major bumps are breaking. Both require an explicit implementation decision to adopt.

The `**AASDD:**` field in `spec.md` records which version of the AASDD methodology the spec was written against. Tooling can use this field to select the correct rule set when verifying or scaffolding a spec.