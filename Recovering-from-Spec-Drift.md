Spec drift is when the implementation moves ahead of the spec — features are shipped, behavior changes, but `spec.md` and the ability files are not updated. The spec stops describing the system. This page covers how to recognize it, what it means, and how to recover from it.

## What drift looks like

The most obvious signal: the spec version is behind the software release. If your software is at `1.2.4` and `spec.md` says `**Version:** 1.0.0`, something changed without spec coverage. But drift can also be subtler:

- An ability's failure modes no longer match what the code actually returns.
- A concept type has extra fields in the code that are not in `concept.md`.
- New abilities exist in the code with no corresponding `ability.md`.
- A decision was made — a new transport, a new storage backend — with no `decision.md`.
- Invariants in the spec are no longer enforced in the implementation, or new invariants are enforced that are not in the spec.

Any of these means the spec is no longer the source of truth. The spec has become documentation of a past version of the system.

## Why it matters

The methodology's central guarantee is that the spec is the contract. Consumers of the spec — other teams, downstream systems, agents working from it, anyone who reads it to understand the system — are depending on that. When the spec drifts, they get a false picture. Tests written from the spec test the wrong thing. Agents reasoning from an outdated spec produce code that agrees with the spec but contradicts the implementation. The longer drift goes unaddressed, the wider the gap becomes.

## The ground truth has shifted

When drift happens, the implementation becomes the ground truth — because the system is the system. The spec is wrong, not the code. Recovery means bringing the spec back into agreement with the system as it actually exists, then restoring the discipline under which the spec leads again.

Do not try to roll the implementation back to match the spec. The shipping system is the contract that users and dependents have already integrated against.

## How to recover

**Step 1: Audit the gap.**

Treat the last-good spec version as a baseline. Work through every change that went into the software between then and now:

- New abilities or sub-abilities added
- Changed inputs or outputs on existing abilities
- New or changed failure modes
- New concept types, or changed properties on existing ones
- Removed abilities or types
- Technology decisions made without a `decision.md`
- Invariants that were added, removed, or tightened

Source material: git history, changelogs, release notes, pull requests, and — if nothing else is available — the code itself.

**Step 2: Classify the changes.**

Apply the same versioning rules the spec would have used if written first:

| Change                                                           | Version impact |
| ---------------------------------------------------------------- | -------------- |
| Changed inputs or outputs, removed abilities, restructured types | Major          |
| New abilities, new optional inputs, new concept types            | Minor          |
| Wording, typo fixes, non-behavioral additions                    | Patch          |

This determines what the version number should be. If the software went from `1.0.0` to `1.2.4`, the spec version should follow — not because the intermediate versions existed in the spec, but because the current state of the software represents that contract level.

**Step 3: Write the spec for the current state.**

Update every file that is out of sync. Do not reconstruct intermediate spec versions that were never written — jump directly to current state. The version in `spec.md` should match the current software release.

For each new or changed ability, write or update its `ability.md`: purpose paragraph, inputs, outputs, invariants, failure modes. For each new concept type, update `concept.md`. For each decision that was made without documentation, write the `decision.md` now.

Undocumented behavior is the hardest part: if the code does something that no ability owns, that thing needs to go somewhere. Find the right `ability.md` and add it. If it is genuinely a new responsibility, it may need its own ability.

**Step 4: Verify.**

Run `aasdd verify` against the updated spec. Fix any remaining structural violations. Then cross-check: every failure path in the code should have a spec failure mode, and every failure mode in the spec should have a test.

**Step 5: Restore the cycle.**

Once the spec is current, restore the discipline: spec change first, then contracts, then tests, then implementation. Add `aasdd verify` to CI as part of a pre-release gate, so a version mismatch between the spec and the software release is caught automatically.

## What not to do

**Do not update the spec to justify what the implementation does.** That is the same as writing documentation after the fact — it starts from the wrong direction. The spec update should describe the behavior you intended to ship, even if you wrote it retroactively. If the implementation has behavior you cannot justify in a spec, that behavior should be reviewed, not documented.

**Do not skip intermediate versions.** If the software went from `1.0.0` to `1.2.4` through real changes, the spec version should end up at `1.2.4` (or wherever the current state warrants). Do not leave it at `1.0.0` and add a comment saying "implementation is ahead." Bring it current.

**Do not split the recovery across multiple PRs without a plan.** Partial spec updates create a spec that describes a chimera: some of the system as it was, some of it as it is. Ship the full recovery as one coherent change.

## Preventing it

Drift happens when the spec update step gets skipped under deadline pressure, or when teams treat the spec as optional documentation rather than a leading constraint. A few practices help:

- **Add `aasdd verify` to CI** with a check that the spec version matches the release tag. A mismatch blocks the release.
- **Require spec changes in PRs that add behavior.** If a PR adds an ability or changes an existing one, the `ability.md` must change in the same commit.
- **Review the spec, not just the code.** Spec files reviewed in pull requests get the same scrutiny as code. A change that only touches `.go` files (or equivalent) and also changes behavior should not pass review without a corresponding spec update.

The rule from [IMPLEMENTATION.md](https://github.com/smithyai/aasdd/blob/main/IMPLEMENTATION.md): implementation tracks the spec version. Drift is not a methodology feature — it is a process failure with a clear recovery path.
