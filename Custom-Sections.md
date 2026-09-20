Any spec file (`spec.md`, `ability.md`, `concept.md`, `scenario.md`, `state-machine.md`, `decision.md`) may include additional `###` sections after all required and recognized optional sections. These are **custom sections** — the methodology does not define, interpret, or enforce them.

## Rules

Custom sections follow two rules:

1. **Position.** They must appear after all required and recognized optional sections. In an `ability.md` that means after Inputs, Outputs, Invariants, Failure Modes, Idempotency, and Composition; in a `decision.md` after Context, Requirement, Options, and Decision; in a `scenario.md` after the Example. A custom section interleaved with recognized sections violates the file templates defined in [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md), which fix section order, and `aasdd verify` reports it.
2. **No methodology semantics.** The methodology does not define, interpret, or enforce them. How tooling handles custom sections is up to the tooling — [aasdd-cli](https://github.com/smithyai/aasdd-cli) preserves them as raw markdown during round-trip operations, but other parsers are free to map them to structured data, ignore them, or handle them however they choose.

Beyond this, custom sections have no constraints — name them anything, put any markdown content in them. A custom section's content is never a placeholder: `_None._`, `_Pending._`, and `_Open._` have meaning only in recognized sections.

## When to use them

Custom sections are for supplementary material that is useful alongside the spec but carries no methodology semantics. Common uses:

### Figures and diagrams

An ability with sub-abilities may benefit from a diagram of the flow its Composition table defines:

````markdown
### Decomposition

```mermaid
graph TD
    D["Document"] --> EL["ExtractLinks"]
    EL -->|"list of Link"| VL["VerifyLink"]
    VL -->|"list of LinkResult"| R["DocumentReport"]
    click EL "extract-links/"
    click VL "verify-link/"
```
````

This is not a methodology construct — it is a visual aid. The data flow itself belongs in the Composition section, which is what tooling and implementing agents read; a diagram that disagrees with the Composition table is wrong, not authoritative.

### Implementation notes

An ability spec might include notes about implementation considerations that don't affect the contract:

````markdown
### Notes

The `--verbose` and `--progress` flags inherited from the root command have no effect on `export`.
````

Notes like this are context for implementers — they do not define inputs, outputs, invariants, or failure modes.

### External references

A decision file might link to supporting material:

````markdown
### References

- [gRPC Performance Best Practices](https://grpc.io/docs/guides/performance/)
- Internal ADR-0042: Transport selection criteria
````

### Migration guidance

A concept file might note changes to a type across spec versions:

````markdown
### Migration from v4 to v5

In v4, `status` was a free-text field. In v5, it is an enum. Implementations migrating from v4 should map unrecognized status values to `Unknown`.
````

## What custom sections are not

Custom sections do not replace required sections. If information belongs in an invariant, a failure mode, a type definition, or a decision, it must go there — not in a custom section. A custom section with behavioral rules that should be invariants is a spec that is incomplete, not a spec that uses custom sections well. An open question parked in a Notes section is invisible to the readiness gate; the same question as an open decision is counted.

Custom sections also do not carry test obligations. The methodology defines test obligations for invariants, failure modes, scenarios, and idempotency. Nothing in a custom section generates a test.
