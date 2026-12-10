# ShopStock: The Ledger Must Tell the Truth

*A chapter-based engineering narrative about building an offline-first stock register where inventory history, local intent, and remote persistence must agree.*

ShopStock began with a deliberately narrow product goal: replace the paper stock register used by a small physical shop. It is not intended to become a point-of-sale, ERP, or accounting system. That constraint shapes nearly every interesting engineering decision in the repository.

The central problem is deceptively simple. A shop owner changes a quantity, often on a phone and sometimes without a network connection. The application must preserve what happened, keep the visible stock count useful, and eventually synchronize the operation without duplicating or silently rewriting it. Product metadata, cost history, reversals, and future expiry lots all depend on getting those boundaries right.

This book follows the public repository's documentation, source, tests, issues, and selected commit history. It distinguishes implemented behavior from design intent and unfinished work. The reviewed source revision is [6b271e1](https://github.com/Mystify7777/shopstock/tree/6b271e1f40016d42eaa7e208b5c076e4a040f1c7).

## Contents

1. [A Stock Count Is a Projection](01-a-stock-count-is-a-projection.md)
2. [A Retry Must Not Move Stock Twice](02-a-retry-must-not-move-stock-twice.md)
3. [A Stale Form Is a Concurrent Write](03-a-stale-form-is-a-concurrent-write.md)
4. [The Queue Has Dependencies](04-the-queue-has-dependencies.md)
5. [Opening Stock Belongs in the History](05-opening-stock-belongs-in-the-history.md)
6. [A Cost Number Needs a Denominator](06-a-cost-number-needs-a-denominator.md)
7. [Expiry Is a Lot, Not a Product Field](07-expiry-is-a-lot-not-a-product-field.md)
8. [The Form Cannot Promise What the Domain Cannot Keep](08-the-form-cannot-promise-what-the-domain-cannot-keep.md)
9. [The Layout That Failed at 200 Percent Text](09-the-layout-that-failed-at-200-percent-text.md)
10. [A Passing Test Has an Environment](10-a-passing-test-has-an-environment.md)
11. [An Error Code Can Be Inherited](11-an-error-code-can-be-inherited.md)
12. [Configuration Values Have Shapes](12-configuration-values-have-shapes.md)
13. [The Backend Learned to Cold-Start](13-the-backend-learned-to-cold-start.md)

## Architecture at a glance

~~~mermaid
flowchart TD
    UI[User action] --> S[Frontend service]
    S --> D[Pure domain rules]
    S --> R[IndexedDB repositories]
    R --> E[Immutable stock events]
    R --> P[Product quantity projection]
    R --> Q[Sync queue]
    Q --> W[Sync drainer]
    W --> API[Backend API]
    API --> TX[Transactional persistence]
    TX --> DB[(MongoDB)]
~~~

The diagram is intentionally simplified. Outbound synchronization exists, but the repository audit identified inbound pull-and-merge as unfinished. A successful upload is not proof that another device has converged.

## Reading notes

- **Source revision:** [6b271e1f40016d42eaa7e208b5c076e4a040f1c7](https://github.com/Mystify7777/shopstock/tree/6b271e1f40016d42eaa7e208b5c076e4a040f1c7). Source links are pinned where practical so later changes do not silently change the evidence behind a chapter.
- **Project documentation:** [Architecture](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/ARCHITECTURE.md), [Build progress](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md), and [Product requirements](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PRD.md).
- **History:** selected implementation milestones are linked to commits. Commit messages and progress notes are evidence of recorded work, not independent proof of deployed behavior.
- **Open work:** [#39 inbound sync](https://github.com/Mystify7777/shopstock/issues/39), [#40 failed-sync recovery](https://github.com/Mystify7777/shopstock/issues/40), and [#29 expiry lots](https://github.com/Mystify7777/shopstock/issues/29) remain constraints on what the current system can honestly claim.
- **Verification:** test files, reported local test runs, sandbox execution, browser checks, and production behavior are different evidence classes. No test suite or deployed environment was executed for this documentation pass.
- **Scope:** only the public ShopStock repository is covered. This documentation work does not modify ShopStock source code.

## The central thread

The project repeatedly rejects a tempting shortcut: storing a convenient value in the wrong place and hoping later layers can repair the meaning. Quantity is not an independent fact from its event history. Sync status is not part of an immutable stock event. A product edit is not permission to overwrite fields the user did not change. Expiry is not one date on a product that may have several batches.

The result is a system whose correctness depends less on clever algorithms than on keeping authority in the right layer.
