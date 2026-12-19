# 4. The Engine Room starts with a question

A project-by-project list answers “what did I build?” It does not always answer the more interesting engineering question: “what problem kept appearing, and how did different systems solve it?”

The Engine Room's direction changed accordingly. Its entry point is an engineering question or philosophy, then it shows how that question appears in specific projects. This makes cross-project reasoning the organizing principle without pretending that every project shares the same architecture.

## The inspection ladder

The Engine Room retains a five-step inspection ladder:

1. Structure
2. State
3. History
4. Constraints
5. Tradeoffs

The ladder is a way to deepen inspection of one project. It is distinct from the question-led view, which compares how different projects address a recurring problem.

The question-led view and project-led view are both available. A visitor can start with a question, inspect a project example, move into that project's inspection, and return to the original question. Navigation state is designed to preserve that context rather than strand the visitor in a different part of the Engine Room.

## The initial question set

The current theme source contains four cross-project questions:

| Theme | Question | Current examples |
|---|---|---|
| `repeated-and-stale-work` | What happens when a change arrives twice, or late? | HaloTask Pro, ShopStock, AquaVeda v2 |
| `untrusted-input` | What must be true before outside input can act? | CyberShield, DevLens |
| `observing-without-owning` | Does watching the work change it? | CyberShield, DevLens |
| `honest-waiting` | What can a client honestly say while it waits? | AquaVeda v2, HaloTask Pro, CyberShield, StockSphere |

These themes are not universal categories imposed on the portfolio. They are the current set supported by the source material. A project can appear in more than one theme when each connection explains a different implementation.

## The evidence shape

A useful investigation follows a consistent reasoning sequence:

```text
Problem and context
  → engineering principle
  → reasoning and decision
  → project-specific implementations
  → evidence
  → limitations and lessons
  → related projects
```

The examples are not just links with a shared label. Each explains the actual implementation difference.

For example, the repeated-work theme compares three distinct ways of controlling duplicate or stale operations:

- HaloTask Pro expects offline mutations to be retried and gives each mutation an identity the server can recognize.
- ShopStock checks a stock-event ID before applying a quantity change, with the event and quantity update inside one transaction.
- AquaVeda's restoration-race investigation uses a credential generation and conditional writes so a stale restoration path cannot win after the state has moved on.

The shared question is not “these projects all use idempotency.” The useful point is that the key and the enforcement location differ with the risk.

The untrusted-input theme compares server-side URL validation in CyberShield with all-or-nothing validation of imported session history in DevLens. One guards an outbound network request; the other guards a state mutation. The word “validation” alone would hide the difference.

The observing-without-owning theme contrasts CyberShield's read-only scan-status request with DevLens's separation of EventBus dispatch and EventStore retention. The honest-waiting theme compares four distinct approaches to a backend that may be cold or slow. It records the limits of each rather than declaring a winner without measured outcomes.

## No fake telemetry

The Engine Room is an inspection and explanation surface. It is not a live observability platform for every portfolio project.

The implementation labels evidence according to what it is allowed to claim. The product brief explicitly says that Engineer Mode must not show modeled or simulated states as live runtime observations. The question landing copy also states that nothing there is live telemetry.

This matters because an attractive diagram can look like a real system monitor. If the data is authored architecture or an explanatory model, it must be labelled that way. A static project does not magically acquire runtime metrics because a panel has room for a chart.

## Module maps connect explanations to source

The Engine Room can show a project module map and highlight files cited by an investigation step. PR #235 added a “On the module map” evidence row and a “Show on map” action that scrolls to the relevant graph. PR #240 generalized the map registry so a project can have more than one map; its DevLens example can switch between a workspace map and a deeper `@devlens/panel` map.

The map is not a substitute for evidence links. It is a second navigation aid that makes cited files easier to locate in a selected architecture slice.

## Evidence and limits

- [Issue #179 — cross-project engineering philosophies](https://github.com/Mystify7777/Mystify/issues/179)
- [Issue #201 — expand investigation coverage](https://github.com/Mystify7777/Mystify/issues/201)
- [PR #205 — question-led themes and project/question navigation](https://github.com/Mystify7777/Mystify/pull/205)
- [PR #235 — cited files on the module map](https://github.com/Mystify7777/Mystify/pull/235)
- [PR #240 — multiple module maps and DevLens drill-down](https://github.com/Mystify7777/Mystify/pull/240)
- [Theme source](https://github.com/Mystify7777/Mystify/blob/master/src/features/engineer/engine-room/themes/content.ts)

Issue #179 is closed after the initial philosophy-led structure landed. Issue #201 remains open because its explicit portfolio-wide coverage audit was not included in PR #205. The current theme list is a useful start, not proof that every eligible project has been reviewed or that every investigation has complete source coverage.
