# Authoring Specs with Agents

Asking an agent to produce a complete spec for a complex system in one pass is the most common way to get a spec that looks right but isn't. The problem isn't the agent — it's the task framing. Spec authoring is not generation; it's design. And design can't be done in one shot.

## Why one-pass generation fails

Consider a prompt like: *"Produce an AASDD spec for an app that models a city's water infrastructure on a map."*

The agent faces a fundamentally under-specified problem. Water infrastructure could mean mains, treatment plants, meters, sensors, valves, incidents, maintenance schedules, or all of the above. The map could be read-only or interactive. The "app" could be for operators, regulators, or the public. None of this is resolvable from the prompt.

Two failure modes follow directly:

**The agent doesn't ask enough questions.** Rather than surfacing the ambiguity, it makes assumptions — usually plausible-sounding ones that happen to be wrong for your use case. You get a spec that looks complete but models a different system than you intended. The invariants will be internally consistent but wrong. You won't notice until implementation is partial and the decisions are expensive to reverse.

**The agent hallucinates under context pressure.** A large spec requires holding many interconnected decisions in context simultaneously — ability contracts, concept types, invariant consistency, cross-references. As the spec grows, the model's context fills and coherence degrades. Type names drift. Invariants reference fields that don't exist. Failure modes become circular. The output looks like a spec but doesn't hold together.

## The right framing

Spec authoring is an iterative design process. The spec is the *output* of thinking through a problem — you discover the right abilities by decomposing, discover the right types by writing ability contracts, discover gaps by trying to write invariants. You can't skip the process and get the output.

An agent is useful as a **drafting tool within that process**, not as a replacement for it. The workflow:

1. **Understand what you want before involving an agent.** This doesn't mean a formal document — notes on a notepad, rough sketches, a basic flow diagram, proposed user experience flows. The form doesn't matter. What matters is that you have enough clarity about what the implementation should do that you can give the agent something concrete to work with. Vague input produces plausible-sounding but wrong specs. Start small if your requirements aren't fully formed yet — draft one ability at a time while you continue clarifying the rest.

2. **Work one artifact at a time.** Ask the agent to draft a single `ability.md`, a single `concept.md`, one state machine. Providing the spec structure piecemeal keeps the agent in a bounded context where it can reason precisely. Never ask for the entire spec in one go.

3. **Review each artifact against the authoring rules before continuing.** Agents will produce plausible-looking invariants that don't satisfy the verifiability requirement — "the output is valid," "the result is correct." Reject these. Ask for conditions precise enough to reproduce in a test. An agent that hallucinates a field name in an invariant will propagate that error to every subsequent artifact that references it.

4. **Decide concept domains before defining types — and define types in response to ability contracts, not speculatively.** Domain boundaries give types a home — without them, types accumulate without structure and relationships between them become unclear. Define the domain names and their rough responsibilities first; then define the types within each domain. When working with an agent, give it the domain structure explicitly before asking it to draft types — otherwise it will invent its own groupings.

    A type that no ability references is an orphan: it has no contract to anchor it, no way to verify it belongs, and no test obligation. Draft the ability first — even just its Purpose and rough inputs and outputs — then derive the types it needs. The only exception is caller-supplied types, which are defined by an external spec and arrive as opaque primitives.

5. **Let the spec reveal gaps.** When an invariant can't be written precisely, or a failure mode condition can't be stated reproducibly, that's the spec telling you something is underspecified. Do not paper over it with vague language. Stop, resolve the ambiguity, then continue.

## When is the spec ready to implement?

An ability is ready to implement when:

- Its inputs and outputs are typed and named
- Every invariant is statable as a code-checkable condition
- Every failure mode condition is precise enough to reproduce in a test
- Every type it references is defined in `concepts/`

You do not need the entire spec to be complete before writing any code. Implement ability by ability as each one reaches this bar. Abilities that depend on outputs from unfinished abilities simply wait.

When you reach this bar for the first ability you intend to ship, transition to [From Spec to Implementation](From-Spec-to-Implementation).

## The author is responsible

The agent drafts; the author decides. Every invariant, failure mode, and type that enters the spec is a commitment the implementation will be tested against. If an agent drafts a failure mode you don't fully understand, don't accept it — ask the agent to explain it, then rewrite it in your own language.

A spec with plausible-looking artifacts that were never interrogated is worse than a smaller, incomplete spec. The incomplete spec at least tells you where the work still is.
