# Using Agents

Agents interact with AASDD in two distinct modes. Mixing them up leads to poor results — an agent that treats spec authoring like implementation will write code prematurely; one that treats implementation like spec authoring will drift from the contract.

## Mode 1: Spec authoring

The agent helps write or refine the spec itself — `spec.md`, `ability.md`, `concept.md`, `decision.md`, and `state-machine.md`.

**When to use:** Any time the spec itself is the thing being changed — drafting from scratch, iterating on an incomplete design, or evolving an existing spec to reflect new requirements.

- **Drafting:** Design decisions are open. The spec is a working document; anything can change.
- **Evolving a Stable spec:** Every change has a semver consequence. Changes must not silently break the existing contract.

**What makes this work:** The structured markdown format defined in [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md) gives the agent unambiguous templates to fill in. Every file type has a canonical structure — the agent doesn't need to invent format, only content. Feed the agent the relevant templates and existing spec files as context, then ask it to draft or update specific artifacts.

**What to verify:** See [Authoring Specs with Agents](Authoring-Specs-with-Agents) for the full iterative workflow and common pitfalls.

## Mode 2: Spec-driven implementation

The agent implements code from a completed spec, translating abilities, concepts, invariants, and failure modes into working, tested code.

**When to use:** Once the spec is ready to implement against. What readiness means for an individual ability is defined in [Authoring Specs with Agents — When is the spec ready?](Authoring-Specs-with-Agents#when-is-the-spec-ready-to-implement). An ability can meet the bar even while adjacent abilities are still being designed.

**What makes this work:** [IMPLEMENTATION.md](https://github.com/smithyai/aasdd/blob/main/IMPLEMENTATION.md) contains ready-to-use instructions for this mode. Copy or reference the agent instructions block directly in the implementation repository. It tells the agent how to translate spec constructs to code, what order to implement in, and what tests to write.

**What to verify:** The spec is the authority. If the agent's output diverges from the spec — different types, missing failure modes, reordered steps — the spec wins. See [From Spec to Implementation](From-Spec-to-Implementation) for implementation order, testing obligations, and the development cycle.

## Why AASDD suits agents well

Both modes benefit from the same property: AASDD specs are written in structured markdown designed for deterministic consumption. Headings, tables, and prose carry semantic context that JSON or YAML schemas don't. An agent reading an `ability.md` file understands not just the shape of the data but the intent behind each field — because the spec is written to be read, not just parsed.

The formatting conventions exist precisely to make this reliable. A well-formed spec produces consistent, high-quality agent output in both modes.
