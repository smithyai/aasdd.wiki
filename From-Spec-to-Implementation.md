A spec that has passed the readiness gate is a complete implementation contract. Abilities have typed inputs and outputs. Concepts define every type those abilities use. Invariants state what must always hold. Failure modes enumerate what can go wrong and exactly how it responds. Scenarios cover every criterion, every root failure mode, and every transition. The spec is the authority — implementation follows from it, and ambiguity is a signal that the spec needs more work, not that the implementer should guess.

## Abilities are black boxes

Because every ability has a fully typed, self-contained contract — inputs, outputs, invariants, failure modes — each one can be implemented and verified in complete isolation. The spec defines the dependency topology (which ability's output feeds which ability's input) but says nothing about the mechanism: what runtime hosts them, or how outputs travel from one to the next. That is intentional: AASDD specifies *what*, not *how*.

This means there is no single required implementation strategy. One valid approach: implement abilities disconnected from each other, verify each one in isolation against its contract, and connect them later. Another: implement top-down, building stubs first and filling in from the leaves. Another: implement in strict dependency order, always integrating as you go. All are consistent with the spec.

The only hard constraint is the contract itself. Two abilities can be connected when the output type of one satisfies the input type of the other — and the spec makes this unambiguous because every type is named and defined in `concepts/`. Connection is not a matter of judgment; it either type-checks or it doesn't.

## Why the order matters

The spec defines a dependency graph, not a to-do list. An ability's inputs are either supplied by its parent (or the caller, for a root ability) or produced by a sibling. In v2 that is written down: a parent's Composition table names, for every sub-ability, which parent input or which earlier step supplies each of its inputs, and the state machine's Transitions table does the same for an orchestrated lifecycle. The implementation order falls directly out of those tables — a sub-ability is implementable once its sources are — and a delegated ability is a dependency on the delegated spec's implementation rather than something to build locally.

Concept types are a code prerequisite: when writing code for an ability, the types it uses must already be implemented. Once an ability's types exist and every step it consumes from is complete, it can be implemented and tested in isolation.

## Infrastructure layers

Some inputs require choosing a technology to acquire them: a model that scores content, a queue that receives messages, a store that persists state. These are not abilities — they are capabilities the runtime provides. The spec does not implement them; it assumes them, and a decision names them.

But without them, no ability that depends on them is testable. The solution is an abstract interface per capability, defined before any ability that uses it. At least one concrete implementation must exist before the ability goes to production. Test doubles satisfy unit tests but do not substitute for the real implementation — they test behavior against a contract, not the integration.

## Decisions narrow the implementation space

Every root-level ability that receives input from outside the system needs a transport decision — HTTP, gRPC, CLI, queue, or otherwise. The spec defines what data crosses the boundary; the decision defines how. Once recorded, a decision is a binding constraint: choosing gRPC eliminates languages and runtimes that can't support it.

In v2 decisions are not only technical. Any choice an implementer would otherwise make silently — whether a deletion is reversible, what a screen shows when there is nothing to show, which design artifacts a screen must follow — is a decision too, and by the time a spec passes the gate every one of them is closed. A closed decision that fixes behavior has already been written into the invariants or failure modes of the abilities it names; the decision file is the *why*, the contract is the *what*. Read the decisions whose Context names the ability you are implementing before you start.

All decisions must be mutually compatible. If two decisions point toward Python but a third rules it out, Python is off the table. Incompatible decisions are a spec-level error and must be resolved before implementation begins.

Decisions interact directly with infrastructure layers. A transport decision determines the concrete interface an ability exposes — the abstract interface comes from the spec's contract, but the decision determines the technology behind it. Implement the abstract interface first, then the concrete adapter that satisfies the decision. This keeps ability code testable without the real transport layer running.

## The spec as test oracle

Every spec construct maps to a test obligation with no gaps — the full table is in [IMPLEMENTATION.md](https://github.com/smithyai/aasdd/blob/main/IMPLEMENTATION.md#testing). Invariants become assertions, failure modes become one test each, scenarios become integration tests, and an Idempotency section becomes a test that invokes the ability twice.

Deriving those tests is also the last readiness condition. A spec from which every test can be written without asking the author a question is ready; a spec that raises questions during derivation is not, and the questions are recorded as open decisions. This is why the run can proceed without review: the tests were derivable before a line of implementation existed. See [Readiness and the Implementation Run](Readiness-and-the-Implementation-Run).

If a failure path exists in the implementation with no corresponding spec failure mode, the spec is incomplete — add the failure mode, with its test, before merging the code.

## The implementation run

With a spec at `1.0.0` or above, implementation is a single autonomous run, defined in [PROCESS.md](https://github.com/smithyai/aasdd/blob/main/PROCESS.md#the-implementation-run):

- **Order.** Contracts first, then abilities in the order the Composition tables and the state machine dictate.
- **Tests first.** For each ability, derive its tests from the spec, then implement until they pass.
- **Permitted spec changes.** The agent may add a failure mode it discovers, with its condition, effect, and test. It changes nothing else.
- **Blocking gaps.** When the spec does not answer a question the implementation needs answered, the agent records an open decision whose Context names the ability, skips that ability and everything that depends on it, and continues. It never guesses.
- **Run report.** The run ends with the list of implemented abilities, skipped abilities, and open decisions.

A run that skips nothing and leaves every spec-derived test passing is done. Otherwise the author closes the open decisions, writes what they fix into the affected contracts, bumps the version, and starts the next run for the affected abilities only.

## The development cycle

After the run, the canonical cycle applies to every change: `spec → contracts → tests → implementation`.

The spec leads in every direction. When an ability's inputs, outputs, or invariants change in the spec, update the contracts (types, signatures, and infrastructure interfaces) first, then fix the tests, then fix the implementation. Never update the implementation to match test expectations that contradict the spec. Never update the spec to match what the implementation happens to do.

This order is not ceremonial — it keeps the spec honest. A spec that is updated retroactively to match code is not a spec; it is documentation of an implementation.

### When you discover a gap

The same cycle applies when a gap surfaces during or after implementation — a failure path with no spec failure mode, an invariant you can't write a test for, a design problem that shows up only once the system is running:

1. **Identify the ability responsible.** Gaps almost always trace to a single ability whose contract is incomplete or wrong. Find the `ability.md` that owns the behavior in question.
2. **Update the spec.** Add the missing failure mode, tighten the invariant, or revise the ability's contract. If the gap is a question the spec cannot answer yet, record it as an open decision rather than deciding it in code.
3. **Then follow the normal cycle.** Update contracts → update tests → update implementation.

The key discipline: do not patch the implementation first and update the spec later. A gap discovered in implementation is spec work, not implementation work.

## Tracking spec versions

Implementations should pin to a `major.minor.x` spec version (e.g. `1.2.x`) to record which contract they target. Patch bumps carry no behavioral change — the only thing that may need updating is non-behavioral documentation. Minor bumps add new abilities or types; major bumps are breaking. Both require an explicit implementation decision to adopt.

The `**AASDD:**` field in `spec.md` records which version of the AASDD methodology the spec was written against. [aasdd-cli](https://github.com/smithyai/aasdd-cli) uses this field to select the rule set when verifying or scaffolding a spec.
