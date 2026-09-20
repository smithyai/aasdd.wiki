Welcome to the wiki for [Ability-Anchored Spec-Driven Development (AASDD)](https://github.com/smithyai/aasdd) — a spec-driven methodology for building software from language-agnostic specifications structured around **abilities**.

> The specification is the single source of truth. Implementation follows.

The methodology is at **v2**. Its rules live in four documents: [METHODOLOGY.md](https://github.com/smithyai/aasdd/blob/main/METHODOLOGY.md) (what a spec is), [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md) (how its files are written), [PROCESS.md](https://github.com/smithyai/aasdd/blob/main/PROCESS.md) (how a spec is authored, when it is ready, and how it becomes code), and [IMPLEMENTATION.md](https://github.com/smithyai/aasdd/blob/main/IMPLEMENTATION.md) (how constructs translate to code and tests). This wiki holds guidance for applying them; it defines no rules of its own.

---

## Pages

- [Why "Abilities"](Why-Abilities) — Why this term instead of component, service, or module
- [What AASDD Is Not](What-AASDD-Is-Not) — Common misconceptions and boundaries
- [Using Agents](Using-Agents) — Spec authoring, the readiness gate, and the implementation run, and what the human does in each
- [Authoring Specs with Agents](Authoring-Specs-with-Agents) — Why one-pass generation fails and how to work one level at a time
- [Iterative Decomposition](Iterative-Decomposition) — A worked example: from a one-sentence idea to a spec that passes the gate
- [Readiness and the Implementation Run](Readiness-and-the-Implementation-Run) — Passing the gate, the test-derivation dry run, and closing what the run leaves open
- [From Spec to Implementation](From-Spec-to-Implementation) — How a completed spec translates to working code
- [Recovering from Spec Drift](Recovering-from-Spec-Drift) — How to detect and fix divergence between spec and implementation
- [Spec Coverage](Spec-Coverage) — Drift, unimplemented constructs, and how to measure both
- [Custom Sections](Custom-Sections) — Author-defined sections for figures, notes, and references
- [Structured Representations](Structured-Representations) — JSON and YAML equivalents of a markdown spec

---

## Quick Links

- [README](https://github.com/smithyai/aasdd#readme) — Document index and what changed in v2
- [aasdd-cli](https://github.com/smithyai/aasdd-cli) — Verify, scaffold, export, import, diff, and graph specs
- [LICENSE](https://github.com/smithyai/aasdd/blob/main/LICENSE)
