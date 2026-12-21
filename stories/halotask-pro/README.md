# HaloTask Pro: The Work Between Click and Consistency

*A chapter-based engineering narrative about building a productivity application that must remain useful when the network, session, or user's attention does not cooperate.*

HaloTask Pro began as a task manager, but its most interesting engineering questions sit beyond the task form. What happens when a user creates a task without a connection? What if the request succeeds but the response never arrives? What if the account changes while queued work is waiting? How can progress history remain coherent across devices? And what changes when the same product must support both private work and collaborative projects?

This book follows the public repository's implementation, tests, documentation, and recorded development history. It is technical narrative, not a feature brochure: implemented behavior is distinguished from product claims, plans, and behavior that still needs production verification.

## Contents

1. [A Checklist Is the Easy Part](01-a-checklist-is-the-easy-part.md)
2. [Drawing the System's Boundaries](02-drawing-the-systems-boundaries.md)
3. [The Queue Is a Promise](03-the-queue-is-a-promise.md)
4. [An Account Is Part of the Data](04-an-account-is-part-of-the-data.md)
5. [Remembering What Was Finished](05-remembering-what-was-finished.md)
6. [A Tree That Must Not Lie](06-a-tree-that-must-not-lie.md)
7. [The Product Around the Task](07-the-product-around-the-task.md)
8. [Authentication Is More Than a Token](08-authentication-is-more-than-a-token.md)
9. [Tests as Executable Arguments](09-tests-as-executable-arguments.md)
10. [The Honest Edge of the System](10-the-honest-edge-of-the-system.md)
11. [A Completion Is an Event](11-a-completion-is-an-event.md)
12. [The Queue Became a Transaction](12-the-queue-became-a-transaction.md)
13. [The Tree Remembered the Wrong Day](13-the-tree-remembered-the-wrong-day.md)
14. [Personal Is Not a Project](14-personal-is-not-a-project.md)
15. [Assignments Are Not Task Fields](15-assignments-are-not-task-fields.md)
16. [The Page That Belonged to Another Project](16-the-page-that-belonged-to-another-project.md)
17. [When Retrying an Email Would Be Wrong](17-when-retrying-an-email-would-be-wrong.md)
18. [The Server Had to Prove It Was Awake](18-the-server-had-to-prove-it-was-awake.md)
19. [Before the Queue, There Was a Checklist](19-before-the-queue-there-was-a-checklist.md)

## Architecture at a glance

### Offline mutation lifecycle

```mermaid
flowchart TD
    A["User changes a task offline"] --> B["Persist task list + queue in one IndexedDB transaction"]
    B --> C{"Network available?"}
    C -- "No" --> D["Keep durable local intent and report pending/offline"]
    D --> C
    C -- "Yes" --> E["Capture account ID + token"]
    E --> F["Replay bounded, idempotent mutations"]
    F --> G{"Server outcome"}
    G -- "Accepted" --> H["Reconcile only if the answer is still current"]
    G -- "Auth / transient failure" --> I["Retain the unresolved queue suffix"]
    G -- "Permanent refusal" --> J["Surface the rejection; do not claim sync"]
```

### Completion history lifecycle

```mermaid
flowchart TD
    A["User completes or reopens a task"] --> B["Create one completionId and event timestamp"]
    B --> C["Online task write or durable offline completion entry"]
    C --> D["Server arbitrates task completionId"]
    D --> E["Write or revoke exact CompletionRecord"]
    E --> F["Canonical history read"]
    F --> G{"Does canonical answer contain this completion?"}
    G -- "Yes" --> H["Acknowledge on this device"]
    G -- "No" --> I["Keep local completion unreconciled"]
```

### Personal and Projects ownership

- **Personal:** user-owned tasks, private history, personal Growth Tree, and the existing offline mutation pipeline.
- **Projects:** project-owned tasks, membership-based authorization, separate assignment records, and online-only mutations in the current implementation.
- These contexts share an application shell, not a single ownership model or a single synchronization contract.

## Reading notes

- **Historical source revision for chapters 1–10:** [e95ba08b107dcb0bd7e2941850bfb8246727b309](https://github.com/Mystify7777/Halotask-Pro/tree/e95ba08b107dcb0bd7e2941850bfb8246727b309). Those chapters remain pinned to the source revision they originally examined.
- **Newer source revisions:** chapters 11–18 link to the commits and source files relevant to each later development. The latest reviewed project-task read-side fix is [0fc6b4320424e367a07a5b670dada803f9f4b100](https://github.com/Mystify7777/Halotask-Pro/tree/0fc6b4320424e367a07a5b670dada803f9f4b100).
- **Verification:** GitHub Actions reports the CI workflow for 0fc6b432 as successful ([run 48540462819](https://github.com/Mystify7777/Halotask-Pro/actions/runs/48540462819)); the Vercel status is also successful. This writing pass did not execute the test suite or independently exercise production services. Historical test counts and environment limits are attributed to the project logs.
- **Implementation evidence:** source and test files are linked from the chapters. A test file is not itself evidence that a test ran.
- **Documentation:** README and engineering notes describe intent and recorded decisions, but do not by themselves prove production behavior.
- **Privacy:** this book intentionally excludes demo credentials and secrets.
- **Scope:** only the public repository is covered. No source files are modified by this documentation project.

## The central thread

The chapters follow one recurring problem: local intent must survive the gap between what a user does and what a server can confirm. The final chapter traces the product's documented path from its Codeveda-era standalone predecessor to the current offline-capable, collaborative application, while marking the chronology the repositories cannot establish. The newer chapters extend that question across completion events, transactional local persistence, bounded reward timestamps, project membership, assignment state, cross-project UI races, external delivery, and backend readiness. Personal productivity and collaborative projects now share a product, but they do not share every data owner or consistency guarantee.

---

[Source repository](https://github.com/Mystify7777/Halotask-Pro) · [Back to the library](../../README.md)
