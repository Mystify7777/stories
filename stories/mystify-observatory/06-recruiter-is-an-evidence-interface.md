# 6. Recruiter is an evidence interface

Recruiter mode is not a smaller version of Engineer mode. Its job is to make the work understandable quickly and make the strongest proof easy to reach. Technical depth is still available, but it should not be the price of understanding what a project does.

Issue #148 captures the underlying problem: the earlier project presentation foregrounded internal vocabulary such as thesis, engineering identity, entry question, capability, and expandable ontology layers. Those concepts can be useful to an engineer, but they do not answer a recruiter's first questions in plain language.

## The case-study contract

The Recruiter project detail should answer:

1. What is this project?
2. What problem does it address?
3. What did the owner personally build or lead?
4. What is the strongest concrete proof?
5. Where can the visitor try it or inspect the code?

The project detail therefore uses a case-study composition: context/problem, solution and capabilities, role/scope, a small number of meaningful engineering decisions, result/current status, and deeper technical links.

The data model in `src/features/projects/case-studies.ts` deliberately separates authored presentation content from registry facts. It supports a plain-language summary, problem, solution, contribution, short role label, proof link, evolution, capabilities, decisions, and evidence notes. Capability statements carry evidence links. The file's own rules say not to add metrics without a source.

This is an important division of responsibility. The registry remains responsible for canonical project facts such as status, stack, deployment, and recorded decisions. The case-study content supplies wording the registry does not contain, such as the owner's contribution and a plain-language problem/solution explanation.

## Four featured projects, not four identical claims

The current featured sequence is:

1. AquaVeda v2
2. HaloTask Pro
3. CyberShield
4. StockSphere

The order is a presentation decision, not a maturity or deployment ranking.

The case-study content distinguishes ownership and collaboration:

- **AquaVeda v2:** product and technical lead for the rebuild, working with primary contributors. The original SIH project remains a team project; the v2 rebuild is not described as a solo effort.
- **HaloTask Pro:** sole developer, with the contribution wording describing its evolution from a vanilla JavaScript todo list into a MERN productivity application. Development tools are described as tools, not as co-owners.
- **CyberShield:** project lead and primary developer, with selected frontend contribution attributed separately.
- **StockSphere:** full-stack platform built by the owner, with the implementation described through its actual Spring Boot, MySQL, and React boundaries.

These are not interchangeable ownership stories. The portfolio must not erase collaborators or overstate a contribution simply to make the cards look symmetrical.

## The evidence audit corrected the story

Issue #74 began with missing technology and deployment data, empty evidence collections, and a Recruiter statement whose project count was unclear. Its acceptance criteria explicitly rejected synthetic constraints, trade-offs, or observations added only to fill the registry.

The work was reconciled by PR #150. Issue #75 was corrected by PR #151: the credential wording became the certificate-backed “Software Grand Finale Participant” rather than the unsupported “Finalist” claim.

The rule is broader than credentials. A deployment status, technology list, project outcome, and personal contribution each need their own basis. A platform deployment in a provider dashboard is not a browser smoke test. A project repository is not proof that every listed capability is working in production.

## The dashboard still has a smaller gap

PR #199 delivered the dedicated Recruiter project-detail composition. The deeper case-study content exists for all four featured projects.

Issue #148 remains open because the dashboard's Featured Projects module still shows the project name and engineering identity without the plain-language product summary and concise personal contribution requested by the issue. The correct fix is a compact summary and role line, not four full case studies squeezed into the dashboard.

There is also a stale comment in the current `case-studies.ts` file saying StockSphere has no authored case study, even though the file contains a StockSphere case-study record. That is documentation drift inside the source and should be corrected; it is not evidence that the record is absent.

## Screenshots are separate evidence

Issue #203 requires genuine application screenshots, with version-specific assets and safe demo data. A generated mockup or repository page is not a project screenshot. AquaVeda v0, v1, and v2 must not share an image that implies they are the same implementation.

Screenshots can help a recruiter understand a product, but they do not replace source evidence, an accurate contribution statement, or a verified live destination.

## Evidence and limits

- [Issue #148 — Recruiter presentation](https://github.com/Mystify7777/Mystify/issues/148)
- [Issue #74 — content/evidence integrity](https://github.com/Mystify7777/Mystify/issues/74)
- [Issue #75 — SIH credential wording](https://github.com/Mystify7777/Mystify/issues/75)
- [Issue #203 — genuine project screenshots](https://github.com/Mystify7777/Mystify/issues/203)
- [PR #150 — content audit reconciliation](https://github.com/Mystify7777/Mystify/pull/150)
- [PR #151 — credential correction](https://github.com/Mystify7777/Mystify/pull/151)
- [PR #199 — Recruiter project composition](https://github.com/Mystify7777/Mystify/pull/199)
- [Case-study source](https://github.com/Mystify7777/Mystify/blob/master/src/features/projects/case-studies.ts)

The current source contains case-study content, but issue #148's compact dashboard presentation is still unfinished. The screenshot inventory in #203 is also open. This book does not claim that every project screenshot, live link, or recruiter-facing proof point is complete.
