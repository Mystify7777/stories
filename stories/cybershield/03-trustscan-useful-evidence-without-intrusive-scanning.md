# Chapter 3: TrustScan, Useful Evidence Without Intrusive Scanning

TrustScan starts with a URL and aims to produce a report a non-specialist can inspect. Its current pipeline validates and normalizes the target, creates a job, lets a background worker execute bounded passive checks, persists the report, and then exposes status and report retrieval. Status polling is read-only. Users can view authenticated history and a public read-only report.

The signal families are deliberately varied:

- **TLS and certificate state:** transport-security evidence.
- **HTTP security headers:** browser-facing hardening signals.
- **DNS and domain intelligence:** resolution and available registration/infrastructure context.
- **Public reputation:** whether an external reputation source has a listing for the target.

The controller converts raw signal outputs into factor objects and evidence events, then persists a report with the score, verdict, confidence, factors, summary, timing, and scan metadata. The UI has dedicated components for confidence, evidence timeline, headers, reputation, domain details, score ring, and report actions. The architecture is therefore not just a score calculation. It has a data path intended to show the evidence behind that score.

## A lifecycle with a real limitation

The original implementation advanced the job from the status-polling path, so GET did more than read state. That design was replaced by PR [#58](https://github.com/Mystify7777/CyberShield/pull/58): a background worker now owns execution, while GET status retrieval is read-only. A job becomes completed only after its report has been persisted. The worker uses atomic claims, ownership-checked transitions, idempotent report upserts, bounded retries, and startup recovery. The current worker is process-local; a distributed queue remains a separate scaling decision.

```mermaid
flowchart TD
  A[Submit URL] --> B[Validate and normalize]
  B --> C[Create TrustScan job]
  C --> W[Background worker claims job]
  W --> F[Run bounded passive signals]
  F --> G[Build factors and evidence]
  G --> H[Score and confidence]
  H --> I[Persist report idempotently]
  I --> J[Mark job completed]
  D[Client polls read-only status] --> J
  J --> K[Render result, history, share, export]
```Chapter 3: TrustScan, Useful Evidence Without Intrusive Scanning

TrustScan starts with a URL and aims to produce a report a non-specialist can inspect. Its current pipeline validates and normalizes the target, creates a job, lets a background worker execute bounded passive checks, persists the report, and then exposes status and report retrieval. Status polling is read-only. Users can view authenticated history and a public read-only report.

The signal families are deliberately varied:

- **TLS and certificate state:** transport-security evidence.
- **HTTP security headers:** browser-facing hardening signals.
- **DNS and domain intelligence:** resolution and available registration/infrastructure context.
- **Public reputation:** whether an external reputation source has a listing for the target.

The controller converts raw signal outputs into factor objects and evidence events, then persists a report with the score, verdict, confidence, factors, summary, timing, and scan metadata. The UI has dedicated components for confidence, evidence timeline, headers, reputation, domain details, score ring, and report actions. The architecture is therefore not just a score calculation. It has a data path intended to show the evidence behind that score.

## A lifecycle with a real limitation

The original implementation advanced the job from the status-polling path, so GET did more than read state. That design was replaced by PR [#58](https://github.com/Mystify7777/CyberShield/pull/58): a background worker now owns execution, while GET status retrieval is read-only. A job becomes completed only after its report has been persisted. The worker uses atomic claims, ownership-checked transitions, idempotent report upserts, bounded retries, and startup recovery. The current worker is process-local; a distributed queue remains a separate scaling decision.

```mermaid
flowchart TD
  A[Submit URL] --> B[Validate and normalize]
  B --> C[Create TrustScan job]
  C --> D[Client polls status]
  D --> E{Completion path reached?}
  E -- no --> D
  E -- yes --> F[Run passive signals]
  F --> G[Build factors and evidence]
  G --> H[Score and confidence]
  H --> I[Persist report]
  I --> J[Render result, history, share, export]
```

## Safety is part of the pipeline

The policy says prohibited targets must be rejected before execution, scans must be passive, and abuse-sensitive paths must be throttled. These are requirements that should be checked in implementation and release tests. The product spec also calls out malformed URLs, denied targets, slow scans, status accuracy, public report access, and PDF export as QA scenarios.

## Caching and deduplication

The report path reuses signal-cache data without confusing a cache hit with the identity or completion state of a particular job. PR #58 added cache-isolation coverage and unique report persistence by job ID. PR #57 added process-local scan and outbound-operation limits, an aggregate deadline, cancellation, and response-size bounds. These are per-process controls, not distributed coordination across multiple server instances.

**Sources:** [TrustScan architecture](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/docs/engineering/TRUSTSCAN_ARCHITECTURE.md), [policy](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/docs/security/TRUSTSCAN_POLICY.md), [controller](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/server/src/controllers/trustScanController.js), [TrustScan routes](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/server/src/routes/trustScanRoutes.js), [report UI](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/client/src/pages/trustscan/TrustScanReport.jsx), [changelog](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/docs/CHANGELOG.md).
