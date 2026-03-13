# What AASDD Is Not

**Not a runtime architecture.** The spec says nothing about processes, threads, containers, or deployment topology. An ability might map to a function or a microservice — the spec doesn't prescribe either. Runtime shape is an implementation decision.

**Not an external API specification.** Abilities are internal decomposition units, not HTTP endpoints or wire protocols. External API specs (OpenAPI, GraphQL schemas, etc.) are separate artifacts that may be informed by the spec but are not part of it.

**Not a project management framework.** There are no sprints, stories, or backlogs here. AASDD structures *what* gets built, not *when* or *how it's planned*.

**Not a testing framework.** AASDD defines what tests must cover — every invariant, every failure mode, every scenario — but says nothing about which testing library, runner, or assertion style to use.

**Not a code generation tool.** The spec is a document, not a schema that produces code. Implementers translate spec constructs into code manually (or with agent assistance). Any code generation is an implementation choice, not part of the methodology.
