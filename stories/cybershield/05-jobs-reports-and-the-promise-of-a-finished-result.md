# Chapter 5: Jobs, Reports, and the Promise of a Finished Result

TrustScan separates a job record from a completed report artifact. A submitted URL creates work; a worker executes it; a persisted report records the result. The API exposes job status, authenticated history, and a public read-only report path. Those operations have different responsibilities and access rules.

## The original lifecycle mixed reads with execution

The first asynchronous-looking implementation advanced work through status polling. A GET request could trigger mock report generation, external checks, and database writes. This made polling a side-effecting operation. It also weakened the meaning of job state: a job could be marked completed before its report had been durably created.

The flaw was architectural, not merely a slow endpoint. A GET should observe state. It should not become the owner of work because a browser happens to ask for an update.

## The worker-based lifecycle

PR [#58](https://github.com/Mystify7777/CyberShield/pull/58), merged on December 3, 2026, moved execution into a background worker and made `GET /api/trustscan/:id` read-only. The worker atomically claims a queued job, performs the scan, builds the report, persists it idempotently, and only then marks the job completed. Ownership checks, lease/heartbeat handling, bounded retries, startup recovery, and a unique report index on `jobId` strengthen the lifecycle against duplicate execution and interrupted work.

The intended sequence is now explicit:

1. A write request validates the URL and creates a queued job.
2. A worker claims the job.
3. Bounded passive checks gather evidence.
4. The report is persisted with an idempotent job identity.
5. The job becomes completed only after persistence succeeds.
6. GET requests observe the job and report without starting work.

The process-local worker is a deliberate intermediate design. It avoids introducing a separate queue service before the operational need is established, but it does not provide distributed coordination across multiple backend replicas. Redis-backed queueing remains a possible future evolution, not a feature to claim as deployed.

## PDF export is a separate presentation boundary

The client PDF helper dynamically imports `html2canvas` and `jsPDF`, captures the report DOM as an image, and embeds that image into a PDF. This is an image-based export, not a structured document with selectable text. Layout, cross-origin assets, long-page sizing, and browser rendering can affect the output. Source code proves an export path exists; only an end-to-end browser check proves that a particular deployed report exports correctly.

## What “completed” must mean

The lifecycle work establishes an important invariant: a completed job has a persisted report. It does not establish that every external provider is always available or that every report has complete evidence. Timeouts remain unavailable evidence, and the scoring layer must preserve that uncertainty.

**Sources:** [PR #58](https://github.com/Mystify7777/CyberShield/pull/58), [merge commit a599a1a](https://github.com/Mystify7777/CyberShield/commit/a599a1a6a23c44d79f9d258b90e2ec5f312169c3), [PR #57](https://github.com/Mystify7777/CyberShield/pull/57), [PDF helper](https://github.com/Mystify7777/CyberShield/blob/main/client/src/utils/trustscanPdf.js), [Chapter 19: Polling should not own the work](19-polling-should-not-own-the-work.md).
