# Chapter 19: Polling Should Not Own the Work

TrustScan initially used its status-polling path to do more than report status. A client GET could trigger report-generation work, including external checks and database writes. That coupled a read operation to execution and persistence.

The problem was not merely that polling was inefficient. It made the lifecycle harder to reason about: repeated reads could become repeated work, job state could get ahead of report persistence, and request timing became part of whether a report was produced. A status endpoint should describe the state of work, not secretly own the work itself.

PR [#58](https://github.com/Mystify7777/CyberShield/pull/58) moved TrustScan execution into a background worker and made `GET /api/trustscan/:id` strictly read-only. It added atomic worker claiming, ownership-checked completion and failure, idempotent report upsert, a unique report index on `jobId`, bounded retry/failure state, startup recovery, and separation between reusable signal-cache data and per-job report identity.

The state transition was tightened so a job becomes completed only after its report has been persisted. The worker's claim and lease mechanisms prevent multiple workers from treating the same active job as theirs, while retries and recovery address work interrupted by process restarts.

## Why this is a meaningful architectural change

The lifecycle now has distinct responsibilities:

1. A write request creates a job.
2. A worker claims and executes it.
3. The report is persisted idempotently.
4. The job transitions to completed only after persistence succeeds.
5. GET requests observe state without initiating side effects.

This is more than moving a function into another file. It establishes an execution owner, a persistence boundary, and a truthful meaning for “completed.”

## The trade-off that remains

The worker is in-process, not a Redis-backed distributed queue. That avoids adding infrastructure and operational cost before the project has justified it, but it also means concurrency and recovery guarantees are scoped to the running backend process. Horizontal scaling still requires a shared queue or another distributed coordination mechanism.

TrustScan summaries remain deterministic and local to the backend report path. The separate FastAPI service is not required to produce a completed TrustScan report.

PR #58 merged on December 3, 2026, and closed issue #41. Its tests cover worker claiming, idempotency, read-only polling, unique report persistence, cache isolation, and existing SSRF/redirect regressions.

**Sources:** [PR #58](https://github.com/Mystify7777/CyberShield/pull/58), [merge commit a599a1a](https://github.com/Mystify7777/CyberShield/commit/a599a1a6a23c44d79f9d258b90e2ec5f312169c3).
