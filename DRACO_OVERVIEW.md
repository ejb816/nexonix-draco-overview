# DRACO: Overview and Purpose

*An introduction for developers and users who are new to DRACO. This overview combines the project’s technical documentation and source with the designer’s account of the framework’s purpose. Implementation status is dated because the framework is actively changing.*

## 1. The Purpose of DRACO

### Problem: semantic drift across connected system parts

A software system contains concepts that must remain related as the system changes: the types of information it handles, the rules applied to that information, the services that act on it, and the transformations that carry it between contexts. When these parts are described and implemented separately, their assumptions can drift. A program can still compile even when one component no longer represents the concept another component expects.

### DRACO’s model: definitions, validation, and projection

DRACO makes software concepts and their relationships explicit in definitions that the framework can inspect, validate, and project into executable forms. It describes itself as a self-describing, domain-driven framework for building data-transformation services that preserve semantic meaning within and across domains. Its model is intended to include more than record shapes: types, domains, rules, actors, factories, codecs, and transformations form parts of one connected system.

A developer describes a system through domains and type definitions. DRACO loads those definitions, resolves their relationships, checks structural and domain-level constraints, and projects definitions into a target such as Scala. The intended benefit is coherence: related parts can be understood and evolved from shared definitions rather than maintained as disconnected declarations.

### Who DRACO serves and where it applies

DRACO is for developers building systems whose concepts, rules, and transformations span connected domains, particularly where generated code and runtime behavior should follow from an explicit model. It is also for developers extending DRACO itself: its definition language, loaders, validation rules, generators, targets, runtime, and development tools.

Its useful scope is bounded by the concepts represented in the model and the source, target, runtime, and validation mechanisms implemented for them. DRACO is not described by its sources as a general-purpose visual modeling tool or as a system that automatically creates arbitrary applications.

### Meaning preservation across domains

DRACO’s central transformation concern is whether meaning survives when information moves between domains or representations. Producing syntactically valid output is not sufficient evidence: a target can compile while expressing a different concept from the source definition.

The README’s World example makes the principle concrete. It models Aerial, Terrestrial, Marine, and Ethereal domains, with transformations between their representations. A geographic conversion is evaluated by whether meaning survives the change: latitude and longitude can be recovered after an Aerial `Position` is transformed to a Terrestrial `Location`. This example makes semantic preservation a checkable design criterion rather than an aspiration alone.

## 2. Design conception: the pluripotent software cell

### What the cell denotes

The designer’s “pluripotent software cell” is an analogy for DRACO as a whole framework in its executing operational state. The cell is not an individual type definition or a generated class. The conception is that the operating framework can act from knowledge of its own structure and use endogenous mechanisms to reproduce and specialize software structures.

### Endogenous reproduction and specialization

In biological terms, pluripotency describes potential to specialize into different roles. Applied to DRACO, the analogy expresses the intended capacity of the framework to use its own mechanisms and structural knowledge to reproduce software organization and specialize it for particular roles or contexts.

The repository contains foundations relevant to this idea: types carry definitions, the framework describes its own type system, and generators project definitions into target forms. Higher-level development under `src/mods` uses DRACO to build with DRACO. These mechanisms support the conception, but they do not establish that DRACO can currently reproduce or specialize arbitrary software systems.

### Ontological enhancement through environmental interaction

The designer’s conception also gives the environment a role: interaction with it can enhance DRACO’s ontology, meaning the concepts and relationships through which the framework can describe and work with software. The intended process is not only to generate from a fixed model, but to let environmental encounters contribute to the model the framework can use.

The repository uses “ontology” in a more specific technical sense as well. `DomainOntology` composes domains, tracks membership and derivation relationships, and supports including or excluding domains. The Dreams Editor work uses an ontology of accepted domains to judge proposed definitions against the whole ontology that would result. These are concrete mechanisms relevant to the designer’s conception, while the full account of environmental ontological enhancement remains a broader design direction.

### Existing mechanisms and the limits of the analogy

DRACO already describes its own types, validates its own domain with its own rules, and generates source from definitions. The development history also records movement toward definition-backed generation and higher-level self-use. These capabilities give the analogy technical anchors.

The analogy is not a claim that every envisioned capacity is complete. Some generation remains handwritten; the framework has one implemented target in Scala, while Haskell and Lean are intended directions; and the maturity of Dreams and Orion varies by component. Later sections distinguish present mechanisms from the larger conception.

## 3. Core concepts and principles

### Self-describing types and aspects

