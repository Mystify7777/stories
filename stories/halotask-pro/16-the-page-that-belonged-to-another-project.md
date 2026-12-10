# Chapter 16: The Page That Belonged to Another Project

A project task page has more than one identity. It belongs to a project, it is loaded under a user session, and its pagination belongs to one particular view of the closed-task list. The first P5c implementation guarded a delayed page response against a session change, but that was not enough.

The review found a cross-project race. A user could open the closed list in Project A and request page two. Before that response arrived, they could switch to Project B and load its first page. The old callback checked the session, which had not changed, and could append Project A's page-two rows to Project B's list. Both requests belonged to the same user, so account isolation alone could not protect the view.

## Identity must include the view

The correction tags closed-list state with the session generation, project ID, and view-run identity. A new read starts a new view. Closing the list, going offline, or restarting the read invalidates the previous run. State whose tag does not match the current identity is hidden synchronously during render, before effects have a chance to clean it up.

The first page and every later page check the captured session, project, and view identity on both success and failure. A stale failure must not overwrite the new project's error state any more than a stale success may append old rows. The code also avoids issuing a request for a project that is no longer on screen.

This is a useful distinction between cancelling work and refusing to adopt its result. A request may already be in flight and cannot always be cancelled. Correctness therefore depends on checking whether the response still belongs to the current view at the moment it is applied.

## The parser was too trusting as well

The same review tightened timestamp parsing. Date.parse accepts more than the API's canonical wire format, including alternate spellings and values that should not be valid task or assignee timestamps. The client now requires an exact UTC timestamp with millisecond precision and verifies that it represents a real moment.

The regression tests are deliberately constructed around the old failure. They cover loaded data during a project switch, delayed page-two success and failure across projects, closing and reopening the view, and session replacement. Five tests in the closed-list suite fail against the previous hook. Timestamp cases also demonstrate that the previous parser accepted values the new contract rejects.

The correction was pushed as 0fc6b432. GitHub Actions reports the CI workflow for that exact commit completed successfully, and the Vercel status is also successful. The project log records a production-build Chromium check of the poll lifecycle, but explicitly says that a real server round trip and dev-server run were not part of that check.

### Evidence trail

- [P5c original read-side implementation](https://github.com/Mystify7777/Halotask-Pro/commit/e2cb8a6d4be111e8dfe981144a7ffa075f63ea5c)
- [Review fix: project/session/view identity and strict timestamps](https://github.com/Mystify7777/Halotask-Pro/commit/0fc6b4320424e367a07a5b670dada803f9f4b100)
- [Closed-task state and regression tests](https://github.com/Mystify7777/Halotask-Pro/tree/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-client/src/projects)
- [GitHub Actions run for the fix](https://github.com/Mystify7777/Halotask-Pro/actions/runs/48540462819)
- [Project task read-side log](https://github.com/Mystify7777/Halotask-Pro/blob/0fc6b4320424e367a07a5b670dada803f9f4b100/docs/logs.md)

### The lesson

A user ID is not a sufficient cache key for every piece of UI state. Asynchronous results need the identity of the context that requested them. In a multi-project interface, that identity includes the project and the particular view, not just the authenticated account.
