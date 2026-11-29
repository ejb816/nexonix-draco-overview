# DRACO Support and Overview

This repository contains reader-facing documentation for the DRACO framework developed in [Nexonix](https://github.com/ejb816/nexonix). It is intended to help developers and users understand what DRACO is, why it is designed as it is, how its parts fit together, what is implemented, and where development is heading.

The documentation is being developed from the Nexonix README, `DRACO.md`, the `draco-dev-journal`, source definitions and code, and the designer’s account of DRACO’s intent. Historical work-session plans are treated as context; implementation claims should be checked against dated evidence.

## Project documents

- [DRACO Overview](DRACO_OVERVIEW.md) is the main narrative. It introduces DRACO’s purpose and design conception, explains its central concepts and architecture, summarizes its development history and implementation state, and describes expected directions.
- [Overview Outline](OVERVIEW_OUTLINE.md) is the structural guide for the overview. Each subsection heading in the outline corresponds to a titled narrative subsection in the overview.

The README is the project’s entry point and navigation page. The overview is the document to read for a connected explanation of DRACO. The outline helps maintain its structure as the narrative grows.

## Source material

The overview draws on the technical and historical material maintained in Nexonix:

- [Nexonix README](https://github.com/ejb816/nexonix/blob/main/README.md) — project introduction, architecture, examples, working features, and getting started.
- [DRACO.md](https://github.com/ejb816/nexonix/blob/main/DRACO.md) — current architecture baseline, development practices, verification gates, and handoff protocol.
- [Development journal introduction](https://github.com/ejb816/nexonix/blob/main/draco-dev-journal/draco-dev-chapter-00-intro.md) — journal conventions, development trajectory, and chapter index.
- [Nexonix source tree](https://github.com/ejb816/nexonix/tree/main/src) — DRAKE and JSON definitions, Scala implementation, and tests that provide evidence for implementation claims.

The journal records development at particular points in time. Read it as design and implementation history, and use current documentation, source, and tests when describing the present state.

## Images and diagrams in project Markdown

Any Markdown document in this repository can embed an image stored in the repository. Keep shared diagrams and other project images in an `images/` directory at the repository root, and use a relative path from the Markdown file. Relative paths keep the documents and images working when the repository is cloned or viewed on GitHub.

For example, from a Markdown file in the repository root:

```markdown
![DRACO definition-to-target projection](images/definition-to-target.svg)
```

Use concise, descriptive alt text so the image’s purpose is clear to readers and assistive technologies. To make an embedded image clickable, wrap it in a link:

```markdown
[![DRACO domain relationship diagram](images/domain-relationships.png)](images/domain-relationships.png)
```

For a Markdown file in a subdirectory, adjust the relative path accordingly, for example `../images/domain-relationships.png`. Use the repository’s exact filename casing. There are no image assets in the repository yet; add an image when a diagram or illustration is ready, then link it from the relevant narrative section.
