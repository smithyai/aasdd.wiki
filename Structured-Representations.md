A spec's canonical form is the directory of markdown files defined by [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md). But because those templates are fully deterministic, a spec can also be represented as structured data — JSON, YAML, or any format that captures the same information losslessly.

[METHODOLOGY.md](https://github.com/smithyai/aasdd/blob/main/METHODOLOGY.md#structured-representations) defines the abstract concept. This page shows concrete examples using the [link-checker](https://github.com/smithyai/aasdd/tree/main/examples/link-checker) example spec.

## Requirements

A structured representation is valid if:

- The conversion between structured and markdown is **lossless** — no spec construct is dropped, renamed, or reordered.
- **Round-tripping** produces an identical result: structured → markdown → structured yields the same structured output.
- The structured form captures every construct the markdown form does: spec metadata, abilities (including nesting), concepts (including domains and enums), decisions, scenarios, state machines, invariants, failure modes, idempotency, and visualizations.

AASDD does not prescribe a schema. The JSON below is produced by [aasdd-cli](https://github.com/smithyai/aasdd-cli) — any schema that satisfies the requirements above is equally valid. Tooling that operates on the structured form must be able to round-trip: structured → markdown → structured must produce an identical result.

## Why markdown is canonical

Agents consume specs in their markdown form directly. A well-structured markdown document — headings, prose, tables — is not a limitation compared to JSON; it is an advantage. Agents parse and reason over natural language far more reliably than they navigate deeply nested objects with opaque keys. A spec written in prose with clear section structure gives an agent the same information as a JSON schema, plus the semantic context that makes it unambiguous. The formatting conventions in [CONVENTIONS.md](https://github.com/smithyai/aasdd/blob/main/CONVENTIONS.md) exist precisely to make specs both human-readable and agent-consumable without sacrificing either.

## JSON

The link-checker spec exported by `aasdd export`:

```json
{
  "heading": "Link Checker",
  "aasdd": "v1",
  "version": "1.0.0",
  "status": "",
  "summary": "Accepts a document and returns a report indicating which of its links are alive, dead, or unreachable.",
  "invariants": [
    "Every link extracted from the document appears in the report exactly once.",
    "The report's total count equals the number of unique links in the document."
  ],
  "abilities": [
    {
      "path": "abilities/check-document/ability.md",
      "heading": "CheckDocument",
      "purpose": "Extracts all links from a document and verifies each one, returning a full report.",
      "inputs": {
        "headers": [
          "Name",
          "Type",
          "Description"
        ],
        "rows": [
          {
            "Description": "The document to check.",
            "Name": "`document`",
            "Type": "[Document](../../concepts/document/concept.md#document)"
          }
        ]
      },
      "outputs": {
        "headers": [
          "Name",
          "Type",
          "Description"
        ],
        "rows": [
          {
            "Description": "The verification results for all links in the document.",
            "Name": "`report`",
            "Type": "[DocumentReport](../../concepts/results/concept.md#documentreport)"
          }
        ]
      },
      "invariants": [
        "Every link in `document` appears in `report` exactly once.",
        "`report.total` equals the number of unique links in `document`."
      ],
      "failure_modes": {
        "headers": [
          "Failure",
          "Condition",
          "Effect"
        ],
        "rows": [
          {
            "Condition": "The document content cannot be parsed to extract links.",
            "Effect": "Error propagated to caller.",
            "Failure": "`UnparsableDocument`"
          }
        ]
      },
      "visualization": "graph TD\n    D[\"Document\"] --> EL[\"ExtractLinks\"]\n    EL -->|\"list of Link\"| VL[\"VerifyLink\"]\n    VL -->|\"list of LinkResult\"| R[\"DocumentReport\"]\n    click EL \"extract-links/\"\n    click VL \"verify-link/\"",
      "sub_abilities": [
        {
          "path": "abilities/check-document/extract-links/ability.md",
          "heading": "ExtractLinks",
          "purpose": "Parses a document and returns all unique links found within it.",
          "inputs": {
            "headers": [
              "Name",
              "Type",
              "Description"
            ],
            "rows": [
              {
                "Description": "The document to parse.",
                "Name": "`document`",
                "Type": "[Document](../../../concepts/document/concept.md#document)"
              }
            ]
          },
          "outputs": {
            "headers": [
              "Name",
              "Type",
              "Description"
            ],
            "rows": [
              {
                "Description": "All unique links found in the document.",
                "Name": "`links`",
                "Type": "list of [Link](../../../concepts/document/concept.md#link)"
              }
            ]
          },
          "invariants": [
            "`links` contains no duplicates.",
            "If the document contains no links, `links` is empty."
          ],
          "failure_modes": {
            "headers": [
              "Failure",
              "Condition",
              "Effect"
            ],
            "rows": [
              {
                "Condition": "The document content cannot be parsed.",
                "Effect": "Error propagated to caller.",
                "Failure": "`UnparsableDocument`"
              }
            ]
          }
        },
        {
          "path": "abilities/check-document/verify-link/ability.md",
          "heading": "VerifyLink",
          "purpose": "Checks whether a single link is reachable and returns its status.",
          "inputs": {
            "headers": [
              "Name",
              "Type",
              "Description"
            ],
            "rows": [
              {
                "Description": "The link to verify.",
                "Name": "`link`",
                "Type": "[Link](../../../concepts/document/concept.md#link)"
              }
            ]
          },
          "outputs": {
            "headers": [
              "Name",
              "Type",
              "Description"
            ],
            "rows": [
              {
                "Description": "The verification outcome for the link.",
                "Name": "`result`",
                "Type": "[LinkResult](../../../concepts/results/concept.md#linkresult)"
              }
            ]
          },
          "invariants": [
            "`result.link` equals the input `link`."
          ],
          "failure_modes": {
            "headers": [
              "Failure",
              "Condition",
              "Effect"
            ],
            "rows": [
              {
                "Condition": "The host cannot be contacted.",
                "Effect": "Returns a result with status `Unreachable`.",
                "Failure": "`UnreachableHost`"
              }
            ]
          }
        }
      ]
    }
  ],
  "concepts": [
    {
      "path": "concepts/document/concept.md",
      "heading": "Document domain",
      "intro": "Types representing the input document and the links it contains.",
      "types": [
        {
          "name": "Document",
          "description": "A piece of content that may contain links.",
          "properties_heading": true,
          "properties": {
            "headers": [
              "Name",
              "Type",
              "Description"
            ],
            "rows": [
              {
                "Description": "The raw document content.",
                "Name": "`content`",
                "Type": "text"
              }
            ]
          }
        },
        {
          "name": "Link",
          "description": "A URL found within a document.",
          "properties_heading": true,
          "properties": {
            "headers": [
              "Name",
              "Type",
              "Description"
            ],
            "rows": [
              {
                "Description": "The URL string.",
                "Name": "`url`",
                "Type": "text"
              }
            ]
          }
        }
      ]
    },
    {
      "path": "concepts/results/concept.md",
      "heading": "Results domain",
      "intro": "Types representing the outcome of link verification.",
      "types": [
        {
          "name": "LinkStatus",
          "description": "The outcome of verifying a single link.",
          "properties": {
            "headers": [
              "Value",
              "Meaning"
            ],
            "rows": [
              {
                "Meaning": "The link responded successfully.",
                "Value": "`Alive`"
              },
              {
                "Meaning": "The link returned an error response.",
                "Value": "`Dead`"
              },
              {
                "Meaning": "The host could not be contacted.",
                "Value": "`Unreachable`"
              }
            ]
          }
        },
        {
          "name": "LinkResult",
          "description": "The verification result for a single link.",
          "properties_heading": true,
          "properties": {
            "headers": [
              "Name",
              "Type",
              "Description"
            ],
            "rows": [
              {
                "Description": "The link that was verified.",
                "Name": "`link`",
                "Type": "[Link](../document/concept.md#link)"
              },
              {
                "Description": "The outcome of verifying the link.",
                "Name": "`status`",
                "Type": "[LinkStatus](#linkstatus)"
              }
            ]
          }
        },
        {
          "name": "DocumentReport",
          "description": "A summary of all link verification results for a document.",
          "properties_heading": true,
          "properties": {
            "headers": [
              "Name",
              "Type",
              "Description"
            ],
            "rows": [
              {
                "Description": "The individual result for each link.",
                "Name": "`results`",
                "Type": "list of [LinkResult](#linkresult)"
              },
              {
                "Description": "Total number of links checked.",
                "Name": "`total`",
                "Type": "number"
              },
              {
                "Description": "Number of links with status `Alive`.",
                "Name": "`alive`",
                "Type": "number"
              },
              {
                "Description": "Number of links with status `Dead`.",
                "Name": "`dead`",
                "Type": "number"
              },
              {
                "Description": "Number of links with status `Unreachable`.",
                "Name": "`unreachable`",
                "Type": "number"
              }
            ]
          }
        }
      ]
    }
  ],
  "decisions": [
    {
      "path": "decisions/document-transport/decision.md",
      "heading": "DocumentTransport",
      "context": "`CheckDocument` accepts a `Document` as its root-level input. That document must arrive from outside the system, which requires choosing a transport mechanism.",
      "requirement": "The implementation must provide a way for a caller to submit a `Document` and receive back a `DocumentReport`.",
      "decision": "HTTP \u2014 the caller submits the document as the request body and receives the report in the response."
    }
  ]
}
```

## YAML

The same spec in YAML:

```yaml
aasdd: v1
version: 1.0.0
heading: Link Checker
status: ""
summary: >-
  Accepts a document and returns a report indicating which of its links
  are alive, dead, or unreachable.

invariants:
  - Every link extracted from the document appears in the report exactly once.
  - The report's total count equals the number of unique links in the document.

abilities:
  - path: abilities/check-document/ability.md
    heading: CheckDocument
    purpose: >-
      Extracts all links from a document and verifies each one,
      returning a full report.
    inputs:
      headers: [Name, Type, Description]
      rows:
        - Name: "`document`"
          Type: "[Document](../../concepts/document/concept.md#document)"
          Description: The document to check.
    outputs:
      headers: [Name, Type, Description]
      rows:
        - Name: "`report`"
          Type: "[DocumentReport](../../concepts/results/concept.md#documentreport)"
          Description: The verification results for all links in the document.
    invariants:
      - "Every link in `document` appears in `report` exactly once."
      - "`report.total` equals the number of unique links in `document`."
    failure_modes:
      headers: [Failure, Condition, Effect]
      rows:
        - Failure: "`UnparsableDocument`"
          Condition: The document content cannot be parsed to extract links.
          Effect: Error propagated to caller.
    visualization: >-
      graph TD
          D["Document"] --> EL["ExtractLinks"]
          EL -->|"list of Link"| VL["VerifyLink"]
          VL -->|"list of LinkResult"| R["DocumentReport"]
          click EL "extract-links/"
          click VL "verify-link/"
    sub_abilities:
      - path: abilities/check-document/extract-links/ability.md
        heading: ExtractLinks
        purpose: Parses a document and returns all unique links found within it.
        inputs:
          headers: [Name, Type, Description]
          rows:
            - Name: "`document`"
              Type: "[Document](../../../concepts/document/concept.md#document)"
              Description: The document to parse.
        outputs:
          headers: [Name, Type, Description]
          rows:
            - Name: "`links`"
              Type: "list of [Link](../../../concepts/document/concept.md#link)"
              Description: All unique links found in the document.
        invariants:
          - "`links` contains no duplicates."
          - "If the document contains no links, `links` is empty."
        failure_modes:
          headers: [Failure, Condition, Effect]
          rows:
            - Failure: "`UnparsableDocument`"
              Condition: The document content cannot be parsed.
              Effect: Error propagated to caller.
      - path: abilities/check-document/verify-link/ability.md
        heading: VerifyLink
        purpose: Checks whether a single link is reachable and returns its status.
        inputs:
          headers: [Name, Type, Description]
          rows:
            - Name: "`link`"
              Type: "[Link](../../../concepts/document/concept.md#link)"
              Description: The link to verify.
        outputs:
          headers: [Name, Type, Description]
          rows:
            - Name: "`result`"
              Type: "[LinkResult](../../../concepts/results/concept.md#linkresult)"
              Description: The verification outcome for the link.
        invariants:
          - "`result.link` equals the input `link`."
        failure_modes:
          headers: [Failure, Condition, Effect]
          rows:
            - Failure: "`UnreachableHost`"
              Condition: The host cannot be contacted.
              Effect: "Returns a result with status `Unreachable`."

concepts:
  - path: concepts/document/concept.md
    heading: Document domain
    intro: Types representing the input document and the links it contains.
    types:
      - name: Document
        description: A piece of content that may contain links.
        properties_heading: true
        properties:
          headers: [Name, Type, Description]
          rows:
            - Name: "`content`"
              Type: text
              Description: The raw document content.
      - name: Link
        description: A URL found within a document.
        properties_heading: true
        properties:
          headers: [Name, Type, Description]
          rows:
            - Name: "`url`"
              Type: text
              Description: The URL string.

  - path: concepts/results/concept.md
    heading: Results domain
    intro: Types representing the outcome of link verification.
    types:
      - name: LinkStatus
        description: The outcome of verifying a single link.
        properties:
          headers: [Value, Meaning]
          rows:
            - Value: "`Alive`"
              Meaning: The link responded successfully.
            - Value: "`Dead`"
              Meaning: The link returned an error response.
            - Value: "`Unreachable`"
              Meaning: The host could not be contacted.
      - name: LinkResult
        description: The verification result for a single link.
        properties_heading: true
        properties:
          headers: [Name, Type, Description]
          rows:
            - Name: "`link`"
              Type: "[Link](../document/concept.md#link)"
              Description: The link that was verified.
            - Name: "`status`"
              Type: "[LinkStatus](#linkstatus)"
              Description: The outcome of verifying the link.
      - name: DocumentReport
        description: A summary of all link verification results for a document.
        properties_heading: true
        properties:
          headers: [Name, Type, Description]
          rows:
            - Name: "`results`"
              Type: "list of [LinkResult](#linkresult)"
              Description: The individual result for each link.
            - Name: "`total`"
              Type: number
              Description: Total number of links checked.
            - Name: "`alive`"
              Type: number
              Description: "Number of links with status `Alive`."
            - Name: "`dead`"
              Type: number
              Description: "Number of links with status `Dead`."
            - Name: "`unreachable`"
              Type: number
              Description: "Number of links with status `Unreachable`."

decisions:
  - path: decisions/document-transport/decision.md
    heading: DocumentTransport
    context: >-
      `CheckDocument` accepts a `Document` as its root-level input.
      That document must arrive from outside the system, which requires
      choosing a transport mechanism.
    requirement: >-
      The implementation must provide a way for a caller to submit a
      `Document` and receive back a `DocumentReport`.
    decision: >-
      HTTP — the caller submits the document as the request body
      and receives the report in the response.
```

## Notes

- This JSON was generated by [aasdd-cli](https://github.com/smithyai/aasdd-cli) (`aasdd export`) and is a lossless representation of the [link-checker](https://github.com/smithyai/aasdd/tree/main/examples/link-checker) example spec. The YAML is a hand-translated equivalent of the same output.
- **Tables preserve their markdown structure** — `headers` and `rows` arrays mirror the original table columns, including backtick-wrapped identifiers and relative-path type links.
- **Sub-abilities nest** under `sub_abilities`, mirroring the directory hierarchy.
- **Enum types** use a Value/Meaning table instead of a Name/Type/Description properties table — the same distinction the markdown templates make.
- **Visualizations** are stored as raw Mermaid strings.
- **Scenarios and state machines** would appear as additional top-level arrays when present. The link-checker spec has neither. See the [content-moderation](https://github.com/smithyai/aasdd/tree/main/examples/content-moderation) example for a spec with both.
