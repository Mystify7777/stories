# GitHub Stories

A curated, evidence-based library of technical books about the projects, engineering decisions, and contributions behind my GitHub work.

## Documentation principles

- Document public repositories only. Private repositories are excluded from public documentation.
- Substantial projects receive a book: one folder per project, one Markdown file per chapter, and a project README that serves as the book's contents page.
- Write narrative technical nonfiction, not a feature inventory or compressed audit report. Explain the problem, decisions, implementation, failures, trade-offs, tests, and evolution.
- Separate source-verified behavior from README claims, plans, historical context, and unverified production behavior.
- Credit collaborative work accurately; distinguish original project ownership from contributions to forks and cohort repositories.
- Do not publish credentials, tokens, personal secrets, or other sensitive data.
- Do not modify source repositories as part of this documentation workflow.

## The library

### Engineering books

- [AquaVeda v2: Building a Civic Water Platform Without Guessing](stories/aquaveda-v2/README.md) — the SIH-origin product's deliberate rebuild, Knowledge discovery and metadata, query measurement, governance audit durability, immutable revisions, asset security constraints, and remediation-grant identity boundaries.
- [HaloTask Pro: The Work Between Click and Consistency](stories/halotask-pro/README.md) — an offline-first productivity application, its sync queue, account isolation, task history, Growth Tree, reminders, and authentication.
- [CyberShield](stories/cybershield/README.md) — a cybersecurity platform covering TrustScan, AI service boundaries, incident reporting, authentication, community moderation, and operational concerns.
- [DevLens](stories/devlens/README.md) — a framework-agnostic diagnostics engine covering event capture, dispatch, retention, inspection, and session import.
- [ShopStock: The Ledger Must Tell the Truth](stories/shopstock/README.md) — an offline-first stock register, immutable stock history, transactional inventory changes, synchronization boundaries, product metadata, and the trade-offs behind a small-shop workflow.
- [StockSphere: Ownership at the Query Boundary](stories/stocksphere/README.md) — how a multi-shop inventory system checks ownership, records stock movements and transfers stock between shops. The book traces the implementation and the limits of its five transfer tests.
- [Mystify Observatory: A Portfolio That Became an Observatory](stories/mystify-observatory/README.md) — a development-stage engineering book about the shared three-perspective portfolio, its application/window shell, project presentation, Explorer discovery, Engineer investigations, visitor-owned state, auditable module maps, and adaptive chrome. **Draft source material for future investigations; not a claim that the Observatory is production-ready.**

### Project research

- [Public repository inventory](docs/repository-inventory.md) — a discovery index and evidence-status tracker, not a substitute for individual project audits.

The short-form [DevLens landing page](stories/devlens.md) points to the full engineering book. Focused AquaVeda incident stories are linked from the AquaVeda v2 book rather than duplicated there.

## Book standard

Each book should have a coherent chapter sequence. Every chapter should develop a technical question, explain the relevant reasoning and implementation, cite evidence, and connect to the wider narrative. Chapters should be substantial and self-contained without repeating the same overview. Diagrams, code excerpts, tests, decisions, and links should be used where they clarify the story.

A book must not invent incidents or motivations to make the narrative dramatic. When evidence is missing, say so. Test files are not the same as executed test results, and deployed URLs are not proof of production health.

## Workflow

1. Inventory the public repository.
2. Inspect documentation, source, tests, configuration, and relevant history.
3. Design the chapter outline from evidence before writing.
4. Draft each chapter as a separate file inside the project folder.
5. Review the complete book for technical accuracy, privacy, attribution, chronology, transitions, and repetition.
6. Open a pull request from a dedicated branch for review before merging.

The initial commit established this repository. All subsequent documentation changes must use a dedicated branch and pull request.
