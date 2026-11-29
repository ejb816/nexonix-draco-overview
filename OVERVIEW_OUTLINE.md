# DRACO Overview — Working Outline

This outline is the structural map for `DRACO_OVERVIEW.md`. Every bold subsection heading below is reproduced verbatim as a subsection heading in the overview and has its own narrative. The descriptive notes define the intended scope of that narrative; they are not extra headings or unfinished work items.

1. **The Purpose of DRACO**
   - **Problem: semantic drift across connected system parts** — Explain why separately maintained types, rules, services, and transformations can lose alignment.
   - **DRACO’s model: definitions, validation, and projection** — Explain the framework’s basic response in newcomer-friendly terms.
   - **Who DRACO serves and where it applies** — State intended users and the system-building problems it addresses, with bounded scope.
   - **Meaning preservation across domains** — Use the World transformation as a concrete example of the design goal.

2. **Design conception: the pluripotent software cell**
   - **What the cell denotes** — DRACO as a whole framework in its executing operational state.
   - **Endogenous reproduction and specialization** — Explain the intended capacity to use DRACO’s own mechanisms to reproduce and specialize software structures.
   - **Ontological enhancement through environmental interaction** — Explain the designer’s intended relationship between environment interaction and growth of the ontology.
   - **Existing mechanisms and the limits of the analogy** — Relate the conception to self-description, self-validation, DomainOntology, definition-backed generation, and mods, without overstating completion.

3. **Core concepts and principles**
   - **Self-describing types and aspects** — Explain TypeDefinition, its role, and aspect blocks.
   - **Domains and domain ontology** — Explain domain membership, relationships, and composition.
   - **Rules, actors, and assemblies** — Explain how behavior is organized and connected.
   - **Transformations and preservation of meaning** — Explain type/domain transforms and the semantic criterion.
   - **DRAKE, JSON, and target projection** — Explain Source, normative runtime form, target, and neutral vocabulary.
   - **Verification beyond round-tripping** — Explain why reversibility alone cannot prove the model is sound.

4. **Architecture and execution**
   - **Loading and resolving definitions** — Explain TypeLoader, names, definition paths, and resolution at a high level.
   - **Composing and validating the domain ontology** — Explain validation and self-validation.
   - **Projecting definitions through generators** — Explain Source, Target, emissions, GenDrake, and GenScala boundaries.
   - **Executing rules and actors** — Explain runtime behavior and host-system seams.
   - **Core and mods source tiers** — Explain the role of `src/main` and `src/mods`.

5. **Working with DRACO**
   - **Getting oriented** — Point newcomers to README and the canonical examples.
   - **Changing a definition trio** — Explain coordinated `.drake`, `.json`, and generated Scala artifacts.
   - **Checking a change** — Explain build, corpus, generation, and semantic verification evidence.
   - **Using the journal and handoffs** — Explain where to find rationale and session continuity, and how to treat historical proposals.
   - **Build and contribution workflow** — Provide a reliable high-level path while reserving exact commands for current README/DRACO.md.

6. **Development history and milestones**
   - **Foundations: definitions, generation, and self-description** — Cover the early architecture and unified TypeDefinition.
   - **The endogenous pivot and `src/mods`** — Explain the turn toward developing higher-level capability through DRACO.
   - **World domains and meaning-preserving transformation** — Cover the concrete example that made the semantic thesis testable.
   - **DRAKE and self-hosting** — Explain the language, corpus, parser/emitter, and verification evolution.
   - **Definition-backed generation and the current arc** — Explain the recent move to model renderer logic and refusals declaratively.

7. **Current implementation state**
   - **Snapshot and evidence boundary** — Date the code and test evidence used.
   - **Implemented capabilities** — Summarize current support evidenced in docs, code, and tests.
   - **Partial and handwritten areas** — Identify boundaries explicitly, including parser and Scala generator work.
   - **Directions not yet claimed as implemented** — Bound multiple targets, full pluripotency, Dreams, and Orion.

8. **Expected development direction**
   - **More generation described through DRACO** — Connect recent work to endogenous development.
   - **The current Scala-side proposal** — Describe the proposed legacy rewrite removal and test, clearly labeled as proposal.
   - **Dreams and Orion** — Explain their intended layers and current maturity distinctions.
   - **Primes/PON and suspended work** — State the exploration and its suspension accurately.
   - **How roadmap status is labeled** — Separate established direction, active work, proposals, suspended items, and longer-range ideas.

9. **Guidance for future developers and users**
   - **Navigating the project materials** — Explain the distinct roles of README, DRACO.md, journal, code, tests, and handoffs.
   - **Reasoning about a change** — Trace a change across definition, ontology, validation, generation, and runtime.
   - **Evaluating evidence** — Explain corpus gates, metrics, semantic checks, and source-of-truth rules.
   - **Explaining DRACO to newcomers** — Recommend a plain-language path through examples before specialized vocabulary.

10. **Glossary and references**
    - **Core vocabulary** — Give plain-language definitions for the key terms.
    - **Source references** — Identify the authoritative files and their roles.

## Editorial rules

- Write for readers who have not worked with DRACO.
- Explain terms before relying on them; prefer a concrete example to a list of specialized terms.
- Attribute the pluripotent-cell conception to the designer and distinguish it from implemented mechanisms.
- Date implementation claims and cite their evidence source.
- Treat the journal as a historical record, not automatically as current status or authorization.
- Keep detailed session handoffs in Claude Code; summarize only what overview readers need.
- Use current code and tests when resolving conflicts between documentation and implementation.
- Keep `DRACO_OVERVIEW.md` as the primary narrative; use this outline to guide its structure and coverage.