DRACO’s central unit is a type that carries a `TypeDefinition` describing itself. The definition of `TypeDefinition` is itself expressed in the same type system, which makes self-description a structural property of the framework.

A type definition includes a name and aspect blocks. The shared Draco aspect describes structure such as derivation, elements, factories, modules, and globals. The domain aspect records domain membership. Rule and actor aspects describe behavior when present, and the codec aspect carries serialization-related information. A type’s role comes from the presence of its corresponding aspect, not from a filename suffix or naming convention. This lets multiple concerns be represented on one type.

### Domains and domain ontology

A domain is a named vocabulary of types. Its type dictionary maps member names to definitions. `DomainOntology` composes domains and records relationships such as derivation; the current model treats domains as peers in the ontology rather than assuming they form one simple inheritance tree. Membership and derivation make it possible to ask which concepts belong to a context and how contexts depend on one another.

A domain can also be a transform domain: a domain whose types describe transformations between source and target domains. The `draco` package itself is a meta-domain whose members include the types and mechanisms that make up DRACO.

### Rules, actors, and assemblies

A rule definition carries a pattern and an action. The pattern identifies variables and conditions; the action describes what happens when the rule fires. An actor definition carries a message type and lifecycle actions for startup, message receipt, and signals. These roles are aspects of a type, so their definitions travel with the type model.

Rules and actors have different jobs. Rules handle behavior within a domain. Actors provide message-oriented boundaries through which behavior can cross between domains. An `Assembly` represents actor topology as data—including members, bindings, and an entry point—so the topology can be validated and spawned generically rather than wired only by hand.

### Transformations and preservation of meaning

`TypeTransform(S,T)` relates types; `DomainTransform(S,T)` relates domains. Both are first-class modeled structures. A domain transform is itself a domain, so transformations can be composed and checked using the same type system as the information they transform.

The design criterion is semantic: a transformation should preserve meaning across the change of representation. Types and domain vocabularies make semantic relationships explicit; rules can enforce constraints on values that types alone cannot express. The World example demonstrates this principle in practice, while the broader model aims to make such transformations inspectable and testable.

### DRAKE, JSON, and target projection

The repository distinguishes three related representations. **DRAKE** (`.drake`) is the human-authored definition language and designated Source. **JSON** (`.json`) is the normative parsed form and the form loaded at runtime. **Target source**, currently Scala, is a projection of definitions into a programming language. The project’s development rules require a type’s DRAKE, JSON, and generated Scala artifacts to agree.

The model aims to use vocabulary that does not merely borrow the current host language. For example, collection and function forms use DRACO’s type-form notation; the Scala target supplies spellings such as `Map[K, V]`. This separation matters to the longer-term intention to support additional targets. Haskell and Lean are named as intended directions, not completed targets.

### Verification beyond round-tripping

A parser and emitter that reverse one another can still preserve a mistake shared by both. The journal records this as a methodological lesson: round-trip tests establish an important consistency property, but do not prove that a model contains all required information or classifies it correctly.

DRACO therefore uses additional corpus-wide projections and recognizers to test properties such as surface losses, parse coverage, and generated output differences. The purpose is to test the model from another direction—one that can reject omissions a permissive round-trip would reproduce unchanged.

## 4. Architecture and execution

### Loading and resolving definitions

Definitions are loaded through `TypeLoader`, which resolves a `TypeName` through a `DefinitionPath`. The current architecture makes search roots explicit and treats a name found at more than one root as an ambiguity to report, rather than silently choosing by search order. References between definitions are resolved as the framework composes a usable model.

For higher-level domain loading, the journal describes a two-stage approach: first compose an identity-level ontology from declared domains, then resolve and load their bodies within that ontology and an explicit binding vocabulary. This makes the set of domains being loaded a declared input rather than an accidental result of filesystem discovery.

### Composing and validating the domain ontology

Composition builds an operational ontology from domains and their definitions. The ontology records membership and derivation relationships, supports replacement or exclusion of domains, and provides the context for validating a proposed change. Rules check properties such as completeness, uniqueness, self-declaration, and whether derivation references can be resolved.

DRACO also applies these mechanisms to itself. The `Draco` domain contains the framework’s own types; its actor fires rules over its own members and collects problems. In the Dreams Editor work, a proposed domain is judged against the ontology that would result from accepting it, and state changes only when the validation rules permit it. Self-validation is therefore both part of the architecture and an example of DRACO using its own mechanisms.

### Projecting definitions through generators

