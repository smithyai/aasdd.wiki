Asking an agent to produce a complete spec for a complex system in one pass is the most common way to get a spec that looks right but isn't. The problem isn't the agent — it's the task framing. Spec authoring is not generation; it's design. And design can't be done in one shot.

## Why one-pass generation fails

Consider a prompt like: *"Produce an AASDD spec for an app that models a city's water infrastructure on a map."*

The agent faces a fundamentally under-specified problem. Water infrastructure could mean mains, treatment plants, meters, sensors, valves, incidents, maintenance schedules, or all of the above. The map could be read-only or interactive. The "app" could be for operators, regulators, or the public. None of this is resolvable from the prompt.

Two failure modes follow directly:

**The agent doesn't ask enough questions.** Rather than surfacing the ambiguity, it makes assumptions — usually plausible-sounding ones that happen to be wrong for your use case. You get a spec that looks complete but models a different system than you intended. The invariants will be internally consistent but wrong. You won't notice until implementation is partial and the decisions are expensive to reverse.

**The agent hallucinates under context pressure.** A large spec requires holding many interconnected decisions in context simultaneously — ability contracts, concept types, invariant consistency, cross-references. As the spec grows, the model's context fills and coherence degrades. Type names drift. Invariants reference fields that don't exist. Failure modes become circular. The output looks like a spec but doesn't hold together.

v2 gives both failure modes a construct to land in instead of a guess. An assumption the agent would otherwise make silently is an **open decision** with its options listed. A part of the tree the agent has not reached yet is a **pending** section, and the spec stays conformant around it. The framing below is how to use them.

## The right framing

Spec authoring is an iterative design process. The spec is the *output* of thinking through a problem — you discover the right abilities by decomposing, discover the right types by writing ability contracts, discover gaps by trying to write invariants. You can't skip the process and get the output.

An agent is useful as a **drafting tool within that process**, not as a replacement for it. The workflow follows [PROCESS.md](https://github.com/smithyai/aasdd/blob/main/PROCESS.md#authoring):

1. **Write the vision before involving an agent.** `spec.md` comes first: the summary sentence, Purpose, Non-Goals, and Success Criteria. Each criterion is an outcome someone outside the system can observe. This is the one artifact the agent cannot draft for you, because it is the thing everything else is judged against. It does not have to be polished — a criterion you can state is worth more than a paragraph you cannot.

2. **Derive the root abilities as stubs.** One root ability for each distinct thing the system does for someone outside it, each with a purpose sentence and `_Pending._` in every required section. Name them in the Abilities column of the criteria they serve. Ask the agent to propose the split; decide it yourself.

3. **Work one level at a time.** For the ability being decomposed: ask the agent to sketch its sub-abilities as stubs and write the Composition table (or the state machine, when the children execute in a coordinated lifecycle). Then ask for the scenarios this level must satisfy, including a divergence for every failure the parent reports. Review the scenarios and the Composition — not the type tables — and accept or change the shape. Only then ask for the contracts: inputs, outputs, invariants, failure modes, one sub-ability at a time. Never ask for the entire spec in one go.

4. **Never let the agent resolve an open choice silently.** Instruct it explicitly: if the vision, the parent's contract, and the scenarios do not determine an answer, record an open decision under `decisions/` with the options, and continue. Then close the decisions yourself at the review of each level. An agent that is allowed to guess produces the spec of a different system; an agent that is required to ask produces a list you can work through.

5. **Never accept an invariant that references a value the spec does not define.** Thresholds, limits, deadlines, and policies are inputs or concept types, or they are decisions. "If the score exceeds the threshold" is not an invariant until the threshold has a home.

6. **Decide concept domains before defining types — and define types in response to ability contracts, not speculatively.** Domain boundaries give types a home — without them, types accumulate without structure. Define the domain names and their rough responsibilities first; then define the types within each domain, as the contracts demand them. A type that no ability references is an orphan: it has no contract to anchor it and no test obligation.

7. **Review each artifact against the authoring rules before continuing.** Agents will produce plausible-looking invariants that don't satisfy the verifiability requirement — "the output is valid," "the result is correct." Reject these. Ask for conditions precise enough to reproduce in a test. Run `aasdd verify` after every change; the placeholders keep a half-written spec conformant, so a violation always means something is actually wrong.

8. **Let the spec reveal gaps.** When an invariant can't be written precisely, or a failure mode condition can't be stated reproducibly, that's the spec telling you something is underspecified. Do not paper over it with vague language. Record an open decision, or stop and resolve the ambiguity, then continue.

## When is the spec ready to implement?

A spec is ready when it passes the readiness gate in [PROCESS.md](https://github.com/smithyai/aasdd/blob/main/PROCESS.md#the-readiness-gate): no pending sections, no open decisions, every reference resolving, every non-leaf ability with a Composition, every criterion and every root failure mode and every transition covered by a scenario, and — the last condition — every test derivable from the spec without a question. Passing the gate is what `1.0.0` means. See [Readiness and the Implementation Run](Readiness-and-the-Implementation-Run) for how to run it.

You do not need to author the entire product as one spec before implementing anything. Teams that want to implement incrementally split the product into several specs, delegate between them, and take each through the gate on its own. What you cannot do is implement a spec that has not passed the gate and expect the run to need no human review; that is the trade the gate makes explicit.

## The author is responsible

The agent drafts; the author decides. Every invariant, failure mode, and type that enters the spec is a commitment the implementation will be tested against. If an agent drafts a failure mode you don't fully understand, don't accept it — ask the agent to explain it, then rewrite it in your own language. If an agent closes a decision you did not close, reopen it.

A spec with plausible-looking artifacts that were never interrogated is worse than a smaller, incomplete spec. The incomplete spec at least tells you where the work still is — and in v2 it tells you mechanically: `aasdd verify` counts the pending sections and open decisions between you and the gate.
