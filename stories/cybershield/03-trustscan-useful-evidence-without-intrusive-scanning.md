# Chapter 3: TrustScan, Useful Evidence Without Intrusive Scanning

TrustScan starts with a URL and aims to produce a report a non-specialist can inspect. Its current pipeline validates and normalizes the target, creates a job, lets a background worker execute bounded passive checks, persists the report, and then exposes status and report retrieval. Status polling is read-only. Users can view authenticated history and a public read-only report.

The signal families are deliberately varied:

- **TLS and certificate state:** transport-security evidence.
- **HTTP security headers:** browser-facing hardening signals.
- **DNS and domain intelligence:** resolution and available registration/infrastructure context.
- **Public reputation:** whether an external reputation source has a listing for the target.

The execution layer converts raw signal outputs into factor objects and evidence events, then persists a report with score, verdict, confidence, factors, summary, timing, and scan metadata. The UI has dedicated components for confidence, evidence timeline, headers, reputation, domain details, score ring, and report actions. The architecture is therefore not just a score calculation. It has a data path intended to show the evidence behind that score.

## A lifecycle that changed after the first implementation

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
```

## Safety is part of the pipeline

TrustScan is passive analysis, not an active vulnerability scanner. The target policy rejects prohibited destinations before execution. PR #56 added address-range checks, mixed public/private DNS rejection, connection pinning, redirect revalidation, and a redirect cap. PR #57 added aggregate deadlines, concurrency limits, cancellation, and response-size bounds. These controls constrain both destination and resource use; neither syntax validation nor a single per-request timeout is sufficient by itself.

## Caching and deduplication

The report path reuses signal-cache data without confusing a cache hit with the identity or completion state of a particular job. PR #58 added cache-isolation coverage and unique report persistence by job ID. PR #57 added process-local scan and outbound-operation limits. These are per-process controls, not distributed coordination across multiple server instances.

**Sources:** [TrustScan architecture](https://github.com/Mystify7777/CyberShield/blob/main/docs/engineering/TRUSTSCAN_ARCHITECTURE.md), [policy](https://github.com/Mystify7777/CyberShield/blob/main/docs/security/TRUSTSCAN_POLICY.md), [PR #56](https://github.com/Mystify7777/CyberShield/pull/56), [PR #57](https://github.com/Mystify7777/CyberShield/pull/57), [PR #58](https://github.com/Mystify7777/CyberShield/pull/58), [report UI](https://github.com/Mystify7777/CyberShield/blob/main/client/src/pages/trustscan/TrustScanReport.jsx).