A target turns definitions into source. The architecture separates the Source, where definitions originate, from the Target, into which they are projected. A shared generator domain models the common transform concepts; target-specific generator domains provide the transformation types for their respective targets.

`GenDrake` projects DRACO definitions back into the DRAKE surface. It is increasingly definition-backed: recent work moved complete domain and fundamental Draco-aspect sections, along with renderer refusal logic, into definitions. Some element rendering and rule and actor sections remain hand-written. `GenScala` exists as a domain, but has no transform members in the inspected snapshot; Scala generation remains largely in the hand-written `DracoGenerator` engine.

### Executing rules and actors

At runtime, rules operate over facts through the rule engine, and actors handle messages and lifecycle events through the actor system. The architecture aims to keep rule definitions independent of Pekko-specific actor references: an environment seam supplies the actor references required at the host boundary. Actors act as membranes between domains while rules carry domain behavior.

DRACO’s own runtime also defines `Presence(T)` with `Present` and `Absent`, plus operations such as `fold` and `ifThenElse`. Evaluation is lazy by default in the modeled language; `now` marks strict evaluation when required by a target signature. Scala realizes these neutral forms at its boundary.

### Core and mods source tiers

`src/main` contains the core framework, its definitions, and its Scala projection. `src/mods` holds higher-level or early-access development built using DRACO’s own concepts. The journal describes it as a place for “DRACO on DRACO” development, including early Dreams-related capabilities.

The mods tier is not a second canonical copy of the core. It is a distinct development surface for extensions and examples that exercise the framework and may inform future endogenous capabilities.

## 5. Working with DRACO

### Getting oriented

The README is the practical starting point for repository orientation, setup, architecture, and examples. New users should begin there and follow one example through its definition and generated forms. The project’s own domains are useful reference material: `draco` demonstrates self-description, `draco.base` demonstrates value and measurement types, `draco.primes` demonstrates rule evaluation and working memory, and format domains demonstrate structured values.

The World example is the clearest starting point for cross-domain meaning. Its Aerial, Terrestrial, Marine, and Ethereal domains show types, messages, actors, and transformations participating in one scenario. It connects the abstract model to a concrete question: does the transformed result still mean what the original did?

### Changing a definition trio

A type is maintained through three corresponding artifacts: a DRAKE source file (`.drake`), its normative JSON form (`.json`), and generated Scala source (`.scala`). The development instructions require these to agree. DRAKE is the authoring surface; JSON is what the parser produces and the runtime loads; Scala is the current target projection.

A contributor should identify which artifact is authoritative for the intended change, then update or regenerate the other members of the trio through the project workflow. Treating generated Scala as an independent model risks creating a second source of truth that no longer follows from the definition.

### Checking a change

The project has gates for generated Scala matching definitions, emitted DRAKE matching its authored surface, and parsing/emitting the DRAKE and JSON representations. It also measures corpus-wide properties, including parse scope, surface losses, generated aspect coverage, and target differences. These reports matter because report-only measurements can move even when the test process exits successfully.

Compilation and round-trip checks are useful but not sufficient on their own. A sound change should also preserve the intended model and runtime behavior. Use the checks relevant to the changed layer, inspect their reported measurements, and compare the results with the recorded baseline.

### Using the journal and handoffs

The development journal explains how the design reached its current shape. It records decisions, experiments, corrections, and verification at specific checkpoints, and its introduction explains conventions and provenance. Read a chapter as historical evidence, then check current code and documentation before treating a status statement as current.

Claude Code handoffs preserve task-level continuity between development sessions. A handoff is not the overview and does not replace a design rationale. A historical recommendation in a handoff is not by itself authorization to implement it now.

### Build and contribution workflow

Use the current README and DRACO.md for exact setup and commands. DRACO.md contains operating rules, verification gates, known gotchas, and the handoff protocol. Contributors should keep changes bounded, trace effects through definitions and consumers, inspect both pass/fail totals and report metrics, and update project records at the appropriate checkpoint.

## 6. Development history and milestones

### Foundations: definitions, generation, and self-description

The journal begins in March 2026 with an existing type hierarchy, RETE-based rule engine, Pekko actors, Circe serialization, and an early Scala generator. Initial work addressed fragile initialization and unverified generation. Three separate definition types for domains, rules, and actors were unified into `TypeDefinition`, and JSON became the canonical definition surface from which generated Scala could be reproduced.

