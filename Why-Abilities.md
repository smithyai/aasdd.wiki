# Why "Abilities"

Traditional decomposition terms carry implementation baggage:

- **Component** implies a UI or plugin architecture
- **Service** implies a network boundary
- **Module** implies a language-level packaging unit

**Ability** is intentionally neutral. It describes a capability the system has — something it can *do* — without implying anything about runtime topology, deployment shape, or language. An ability might map to a function, a class, a microservice, or an entire subsystem. The spec doesn't care.

This neutrality is what makes the term useful across contexts. The same methodology applies whether you're specifying a CLI tool, a distributed system, or an AI agent pipeline — because the unit of decomposition never assumes a shape.
