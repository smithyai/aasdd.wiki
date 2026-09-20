**Not a runtime architecture.** The spec says nothing about processes, threads, containers, or deployment topology. An ability might map to a function or a microservice — the spec doesn't prescribe either. Runtime shape is an implementation decision.

**Not an external API specification.** Abilities are internal decomposition units, not HTTP endpoints or wire protocols. External API specs (OpenAPI, GraphQL schemas, etc.) are separate artifacts that may be informed by the spec but are not part of it. A transport decision records *that* an input arrives over HTTP; the wire format is still designed elsewhere.

**Not a project management framework.** There are no sprints, stories, or backlogs here. AASDD defines the lifecycle of a spec — authoring one level at a time, the readiness gate, the implementation run, closing — in [PROCESS.md](https://github.com/smithyai/aasdd/blob/main/PROCESS.md). It does not define who does the work, when, or how it is tracked.

**Not a testing framework.** AASDD defines what tests must cover — every invariant, every failure mode, every scenario, every idempotency guarantee — but says nothing about which testing library, runner, or assertion style to use.

**Not a code generation tool.** The spec is a document, not a schema that produces code. An implementation run is an agent deriving tests and code from the spec, and it is a process the human supervises through the run report, not a generator. Any mechanical code generation is an implementation choice, not part of the methodology.

**Not a design tool for appearance.** AASDD pins behavior: what a screen shows, in what order, and when it shows nothing are invariants. Layout, color, and type are not spec constructs. They are bound by a decision that points at the design artifacts the implementation must follow.

**Not a substitute for discovery.** A spec cannot tell you what you want. Scenarios and their Examples are where an author reacts to a product before it exists, and an open decision is how a question the spec cannot settle is kept visible until someone settles it. Where a question genuinely cannot be answered on paper, a throwaway prototype built to answer it is the right tool — and it is thrown away, not reviewed as the product.
