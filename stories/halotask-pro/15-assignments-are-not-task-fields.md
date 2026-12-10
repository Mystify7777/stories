# Chapter 15: Assignments Are Not Task Fields

Once a project could own tasks, the next question was how to represent responsibility. A single assigneeId field would have been the obvious shortcut. It would also have made a multi-person task awkward: each member can have a different state of progress, and removing someone from a project should not require rewriting every task they once touched.

The server therefore separates ProjectTask from TaskAssignment.

## A project task has a project owner

ProjectTask lives in its own collection and has projectId, but no userId. Its ownership is the project, not whichever member happened to create it. The creator is recorded separately. Deletion is soft, and only an Owner can list or restore deleted tasks. Every task write carries a mutationId. Creates use a unique partial index; other writes store a bounded appliedMutations marker in the same document update as the task change.

The marker is scoped to both mutation ID and member. Two different members can independently generate the same string without colliding. A successful no-op is recorded too: closing an already closed task or restoring a task that is not deleted still records the mutation and advances the revision. Otherwise a replay could be mistaken for a new operation after the task changes again. Reusing an ID with a different payload is rejected.

The write module is intentionally centralized. It owns writes to ProjectTask and TaskAssignment, making it a future insertion point for activity/outbox work. The project task version is not a timestamp. It is a structured token derived from membership revision, task count and task revision sum; after assignments were added, the token also included assignment count and revision sum. The client treats the value as opaque and compares it for equality.

## Assignment state belongs to the relationship

TaskAssignment is one row per task and user. It stores the assignee's status, completion time, who assigned them, and a soft-removal marker. Its unique task/user index prevents duplicate rows. Assigning can revive a previously removed row as todo; unassigning marks the row removed rather than deleting it.

An assignment write changes only the assignment row. It does not modify the task document, task revision, or task updatedAt. This keeps one member's progress from becoming a task-field conflict for every other member. Every task view joins active assignment rows with current project membership at read time. A person who leaves or is removed disappears from every task without a bulk rewrite; if that person later rejoins, the retained assignment row can become visible again.

Authorization follows the relationship. An assignee can update their own status; an Owner can update any assignee's status. A Member cannot change another member's status. Close and reopen permissions also depend on the current assignment set. The API checks authority before inspecting a target in cases where doing so would leak whether another member is assigned.

## Time is deliberately not a shared instant

Project dueDate is a calendar day validated as a real YYYY-MM-DD and stored at UTC midnight as a canonical representation of that day. Project dueTime is a wall-clock HH:mm string with no timezone. The server stores and returns both without conversion. The client displays them as entered and does not construct a Date from the pair.

That is a real trade-off. Two members in different time zones see the same clock string, but “17:30” does not identify one shared instant for the whole team. The project has no timezone field, startTime, or reminder system at this phase. The UI explains that times are not converted to each member's timezone. It is better to expose this limitation than to silently invent a timezone.

The open task list is cached under a user-and-project key and lightly polled every 45 seconds while the page is visible, online, and showing a server answer. Closed tasks are paginated, online-only, and held in memory. Deleted tasks are Owner-only. Client task writes and assignment controls are not part of this read-side phase; they are later work.

## Bounded guarantees

The implementation caps open tasks at 500 and task writes at 120 per minute per user. Active assignments are limited to 20, but the project notes that concurrent requests can overshoot this abuse bound. Assignment writes can also land in a narrow race with task deletion or membership removal because the task/assignment path does not use a cross-document transaction; read-time membership filtering is the authority. The real-MongoDB suite is where unique-index and conditional-write claims are tested. The default in-memory doubles cannot prove those database semantics.

### Evidence trail

- [P5a project task server implementation](https://github.com/Mystify7777/Halotask-Pro/commit/ee2e99daeeda77f0a081bc5419d66abde6434028)
- [P5b assignment implementation](https://github.com/Mystify7777/Halotask-Pro/commit/a86b6bc4bd4a9db72c4297662c78f7a52db22652)
- [P5c client read implementation](https://github.com/Mystify7777/Halotask-Pro/commit/e2cb8a6d4be111e8dfe981144a7ffa075f63ea5c)
- [Project task write service](https://github.com/Mystify7777/Halotask-Pro/tree/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-server/src/services)
- [Assignment model and read service](https://github.com/Mystify7777/Halotask-Pro/tree/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-server/src/models)
- [Canonical project task API contract](https://github.com/Mystify7777/Halotask-Pro/blob/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-server/tests/contracts/projectTasks.json)
- [Project architecture decisions and known limits](https://github.com/Mystify7777/Halotask-Pro/blob/0fc6b4320424e367a07a5b670dada803f9f4b100/docs/context.md)
