# Chapter 14: Personal Is Not a Project

The next product change was not another filter or task field. It changed the answer to a more fundamental question: who owns a task?

HaloTask Pro began with a user-owned model. The personal task belongs to one account, its history and Growth Tree are personal, and the offline queue is scoped to that account. Adding a projectId to that model would have made it tempting to reuse the same mutation pipeline for collaborative work. But a shared task has different authority, lifecycle, and concurrency rules. The project direction therefore introduced a separate project domain rather than turning personal tasks into tasks with an optional team label.

## A boundary before a screen

The first Projects phase was server-only and disabled by default behind PROJECTS_ENABLED. It introduced Project and ProjectMember records, a pure permission function, and a membership check on every request. Non-members, removed members, malformed IDs, and nonexistent projects return the same not-found response. That deliberately avoids turning the API into a project-existence oracle. Archived projects are read-only.

The initial role model stayed small: Owner and Member. The server did not trust a role cached in the browser as the authorization source; membership is read from persistence for each request. The feature began without a UI, invitations, tasks, activity, My Work, notifications, or offline writes. The ownership and authorization boundary existed before the product tried to make collaboration look finished.

## Membership is a transaction

The next phase added invitations and the membership lifecycle. These operations share a per-project lock and run in MongoDB transactions, with the permission check repeated inside the transaction. The transaction boundary prevents overlapping invite, revoke, accept, leave, remove, and ownership-transfer operations from each observing a partial lifecycle state. It also creates a deployment constraint: these operations require a replica set or mongos. On a standalone MongoDB deployment they return TRANSACTIONS_UNAVAILABLE rather than pretending the lifecycle mutation succeeded.

Invitation tokens are generated from 32 random bytes, stored only as SHA-256 hashes, delivered in the URL fragment, single-use, and valid for seven days. Acceptance is bound to the invited email address. There is an important limit: registration does not verify email, so matching the account's email does not prove control of a mailbox when that address has no existing verified account. The client moves a well-formed token out of the URL fragment into sessionStorage before React renders and scrubs the address bar. It does not place the token in localStorage, IndexedDB, router state, logs, or request URLs. Joining requires an explicit user action; opening a link does not silently accept an invitation.

The client also treats uncertain outcomes carefully. A lost response is not proof that a write failed. Membership and invitation operations are online-only, bound to the session that initiated them, and not automatically retried. The client uses exact response contracts and a fresh read to settle ambiguous results. A resend is not an innocuous retry: it rotates the link, sends another email, and spends rate budget.

## Two contexts, not one blurred model

Personal remains private and user-owned. Its task queue, personal history, reminders, and Growth Tree retain their existing semantics. Project data is owned by the project and governed by membership. The two systems can share selected pure validators or conflict rules, but the architecture deliberately prevents project code from reaching into personal persistence and synchronization modules.

That boundary also determines what the product does not yet do. At the current reviewed source revision, project task reads exist, but client task creation and editing, client assignment controls, activity history, My Work, and notifications are later phases. Project mutations are online-only. No personal offline queue is reused for collaborative task writes.

This is a less glamorous sequence than shipping a single “Teams” screen, but it gives the product a defensible answer to data ownership before multiple users can mutate the same object.

### Evidence trail

- [Issue #70: Projects foundation](https://github.com/Mystify7777/Halotask-Pro/issues/70)
- [Project models and permissions](https://github.com/Mystify7777/Halotask-Pro/tree/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-server/src/models)
- [Membership transactions and invitation services](https://github.com/Mystify7777/Halotask-Pro/tree/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-server/src/services)
- [Invitation acceptance client flow](https://github.com/Mystify7777/Halotask-Pro/tree/d88ca5335b2c10b9fbdf8df839f05b939a94d382/halotasks-client/src/invitations)
- [Membership lifecycle implementation](https://github.com/Mystify7777/Halotask-Pro/commit/55fac2b6fda6c89e77445c2b230b1a008fcc7b31)
- [Project invitation lifecycle](https://github.com/Mystify7777/Halotask-Pro/commit/ae4a30532bfb4a5a073784eb0c6f5ced5971722c)
- [Project architecture and constraints](https://github.com/Mystify7777/Halotask-Pro/blob/0fc6b4320424e367a07a5b670dada803f9f4b100/docs/context.md)

### What this decision costs

The product now has two domain models, two authorization paths, and separate client read/write semantics. That increases code and test surface. The benefit is that personal privacy and offline guarantees are not weakened to make collaborative features easier to bolt on. The project model is still incomplete: client write and downstream collaboration phases remain future work.
