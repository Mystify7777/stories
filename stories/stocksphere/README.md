# StockSphere: Ownership at the Query Boundary

*A chapter-based engineering narrative about a multi-shop inventory application where isolation, history, and honesty about a sleeping server are the main engineering problems.*

StockSphere lets a shop owner run more than one shop, track products and their prices and quantities in each, see what changed and when, and move stock between shops. A Spring Boot API sits behind a React single-page client, and the whole thing was built in a burst: 27 of its 32 commits land on 2026-04-12 and 2026-04-13, with a few later changes to documentation and the hosted database.

The README describes a marketplace with public shops, inquiries, notifications and role-based access. The implementation focuses on the shop owner. This book follows two questions through the code. How does the service establish which stock an owner can change? When the quantity changes, what evidence does the system keep?

This book follows the source, the tests, the engineering log, a self-written audit, and the commit history. It separates implemented behavior from README claims and from plans, and it says where a statement is a prediction from reading code and not an observation.

The reviewed source revision is [12a9d85](https://github.com/Mystify7777/StockSphere/tree/12a9d850567648a65895bac250ed6d7bb96973c2) (2026-08-08).

## Contents

1. [The README Describes a Larger Product Than the Code](01-the-readme-describes-a-larger-product-than-the-code.md)
2. [Ownership Is a Query Shape](02-ownership-is-a-query-shape.md)
3. [Roles and Permissions](03-a-role-nothing-reads.md)
4. [A Token With a Fifteen-Minute Life](04-a-token-with-a-fifteen-minute-life.md)
5. [Every Stock Change Leaves a Row](05-every-stock-change-leaves-a-row.md)
6. [A Transfer Is Two Rows and One Transaction](06-a-transfer-is-two-rows-and-one-transaction.md)
7. [What the Code Does Not Guard Against](07-what-the-code-does-not-guard-against.md)
8. [Configuration That Refuses to Start](08-configuration-that-refuses-to-start.md)
9. [The Server That Sleeps](09-the-server-that-sleeps.md)
10. [One Test Class and a Self-Assessment](10-one-test-class-and-a-self-assessment.md)

A supporting chronology is in [Engineering Decisions](engineering-decisions.md).

## Architecture at a glance

~~~mermaid
flowchart TD
    UI[React client] --> API[Spring Boot API]
    API --> F[JWT filter: subject to user]
    F --> C[Controllers]
    C --> S[Services]
    S --> R[Owner and shop lookups]
    R --> DB[(MySQL)]
    S --> L[Stock movement ledger]
    L --> DB
    S --> T[Transfer: one transaction, two movements]
    T --> L
~~~

The diagram shows what the code does. It leaves out what the README promises and the code does not contain: a public marketplace, inquiries, notifications, and role-based permissions.

## Reading notes

- **Source revision:** [12a9d850567648a65895bac250ed6d7bb96973c2](https://github.com/Mystify7777/StockSphere/tree/12a9d850567648a65895bac250ed6d7bb96973c2). Source links are pinned to it; commit links point at the commit that made the change.
- **Project documentation:** [README](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/README.md), [context](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/context.md), [engineering log](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/logs.md), [full-scan audit](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/fullscan.md), and [roadmap](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/roadmap.md). The first part of the log is a template, not history; see Chapter 1.
- **Verification:** reading the source, the test file, the CI workflow, and the history are different evidence from running them. No tests, builds, requests, or browsers were run, the CI results were not retrieved, and the live deployments were not requested.
- **Self-assessment:** the audit's scores are the author's own judgment on 2026-04-13. They are used as a map, not as proof.
- **Scope:** only the public StockSphere repository is covered. This work does not modify its source. Another public repository shares the StockSphere name; it is unrelated.
- **Related reading:** [Cold-Start Handling Across Four Projects](../cold-start-handling-comparison.md) compares this project's wake-up handling with three others, and the [ShopStock](../shopstock/README.md) book covers a different answer to the stock-history problem.

## The central thread

The transfer service checks both shops against the caller before looking up a product by SKU. It saves two quantities and two movement records within one transaction. Other product operations also record movements, but their writes can succeed or fail independently.

For a closer look at those two decisions, start with [ownership checks](02-ownership-is-a-query-shape.md) and [stock transfers](06-a-transfer-is-two-rows-and-one-transaction.md).