Subsequent consolidation replaced filename-suffix roles with aspect blocks and made `DracoType` the common root: each instance carries its own definition. Canonicalization and generated-source checks reduced hand-customized declarations, giving the framework a stronger basis for describing itself consistently.

### The endogenous pivot and `src/mods`

The development direction shifted toward endogenous usability: rather than prioritizing abstract reference-frame examples, the project began building capabilities “on top of DRACO” using DRACO itself. The `src/mods` tier became the home for higher-level development and early stand-ins for future layers such as Dreams and Orion.

This pivot connects the technical architecture to the pluripotent-cell conception. It creates a place where the framework can be used to describe and build capabilities beyond its core, while making clear that higher-level self-use is an incremental development program.

### World domains and meaning-preserving transformation

The World example grew from a missing transformation fixture into a set of message domains: Aerial, Terrestrial, Marine, and Ethereal. It helped clarify actor boundaries, rule behavior, and the distinction between domain-local meaning and the representation used to carry it.

The journal records a geographic transformation whose correctness was checked by recovering latitude and longitude after an Aerial `Position` became a Terrestrial `Location`. That work gave the design thesis—transformations should preserve meaning—a concrete test and helped shape the framework’s treatment of transform domains.

### DRAKE and self-hosting

DRAKE emerged as DRACO’s own definition language, with JSON as the normative form loaded at runtime. The metamodel was authored in DRAKE; the parser and emitter evolved alongside a growing corpus. Type and expression forms became increasingly structured, codecs were brought into the definition model, and YAML was retired.

The test strategy also matured. Corpus round-trips demonstrated consistency, but experience showed that they can preserve shared errors. Additional recognizers and projection checks were introduced to expose missing definitions and information loss. This approach is central to understanding why DRACO’s verification relies on multiple gates and measurements.

### Definition-backed generation and the current arc

The recent journal chapters follow work under GitHub issue #11 to move DRAKE rendering responsibilities out of hand-written Scala and into definitions. The sequence includes defining renderer tables and type/expression rendering, then moving refusal checks into definition-backed mechanisms. Each increment is gated against the existing corpus so rendered DRAKE stays byte-identical.

The latest repository snapshot examined here is commit `8d06c4e`. The current DRAKE renderer has substantial definition-backed support, while the parser and Scala generator remain more heavily hand-written. This is the current arc of the development history, not the end state of the framework.

## 7. Current implementation state

### Snapshot and evidence boundary

This overview’s repository inspection was made against Nexonix commit `8d06c4e` on `main`, matching `origin/main`, on November 17, 2026. DRACO.md records a full-suite verification of 1,317 tests / 95 suites on November 15, 2026. These are dated evidence points; later changes may supersede them.

### Implemented capabilities

The inspected documentation, source, and tests support the following current picture: DRACO has a self-describing type model; a domain ontology that composes domains and derivation relationships; rule, actor, and assembly representations; DRAKE as a definition language; JSON as its normative runtime form; and Scala as a target projection.

The repository documents corpus-wide gates for generated Scala, emitted DRAKE, and parse/emit relationships. It also describes self-validation of the `Draco` domain, a World example of cross-domain message flow and transformation, and staged Dreams Editor and initialization capabilities under mods. These demonstrate substantial working mechanisms without implying that every aspiration in the design conception is complete.

### Partial and handwritten areas

The latest development update describes `Drake.emit` as using the first `Problem` raised by `RefusalOf` and making one call to `DefinitionOf`. Under issue #11, the drake parser and most of the Scala side remain hand-written. The Scala generator, `DracoGenerator`, is described as approximately 2,554 lines, while `draco.genscala` has no members yet.

This boundary is significant: definition-backed DRAKE emission is an active achievement, but it does not mean the full DRAKE authoring path or Scala generator is already expressed as definitions. The overview should keep such distinctions visible as the implementation evolves.

### Directions not yet claimed as implemented

Only Scala is the implemented target identified by the README; Haskell and Lean are intended directions. The “pluripotent software cell” is the designer’s framework-level conception, not evidence that DRACO can currently reproduce arbitrary systems. Dreams has early development foundations, and Orion is a broader system-of-systems direction; neither should be presented as a completed product based solely on roadmap descriptions.

## 8. Expected development direction

### More generation described through DRACO

A recurring direction is to move behavior now embedded in hand-written code into explicit definitions and transforms. This would let DRACO describe and validate more of the logic by which it projects definitions, strengthening the framework’s endogenous capacity. The #11 work on DRAKE rendering and refusals is a concrete example of that direction.

### The current Scala-side proposal

