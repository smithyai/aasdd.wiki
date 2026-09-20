A spec's canonical form is the directory of markdown files defined by [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md). But because those templates are fully deterministic, a spec can also be represented as structured data — JSON, YAML, or any format that captures the same information losslessly.

[METHODOLOGY.md](https://github.com/smithyai/aasdd/blob/main/METHODOLOGY.md#structured-representations) defines the abstract concept. This page describes the requirements for structured representations and documents how [aasdd-cli](https://github.com/smithyai/aasdd-cli) implements them.

## Requirements

A structured representation is valid if:

- The conversion between structured and markdown is **lossless** — no spec construct is dropped, renamed, or reordered.
- **Round-tripping** produces an identical result: structured → markdown → structured yields the same structured output, and markdown in canonical form → structured → markdown yields the same bytes.
- The structured form captures every construct the markdown form does: spec metadata and the vision sections, abilities (including nesting, Composition, Idempotency, and delegation), concepts (including domains and enums), decisions (including Options and whether the decision is open), scenarios (including the Example), the state machine, invariants, failure modes, placeholders, and custom sections.

AASDD does not prescribe a schema. Any schema that satisfies the requirements above is equally valid.

## Why markdown is canonical

Agents consume specs in their markdown form directly. A well-structured markdown document — headings, prose, tables — is not a limitation compared to JSON; it is an advantage. Agents parse and reason over natural language far more reliably than they navigate deeply nested objects with opaque keys. A spec written in prose with clear section structure gives an agent the same information as a JSON schema, plus the semantic context that makes it unambiguous. The formatting conventions in [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md) exist precisely to make specs both human-readable and agent-consumable without sacrificing either.

The **canonical padded table form** is what makes byte-identical round-trips possible. Every cell is padded to its column width and every separator cell spans the column. A spec written in any other spacing is still parsed correctly; it is simply reformatted on the way out, and `aasdd verify` reports the drift as a warning.

## Tooling

[aasdd-cli](https://github.com/smithyai/aasdd-cli) provides `aasdd export` and `aasdd import` commands that convert between markdown and a JSON structured representation. This is not the only valid structured representation — any tool that can faithfully represent a spec's data and losslessly reconstruct it into a conforming markdown directory is equally valid. What matters is fidelity, not the schema.

## Notes on the aasdd-cli representation

- **Tables preserve their markdown structure** — `headers` and `rows` arrays mirror the original table columns, including backtick-wrapped identifiers and relative-path type links.
- **The vision sections** of `spec.md` appear as `purpose`, `non_goals`, and `success_criteria` (a table with Criterion, Abilities, and Scenarios columns).
- **Sub-abilities nest** under `sub_abilities`, mirroring the directory hierarchy. A parent's `composition` table and an ability's `idempotency` text are their own fields.
- **A delegated ability** carries `spec` and `spec_version` and no section content.
- **Placeholders** are recorded per section: `"placeholders": {"Failure Modes": "Pending"}` means the section read `_Pending._`. `None`, `Pending`, and `Open` are the three values, and they are never confused with content.
- **Decisions** carry `options` and, when open, `"placeholders": {"Decision": "Open"}`.
- **Scenarios** carry the `example` prose when present. The **state machine**, if defined, appears as a top-level object.
- **Enum types** use a Value/Meaning table instead of a Name/Type/Description properties table — the same distinction the markdown templates make.
- **Custom sections** are preserved as an array of `{heading, content}` objects, maintaining round-trip fidelity for author-defined sections.
- **Paths are not stored** in the structured form — they are reconstructed from headings during import by the naming rule in the conventions: words are lowercased and joined with hyphens, splitting PascalCase at each capital, so `Approved Content` and `ApprovedContent` both become `approved-content/`.
- **Line endings are normalized** on export; the JSON never contains carriage returns, and import always writes LF.
