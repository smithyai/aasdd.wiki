Agents interact with AASDD in three distinct modes, one for each phase of the lifecycle in [PROCESS.md](https://github.com/smithyai/aasdd/blob/main/PROCESS.md). Mixing them up leads to poor results — an agent that treats spec authoring like implementation will write code prematurely; one that treats implementation like spec authoring will drift from the contract; one that treats the readiness gate like a formality will hand a spec full of unanswered questions to a run that then has to guess.

## Mode 1: Spec authoring

The agent helps write the spec itself — `spec.md`, `ability.md`, `concept.md`, `scenario.md`, `decision.md`, and `state-machine.md` — one level of the ability tree at a time.

**When to use:** Any time the spec is the thing being changed — drafting from a vision, decomposing a level, or evolving an existing spec.

**What the agent does:** Sketches sub-abilities as stubs with `_Pending._` sections, writes the parent's Composition, drafts the scenarios a level must satisfy, then specifies contracts. Every choice the vision, the parent's contract, and the scenarios do not determine becomes an open decision with its options listed. The agent never resolves an open choice silently.

**What the human does:** Writes the vision first — Purpose, Non-Goals, Success Criteria — because nothing downstream can be judged without it. Reviews each level against its scenarios and Composition, not its type tables, and closes open decisions. See [Authoring Specs with Agents](Authoring-Specs-with-Agents) for the workflow and its pitfalls, and [Iterative Decomposition](Iterative-Decomposition) for a worked example.

**What makes this work:** The structured markdown format in [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md) gives the agent unambiguous templates to fill in, and the placeholders let a spec stay conformant while it is incomplete, so `aasdd verify` can run after every change.

## Mode 2: The readiness gate

The agent checks that the spec is an oracle: that every test obligation can be derived from it without asking a question.

**When to use:** When the author believes the spec is complete and wants to bump it to `1.0.0`.

**What the agent does:** After `aasdd verify` reports no structural violations, derives every test in [IMPLEMENTATION.md](https://github.com/smithyai/aasdd/blob/main/IMPLEMENTATION.md#testing) from the spec alone — one per invariant, failure mode, scenario, and idempotency guarantee — writing tests, not implementation. Every question it would have to ask the author is recorded as an open decision.

**What the human does:** Closes the open decisions the dry run surfaced and reruns it. The spec is ready when the derivation completes with no questions. See [Readiness and the Implementation Run](Readiness-and-the-Implementation-Run).

## Mode 3: The implementation run

The agent implements the spec, ability by ability, in dependency order, with no human review until the run ends.

**When to use:** Once the spec is at `1.0.0` or above.

**What the agent does:** Contracts first, then each ability in the order its parent's Composition or the state machine defines, tests before implementation. It may add a failure mode it discovers. When the spec does not answer a question — a contradiction between invariants, a case no scenario covers and no decision settles — it records an open decision, skips the ability and everything that depends on it, and continues. It never guesses. The run ends with a report: implemented, skipped, open decisions.

**What the human does:** Reads the run report, closes the open decisions, bumps the spec version, and starts the next run for the affected abilities only. [IMPLEMENTATION.md](https://github.com/smithyai/aasdd/blob/main/IMPLEMENTATION.md) contains a ready-to-use agent instructions block for implementation repositories; copy it verbatim.

**What to verify:** The spec is the authority. If the agent's output diverges from the spec — different types, missing failure modes, reordered steps — the spec wins. See [From Spec to Implementation](From-Spec-to-Implementation) and [Spec Coverage](Spec-Coverage).

## Why AASDD suits agents well

All three modes benefit from the same property: AASDD specs are written in structured markdown designed for deterministic consumption. Headings, tables, and prose carry semantic context that JSON or YAML schemas don't. An agent reading an `ability.md` file understands not just the shape of the data but the intent behind each field — because the spec is written to be read, not just parsed — and `spec.md` tells it what the whole system is for.

The formatting conventions exist precisely to make this reliable. A well-formed spec produces consistent, high-quality agent output in every mode.