The latest Claude Code development response proposes the next Scala-side increment: remove the obsolete brace-string type rewrite from `DracoGenerator`, retain the live `draco.drake.Text` → `String` mapping, and add a test ensuring type leaves in test resources do not carry brace syntax. The proposal states that no definition, JSON, or generated Scala changes are expected.

This is a proposal, not a completed increment. It leaves `genscala.TypeFormOf` as a later design question, including what a Scala-side transform should derive when `draketarget.Surface` has no Scala-target counterpart. The handoff to the next Claude Code work-session remains the place for task-level continuation and approval.

### Dreams and Orion

The journal frames Dreams as the user-development layer above DRACO: tools and services for defining, editing, and working with domains. The Editor and initialization client in mods are early pieces of this direction. Orion is the wider system-of-systems layer associated with actor multiplicity, wiring automation, and runtime coordination.

These layers indicate intended architecture, but their maturity is uneven. The overview should describe the foundations present in the repository and distinguish them from a completed authoring environment or outer runtime.

### Primes/PON and suspended work

Primes and Prime Ordinal Notation appear in the journal as explorations of combinatorial induction and “DRACO in DRACO.” The current DRACO.md says PON development is suspended until the designer explicitly resumes it for integration into the native `draco.primes.Primes` domain. Its presence in the journal or repository must not be read as authorization to continue that work.

### How roadmap status is labeled

To keep expectations clear, future updates should distinguish established design direction, active work, a proposal under discussion, suspended work, and longer-range possibilities. Detailed next-session actions remain in Claude Code; this overview explains how those actions fit the larger purpose without replacing the handoff.

## 9. Guidance for future developers and users

### Navigating the project materials

Use the README to get oriented and follow setup, architecture, and examples. DRACO.md is the current operational reference for architecture, source-of-truth rules, verification gates, known gotchas, and handoffs. The development journal records the reasoning and chronology behind design changes. Source and tests establish current behavior when a historical statement or document appears inconsistent.

### Reasoning about a change

Trace a proposed change through its definition, domain relationships, validation, generated output, and runtime consumers. Identify the authoritative representation for the change, then update the other artifacts the project requires to remain aligned. In a self-describing framework, foundational changes can affect the mechanisms that load, validate, or generate the framework itself.

### Evaluating evidence

Read report-only measurements as well as pass/fail totals. Corpus size, surface loss, parse scope, generated section coverage, and other metrics can change without a test failing. A green test suite is evidence, but it does not necessarily show that nothing regressed or that a transformation preserved its intended semantics.

Use more than one kind of check where appropriate: parse and emit, compare generated output with checked-in source, run domain-level recognizers, and test behavior. The project’s experience shows that a round-trip can preserve a shared modeling error, so checks should challenge the model from another direction.

### Explaining DRACO to newcomers

Introduce the purpose before the specialized vocabulary. Start with a concrete example—a definition moving from DRAKE through JSON to Scala, or a fact transformed between World domains—then explain how types, domains, rules, actors, and generators support it. This gives readers a practical foothold before introducing ontology, aspects, inference, or endogenous generation.

## 10. Glossary and references

### Core vocabulary

- **Aspect:** a block of a type definition describing a concern such as shared structure, domain membership, rule behavior, actor behavior, or codec information.
- **Domain:** a named vocabulary of types and behavior.
- **Domain ontology:** an operational composition of domains and their relationships, including derivation.
- **DRAKE:** DRACO’s human-authored definition language and current Source.
- **JSON definition:** the normative parsed representation loaded at runtime.
- **Latent / actual:** the distinction between definition-level possibility and realized runtime behavior.
- **Projection / target:** the transformation of definitions into a programming language or other target form.
- **Pluripotent software cell:** the designer’s analogy for DRACO as an operating whole with endogenous capacity for reproduction and specialization, and potential ontological enhancement through environment interaction.
- **Presence:** DRACO’s representation of present and absent values, with operations used for dispatch.
- **Transformation:** an explicit relation between types or domains, designed to preserve meaning across representation changes.

### Source references

The primary references for this overview are the Nexonix `README.md`, `DRACO.md`, `draco-dev-journal/draco-dev-chapter-00-intro.md` and its indexed chapters, and the current `.drake`, `.json`, Scala source, and tests. README supplies project orientation and architecture; DRACO.md establishes current operating rules and verification status; the journal supplies design history and provenance; code and tests establish implementation behavior. The overview should link to repository versions of these materials when it is published outside this project.
