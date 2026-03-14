A spec's canonical form is the directory of markdown files defined by [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md). But because those templates are fully deterministic, a spec can also be represented as structured data — JSON, YAML, or any format that captures the same information losslessly.

[METHODOLOGY.md](https://github.com/smithyai/aasdd/blob/main/METHODOLOGY.md#structured-representations) defines the abstract concept. This page shows concrete examples using the [link-checker](https://github.com/smithyai/aasdd/tree/main/examples/link-checker) example spec.

## Requirements

A structured representation is valid if:

- The conversion between structured and markdown is **lossless** — no spec construct is dropped, renamed, or reordered.
- **Round-tripping** produces an identical result: structured → markdown → structured yields the same structured output.
- The structured form captures every construct the markdown form does: spec metadata, abilities (including nesting), concepts (including domains and enums), decisions, scenarios, state machines, invariants, failure modes, idempotency, and visualizations.

AASDD does not prescribe a schema. The examples below are illustrative — any schema that satisfies the requirements above is valid.

## JSON

The link-checker spec as a single JSON document:

```json
{
  "aasdd": "v1",
  "version": "1.0.0",
  "name": "Link Checker",
  "summary": "Accepts a document and returns a report indicating which of its links are alive, dead, or unreachable.",
  "invariants": [
    "Every link extracted from the document appears in the report exactly once.",
    "The report's total count equals the number of unique links in the document."
  ],
  "visualization": "graph TD\n    D[\"Document\"] --> CD[\"CheckDocument\"]\n    CD --> R[\"DocumentReport\"]\n    click CD \"abilities/check-document/\"",
  "abilities": [
    {
      "name": "CheckDocument",
      "purpose": "Extracts all links from a document and verifies each one, returning a full report.",
      "inputs": [
        {"name": "document", "type": "Document", "description": "The document to check."}
      ],
      "outputs": [
        {"name": "report", "type": "DocumentReport", "description": "The verification results for all links in the document."}
      ],
      "invariants": [
        "Every link in document appears in report exactly once.",
        "report.total equals the number of unique links in document."
      ],
      "failure_modes": [
        {
          "name": "UnparsableDocument",
          "condition": "The document content cannot be parsed to extract links.",
          "effect": "Error propagated to caller."
        }
      ],
      "visualization": "graph TD\n    D[\"Document\"] --> EL[\"ExtractLinks\"]\n    EL -->|\"list of Link\"| VL[\"VerifyLink\"]\n    VL -->|\"list of LinkResult\"| R[\"DocumentReport\"]\n    click EL \"extract-links/\"\n    click VL \"verify-link/\"",
      "abilities": [
        {
          "name": "ExtractLinks",
          "purpose": "Parses a document and returns all unique links found within it.",
          "inputs": [
            {"name": "document", "type": "Document", "description": "The document to parse."}
          ],
          "outputs": [
            {"name": "links", "type": "list of Link", "description": "All unique links found in the document."}
          ],
          "invariants": ["links contains no duplicates.", "If the document contains no links, links is empty."],
          "failure_modes": [
            {
              "name": "UnparsableDocument",
              "condition": "The document content cannot be parsed.",
              "effect": "Error propagated to caller."
            }
          ]
        },
        {
          "name": "VerifyLink",
          "purpose": "Checks whether a single link is reachable and returns its status.",
          "inputs": [
            {"name": "link", "type": "Link", "description": "The link to verify."}
          ],
          "outputs": [
            {"name": "result", "type": "LinkResult", "description": "The verification outcome for the link."}
          ],
          "invariants": ["result.link equals the input link."],
          "failure_modes": [
            {
              "name": "UnreachableHost",
              "condition": "The host cannot be contacted.",
              "effect": "Returns a result with status Unreachable."
            }
          ],
          "idempotency": "Invoking with the same link may return different results if the link's target changes between invocations. Not idempotent."
        }
      ]
    }
  ],
  "concepts": [
    {
      "domain": "Document",
      "description": "Types representing the input document and the links it contains.",
      "types": [
        {
          "name": "Document",
          "description": "A piece of content that may contain links.",
          "properties": [
            {"name": "content", "type": "text", "description": "The raw document content."}
          ]
        },
        {
          "name": "Link",
          "description": "A URL found within a document.",
          "properties": [
            {"name": "url", "type": "text", "description": "The URL string."}
          ]
        }
      ]
    },
    {
      "domain": "Results",
      "description": "Types representing the outcome of link verification.",
      "types": [
        {
          "name": "LinkStatus",
          "description": "The outcome of verifying a single link.",
          "enum": [
            {"value": "Alive", "meaning": "The link responded successfully."},
            {"value": "Dead", "meaning": "The link returned an error response."},
            {"value": "Unreachable", "meaning": "The host could not be contacted."}
          ]
        },
        {
          "name": "LinkResult",
          "description": "The verification result for a single link.",
          "properties": [
            {"name": "link", "type": "Link", "description": "The link that was verified."},
            {"name": "status", "type": "LinkStatus", "description": "The outcome of verifying the link."}
          ]
        },
        {
          "name": "DocumentReport",
          "description": "A summary of all link verification results for a document.",
          "properties": [
            {"name": "results", "type": "list of LinkResult", "description": "The individual result for each link."},
            {"name": "total", "type": "number", "description": "Total number of links checked."},
            {"name": "alive", "type": "number", "description": "Number of links with status Alive."},
            {"name": "dead", "type": "number", "description": "Number of links with status Dead."},
            {"name": "unreachable", "type": "number", "description": "Number of links with status Unreachable."}
          ]
        }
      ]
    }
  ],
  "decisions": [
    {
      "name": "DocumentTransport",
      "context": "CheckDocument accepts a Document as its root-level input. That document must arrive from outside the system, which requires choosing a transport mechanism.",
      "requirement": "The implementation must provide a way for a caller to submit a Document and receive back a DocumentReport.",
      "decision": "HTTP \u2014 the caller submits the document as the request body and receives the report in the response."
    }
  ],
  "scenarios": [
    {
      "name": "AllLinksAlive",
      "description": "A document contains only valid, reachable links.",
      "trace": ["CheckDocument", "ExtractLinks", "VerifyLink"],
      "steps": [
        "`ExtractLinks` returns three unique links.",
        "`VerifyLink` returns `Alive` for each link.",
        "Report shows total: 3, alive: 3, dead: 0, unreachable: 0."
      ],
      "example": "A README with three GitHub URLs. All three hosts respond with 200. The report lists all three as Alive."
    },
    {
      "name": "MixedResults",
      "description": "A document contains links with different verification outcomes.",
      "trace": ["CheckDocument", "ExtractLinks", "VerifyLink"],
      "steps": [
        "`ExtractLinks` returns three unique links.",
        "`VerifyLink` returns `Alive` for the first, `Dead` for the second, and `Unreachable` for the third.",
        "Report shows total: 3, alive: 1, dead: 1, unreachable: 1."
      ],
      "example": "A blog post links to a live homepage, a removed page returning 404, and a domain whose DNS no longer resolves. The report reflects one of each status."
    }
  ]
}
```

## YAML

The same spec in YAML:

```yaml
aasdd: v1
version: 1.0.0
name: Link Checker
summary: >-
  Accepts a document and returns a report indicating which of its links
  are alive, dead, or unreachable.

invariants:
  - Every link extracted from the document appears in the report exactly once.
  - The report's total count equals the number of unique links in the document.

abilities:
  - name: CheckDocument
    purpose: >-
      Extracts all links from a document and verifies each one,
      returning a full report.
    inputs:
      - name: document
        type: Document
        description: The document to check.
    outputs:
      - name: report
        type: DocumentReport
        description: The verification results for all links in the document.
    invariants:
      - Every link in document appears in report exactly once.
      - report.total equals the number of unique links in document.
    failure_modes:
      - name: UnparsableDocument
        condition: The document content cannot be parsed to extract links.
        effect: Error propagated to caller.
    abilities:
      - name: ExtractLinks
        purpose: Parses a document and returns all unique links found within it.
        inputs:
          - name: document
            type: Document
            description: The document to parse.
        outputs:
          - name: links
            type: list of Link
            description: All unique links found in the document.
        invariants:
          - links contains no duplicates.
          - If the document contains no links, links is empty.
        failure_modes:
          - name: UnparsableDocument
            condition: The document content cannot be parsed.
            effect: Error propagated to caller.
      - name: VerifyLink
        purpose: Checks whether a single link is reachable and returns its status.
        inputs:
          - name: link
            type: Link
            description: The link to verify.
        outputs:
          - name: result
            type: LinkResult
            description: The verification outcome for the link.
        invariants:
          - result.link equals the input link.
        failure_modes:
          - name: UnreachableHost
            condition: The host cannot be contacted.
            effect: Returns a result with status Unreachable.
        idempotency: >-
          Invoking with the same link may return different results if the
          link's target changes between invocations. Not idempotent.

concepts:
  - domain: Document
    description: Types representing the input document and the links it contains.
    types:
      - name: Document
        description: A piece of content that may contain links.
        properties:
          - name: content
            type: text
            description: The raw document content.
      - name: Link
        description: A URL found within a document.
        properties:
          - name: url
            type: text
            description: The URL string.

  - domain: Results
    description: Types representing the outcome of link verification.
    types:
      - name: LinkStatus
        description: The outcome of verifying a single link.
        enum:
          - value: Alive
            meaning: The link responded successfully.
          - value: Dead
            meaning: The link returned an error response.
          - value: Unreachable
            meaning: The host could not be contacted.
      - name: LinkResult
        description: The verification result for a single link.
        properties:
          - name: link
            type: Link
            description: The link that was verified.
          - name: status
            type: LinkStatus
            description: The outcome of verifying the link.
      - name: DocumentReport
        description: A summary of all link verification results for a document.
        properties:
          - name: results
            type: list of LinkResult
            description: The individual result for each link.
          - name: total
            type: number
            description: Total number of links checked.
          - name: alive
            type: number
            description: Number of links with status Alive.
          - name: dead
            type: number
            description: Number of links with status Dead.
          - name: unreachable
            type: number
            description: Number of links with status Unreachable.

decisions:
  - name: DocumentTransport
    context: >-
      CheckDocument accepts a Document as its root-level input. That document
      must arrive from outside the system, which requires choosing a transport
      mechanism.
    requirement: >-
      The implementation must provide a way for a caller to submit a Document
      and receive back a DocumentReport.
    decision: >-
      HTTP \u2014 the caller submits the document as the request body and receives
      the report in the response.

scenarios:
  - name: AllLinksAlive
    description: A document contains only valid, reachable links.
    trace:
      - CheckDocument
      - ExtractLinks
      - VerifyLink
    steps:
      - "`ExtractLinks` returns three unique links."
      - "`VerifyLink` returns `Alive` for each link."
      - "Report shows total: 3, alive: 3, dead: 0, unreachable: 0."
    example: >-
      A README with three GitHub URLs. All three hosts respond with 200.
      The report lists all three as Alive.

  - name: MixedResults
    description: A document contains links with different verification outcomes.
    trace:
      - CheckDocument
      - ExtractLinks
      - VerifyLink
    steps:
      - "`ExtractLinks` returns three unique links."
      - >-
        `VerifyLink` returns `Alive` for the first, `Dead` for the second,
        and `Unreachable` for the third.
      - "Report shows total: 3, alive: 1, dead: 1, unreachable: 1."
    example: >-
      A blog post links to a live homepage, a removed page returning 404,
      and a domain whose DNS no longer resolves. The report reflects one
      of each status.
```

## Notes

- **Folder properties are alphabetical** — abilities, concepts, decisions, scenarios. Spec metadata (name, version, summary, invariants, visualization) comes first.
- **Sub-abilities nest** under their parent’s `abilities` array, mirroring the directory hierarchy.
- **Enum types** use an `enum` array instead of `properties` — the same distinction the markdown templates make.
- **Type references** use plain names (`Document`, `LinkResult`) rather than relative paths — the structured form doesn’t need filesystem-relative links because all types are in the same document.
- **Visualizations** are stored as raw Mermaid strings. They’re optional in both forms.
- **Scenario traces** are arrays of ability names (or state names when the spec defines a state machine). The `example` field is optional, matching the optional `### Example` section in the markdown template.
- **State machines** follow the same pattern — an object with the fields from the `state-machine.md` template. The link-checker spec has no state machine, so it’s omitted here. See the [content-moderation](https://github.com/smithyai/aasdd/tree/main/examples/content-moderation) example for a spec with one.
