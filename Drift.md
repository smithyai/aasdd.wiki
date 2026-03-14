# Drift

Drift is when the implementation diverges from the spec — either doing something different than the spec says, or doing more than the spec says. It is distinct from incomplete implementation: an ability that hasn't been built yet is simply unfinished work. Drift is about code that exists but doesn't match the spec that governs it.

## What drift looks like

**Implementation does more than the spec says.** An ability that modifies shared state the spec doesn't mention. A failure mode that silently swallows an error the spec requires to surface. A retry loop added during implementation because it seemed prudent. Extra validation on an input field the spec doesn't constrain. None of these are wrong on their face — but none of them are covered by the spec, which means they have no test obligation, no invariants, and no failure mode contract. They are behavior the spec cannot verify.

**Implementation does something different than the spec says.** An output field named or typed differently than the concept definition. A failure mode condition that doesn't match the spec — triggering on slightly different inputs, or returning a different shape. An invariant that silently holds most of the time but fails at an edge case the spec explicitly covers. This is the more dangerous form: the implementation appears to satisfy the spec but doesn't.

## Why drift is a spec correctness problem

The spec is the authority. Tests are derived from the spec. Invariants, failure modes, and output types are all test obligations — and they're test obligations because they appear in the spec, not because someone independently decided to test them. When the implementation drifts from the spec, two things break simultaneously:

1. **Tests derived from the spec no longer fully describe the system.** Behavior that exists in the implementation but not in the spec has no test at all. Behavior that diverges from the spec may pass implementation tests while failing the spec's actual requirement.

2. **The spec can no longer be trusted as a source of truth.** Drift turns the spec into documentation of what the system *approximately* does, not what it *actually* does. Every downstream decision made using the spec — integration contracts, new abilities that depend on this one's outputs, acceptance criteria — inherits that inaccuracy.

## How drift happens

The most common cause is implementation-time judgment. An implementer discovers that the spec's approach doesn't quite work, finds a fix, ships it, and means to update the spec later. Later doesn't come, or the spec update is written to retroactively justify what the code does rather than to actually evolve the design. The result is a spec that describes a system that no longer exists.

Agent-assisted implementation is a particularly common source of drift. An agent implementing from a spec will sometimes add handling not present in the spec — an extra guard, a fallback, an inferred edge case — because the behavior seems correct. It may be correct. But if it's not in the spec, it's not verified, not tested by contract, and not visible to anyone reading the spec to understand the system.

Drift also accumulates through small decisions: a renamed field, a slightly different error message, a response shape that technically satisfies the type but doesn't match the concept definition. Each instance is individually minor. Cumulatively, they mean the implementation and spec describe different systems.

## How to resolve drift

The resolution depends on which side is right.

**If the implementation is wrong:** Fix the implementation to match the spec. Do not adjust the spec to justify existing behavior. This is the common case — the spec was reviewed, the implementation deviated, and the spec is the correct description.

**If the implementation revealed a real gap or a spec error:** The implementation discovered something the spec missed or got wrong. In that case, the spec needs to change — but the process is the same as any spec evolution: update the spec first, follow the normal `spec → contracts → tests → implementation` cycle, and treat the implementation as not yet complete until the spec fully covers the new behavior. The implementation doesn't get to lead.

The one resolution that is never correct: updating the spec to describe what the implementation happens to do, without evaluating whether what the implementation does is actually right. A spec written to match existing code is not a spec. It's a post-hoc description with no design authority.

## Measuring drift

Drift is quantifiable, but the right unit isn't "features." A single feature might add several abilities, each with inputs, outputs, invariants, and failure modes. Another feature might add only one ability with one failure mode. Counting features collapses that difference.

The natural unit is the spec construct: an input, an output, an invariant, a failure mode, a concept field. Each construct either has a matching, correctly behaving implementation counterpart or it doesn't. The spec is finite and enumerable — which means drift is directly computable from it.

The two forms of drift are orthogonal and should be measured separately.

**Divergence drift** measures how much of the spec the implementation gets wrong:

$$D_{diverge} = \frac{|\text{spec constructs whose implementation doesn't match}|}{|\text{total spec constructs}|}$$

This is the more tractable measure. The spec is the enumerable side — you walk every construct and check whether the implementation satisfies it. AASDD already makes this computable: every spec construct has a test obligation, and a failing spec-derived test is a counted divergence. Test pass rate against spec-derived tests is a direct proxy for $1 - D_{diverge}$.

**Excess drift** measures how much of the implementation has no spec coverage:

$$D_{excess} = \frac{|\text{implementation constructs with no spec counterpart}|}{|\text{total implementation constructs}|}$$

This is harder to compute because "implementation constructs" are not naturally enumerable from code the way spec constructs are from markdown. There is no structural guarantee that an arbitrary codebase maps its units back to spec constructs. Two approaches make this tractable: explicit annotation in the implementation (each function or method tagged with the spec construct it implements), or a constrained implementation convention where implementation units map one-to-one to spec units by structure. Without one of those, excess drift requires a human to trace behavior back to spec — it cannot be fully automated.

A system with $D_{diverge} = 0$ and $D_{excess} = 0$ is in complete agreement with its spec. These scores move independently: an implementation can perfectly match every spec construct it implements while still doing a large amount of additional unspecced work, or it can have no excess behavior while diverging from spec on half its constructs. They are different problems with different resolutions.

## Drift and agents

When using an agent for spec-driven implementation, drift is a review obligation, not an edge case. Check the agent's output against the spec directly — types, field names, failure mode conditions, invariant assertions. Treat any implementation behavior not traceable to a spec construct as suspect. If the agent added it and the spec doesn't cover it, either remove it or update the spec first.

See [From Spec to Implementation](From-Spec-to-Implementation) for the full development cycle.
