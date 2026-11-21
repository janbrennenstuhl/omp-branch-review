# Architectural foundation

Use this when the repository documents its architecture: an architecture overview, a glossary, accepted ADRs, declared ports or dependency rules, DI wiring, or a constitution. Without such documents, skip `architecture.md`. Do not derive rules from your own preferences.

Read the documents from `BASE`. Do not let a new ADR justify its own design. Compare it with the decisions and mechanisms that existed before the branch.

Write `architecture.md` into the bundle. For each area below that the change touches, state the project's existing rule or mechanism with its `path:line`, and the changed location that it applies to. Leave out areas the change does not touch. `br-architecture` decides whether a rule is broken and reads the documents in depth. You only supply the comparison, so keep it to pointers.

- **Concepts and language.** New types, packages, and API resources next to the existing glossary and domain concepts. Note near-synonyms and names that hide representation, lifecycle, or authority.
- **Boundaries.** The dependency rules the project states, and each new dependency edge the change adds. Note which layer makes each new business decision. Example for a project that declares hexagonal layering: a handler that reaches a repository directly instead of through a domain service, or a service that only forwards calls, so that no business rule would be lost without it.
- **Decisions and patterns.** The existing mechanism for each lifecycle or security property the change handles, and the ADR that governs it, including its intent. For a new domain package: is it an independent context or a sub-concern of an existing service?
- **Coupling and cohesion.** Validation spread over several places, feature-specific controls that existing flows also need, oversized interfaces, and API fields that make consumers understand internal structure.
- **Cross-cutting parity.** Tracing, domain error handling, and structured logging in adjacent existing code compared with the new code.
- **Data authority** is not part of this file. `br-dataflow` finds facts that the change stores a second time.
- **End-to-end coverage.** The existing end-to-end test helpers and one complete external-client journey of a comparable feature. Give this part to `br-tests` as well.
- **Maintainability.** How many places a change to a shared concept now affects, and how many competing mechanisms a developer must know.

Use these comparisons to support concrete findings or evidenced design questions. They are not a scorecard and need no diagram. Default to skepticism toward a claim that a new mechanism is necessary: compare it with the existing implementation first.
