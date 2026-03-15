A spec's canonical form is the directory of markdown files defined by [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md). But because those templates are fully deterministic, a spec can also be represented as structured data — JSON, YAML, or any format that captures the same information losslessly.

[METHODOLOGY.md](https://github.com/smithyai/aasdd/blob/main/METHODOLOGY.md#structured-representations) defines the abstract concept. This page describes the requirements for structured representations and documents how [aasdd-cli](https://github.com/smithyai/aasdd-cli) implements them.

## Requirements

A structured representation is valid if:

- The conversion between structured and markdown is **lossless** — no spec construct is dropped, renamed, or reordered.
- **Round-tripping** produces an identical result: structured → markdown → structured yields the same structured output.
- The structured form captures every construct the markdown form does: spec metadata, abilities (including nesting), concepts (including domains and enums), decisions, scenarios, the state machine (if present), invariants, failure modes, idempotency, and custom sections.

AASDD does not prescribe a schema. Any schema that satisfies the requirements above is equally valid. Tooling that operates on the structured form must be able to round-trip: structured → markdown → structured must produce an identical result.

## Why markdown is canonical

Agents consume specs in their markdown form directly. A well-structured markdown document — headings, prose, tables — is not a limitation compared to JSON; it is an advantage. Agents parse and reason over natural language far more reliably than they navigate deeply nested objects with opaque keys. A spec written in prose with clear section structure gives an agent the same information as a JSON schema, plus the semantic context that makes it unambiguous. The formatting conventions in [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md) exist precisely to make specs both human-readable and agent-consumable without sacrificing either.

## Tooling

[aasdd-cli](https://github.com/smithyai/aasdd-cli) provides `aasdd export` and `aasdd import` commands that convert between markdown and a JSON structured representation. This is not the only valid structured representation — any tool that can faithfully represent a spec's data and losslessly reconstruct it into a conforming markdown directory is equally valid. What matters is fidelity, not the schema.

## Notes
- **Tables preserve their markdown structure** — `headers` and `rows` arrays mirror the original table columns, including backtick-wrapped identifiers and relative-path type links.
- **Sub-abilities nest** under `sub_abilities`, mirroring the directory hierarchy.
- **Enum types** use a Value/Meaning table instead of a Name/Type/Description properties table — the same distinction the markdown templates make.
- **Custom sections** are preserved by `aasdd-cli` as an array of `{heading, content}` objects, maintaining round-trip fidelity for author-defined sections. Other tooling may handle them differently.
- **Scenarios** appear as an additional top-level array when present. The **state machine**, if defined, appears as a top-level object.
- **Paths are not stored** in the structured form — they are reconstructed from headings during import (PascalCase heading → kebab-case directory name).
