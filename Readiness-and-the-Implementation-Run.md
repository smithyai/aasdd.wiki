[PROCESS.md](https://github.com/smithyai/aasdd/blob/main/PROCESS.md) defines the readiness gate and the implementation run as rules. This page is about running them: what the tool checks for you, how to do the one check it cannot, what to hand an agent, and what to do with what comes back.

## What `1.0.0` means

Below `1.0.0` a spec is a draft. Sections may be `_Pending._`, decisions may be `_Open._`, and success criteria may name no scenario yet. `aasdd verify` checks structure and references but stays silent about coverage.

At `1.0.0` the same command applies every readiness condition: no pending sections, no open decisions, every criterion with a scenario, every root failure mode and every state machine transition in a scenario trace, every non-leaf ability with a Composition. Bumping the version is therefore not a declaration; it is a request to be checked.

The one condition no tool can check is the last one: that every test can be derived from the spec without asking the author a question. That is the dry run.

## Running the gate

1. **Verify.** Run `aasdd verify --verbose <spec>` at your current draft version and fix every error. Warnings about table padding mean the files are not in canonical form; `aasdd export` followed by `aasdd import` regenerates them.
2. **Bump and verify again.** Set `**Version:** 1.0.0` and run verify. Everything it reports now is a coverage gap: a criterion without a scenario, a failure mode no scenario diverges on, a transition no trace crosses. Write the scenarios; they are the acceptance suite, and each one is short.
3. **The dry run.** Hand the spec to an agent with the instruction below. It writes tests, not implementation, and it records every question as an open decision.
4. **Close what it surfaced.** Read the open decisions, close them, and write what each one fixes into the invariants or failure modes of the abilities it names. Run verify. Repeat the dry run until it completes with no questions.

A dry run that raises no questions is the gate. It costs a fraction of an implementation, and it is the step that days of reviewing running code would otherwise pay for.

### An instruction for the dry run

````markdown
This spec is at 1.0.0. Do not implement anything.

For every ability, derive the tests IMPLEMENTATION.md obliges: one per invariant, one per
failure mode, one integration test per scenario, and one for each Idempotency section.
Write them as test code against the contracts the spec defines, with test doubles for
every decision that names an external service.

If writing any test would require you to decide something the spec does not decide —
a value it does not define, a case no scenario covers, two invariants that conflict —
do not decide it. Add a decision under decisions/ whose Context names the ability, whose
Requirement states what the test needs to know, whose Options lists the readings you
considered, and whose Decision is _Open._. Then move on.

Finish with a list of the open decisions you recorded. If the list is empty, say so.
````

## Running the implementation run

The spec is at `1.0.0` and the dry run raised nothing. Copy the agent instructions block from [IMPLEMENTATION.md](https://github.com/smithyai/aasdd/blob/main/IMPLEMENTATION.md#agent-instructions) into the implementation repository, and start the run with the spec and that block as the whole of its context.

What the agent does is fixed by [PROCESS.md](https://github.com/smithyai/aasdd/blob/main/PROCESS.md#the-implementation-run):

- Contracts first, then abilities in the order the Composition tables and the state machine dictate; a delegated ability is a dependency on the other spec's implementation.
- Tests before implementation, for every ability.
- It may add a failure mode it discovers, with its condition, effect, and test. It changes nothing else in the spec.
- When the spec does not answer a question — the dry run cannot catch everything, because some questions only appear once code exists — it records an open decision, skips the ability and everything that depends on it, and continues. It never guesses.

The run ends with a report. Ask for it in this shape:

````markdown
## Run report

### Implemented
- ExtractLinks — 3 invariant tests, 1 failure mode test, all passing
- …

### Skipped
- VerifyLink — blocked by decision RedirectHandling
- CheckDocument — depends on VerifyLink

### Open decisions
- decisions/redirect-handling/decision.md — Context names VerifyLink
````

## Closing

For each open decision in the report: close it, write the behavior it fixes into the invariants or failure modes of the abilities it names, and add the scenario if it changed an observable outcome. Bump the version by the table in [METHODOLOGY.md](https://github.com/smithyai/aasdd/blob/main/METHODOLOGY.md#spec-versioning) — a minor bump for new abilities, inputs, or types; a patch bump otherwise. Then start the next run for the skipped abilities and any ability whose contract changed. Nothing else is touched.

Two rounds is the normal shape: one long autonomous run, one short closing round. A run that comes back with a long list of open decisions is telling you the dry run was skipped or rushed, not that the methodology failed.

## When the run is done

Every ability is implemented and every spec-derived test passes. From here the development cycle in [From Spec to Implementation](From-Spec-to-Implementation) applies: the spec changes first and stays complete, the version is bumped, tests are re-derived, and the implementation follows. A spec at `1.0.0` never returns to draft; a change that would need a pending section or an open decision is made complete before the version moves.

## Two ways to use the gate

The gate and the run apply per spec. Authoring an entire product as one spec and running it once is one way to use them. Splitting the product into several specs, delegating between them, and taking each through its own gate as it becomes ready is the other. The methodology is the same in both cases; only the granularity differs, and the delegation rules in [METHODOLOGY.md](https://github.com/smithyai/aasdd/blob/main/METHODOLOGY.md#delegation) are what make the second way work.
