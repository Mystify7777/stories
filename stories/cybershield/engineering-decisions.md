# Engineering Decisions and Evidence Timeline

This page records selected engineering directions and verified changes through CyberShield main at [revision `a599a1a6a23c44d79f9d258b90e2ec5f312169c3`](https://github.com/Mystify7777/CyberShield/commit/a599a1a6a23c44d79f9d258b90e2ec5f312169c3). It is not a complete commit-by-commit history. Older chapter links remain pinned to the earlier source revision where they describe the original review; newer changes are linked to their merged PRs and commits.

## Product and architecture direction

- **Multiple trust workflows:** reporting/moderation, AI text classification, and TrustScan are part of one platform, but have different inputs, risk boundaries, and evidence requirements.
- **Separate AI runtime:** the Express API calls a FastAPI prediction service through `AI_SERVICE_URL`. This gives deployment independence but makes runtime configuration and connectivity part of the product's correctness.
- **Passive-only URL analysis:** the TrustScan policy restricts checks to passive signals and explicitly excludes intrusive scanning and exploit attempts.
- **Evidence-backed scoring:** factors, confidence caps, a verdict, and a generated summary accompany the score. The goal is to reduce false certainty, not eliminate uncertainty.
- **Job/report separation:** job state and completed report artifacts use separate persistence models and distinct routes for authenticated history and public read-only sharing.
- **Background execution:** PR #58 moved TrustScan execution into a process-local worker and made GET status polling read-only. Atomic claims, idempotent report persistence, retries, and startup recovery are implemented. A Redis-backed distributed queue remains future work.
- **Client-side PDF export:** report DOM is captured into an image and embedded in a PDF. It is an implemented export path, but browser rendering needs end-to-end checks.

## Security and reliability themes recorded in the changelog

The active changelog records work on server-side game-answer validation, upload validation and generated filenames, URL validation and private-target rejection, refresh-cookie authentication, OTP hardening, generic 5xx errors, report encryption, rate limits, pagination caps, database indexes, and atomic reward updates. These entries guide where source and tests should be inspected; they are not a replacement for that inspection.

## Selected implementation references

- [Active changelog](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/docs/CHANGELOG.md)
- [System design](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/docs/engineering/SYSTEM_DESIGN.md)
- [TrustScan architecture](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/docs/engineering/TRUSTSCAN_ARCHITECTURE.md)
- [TrustScan policy](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/docs/security/TRUSTSCAN_POLICY.md)
- [TrustScan scoring implementation](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/server/src/services/trustscan/scoringService.js)
- [TrustScan route tests](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/server/tests/routes/trustscan.routes.test.js)
- [AI adapter](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/server/src/services/aiService.js)
- [PDF export helper](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/client/src/utils/trustscanPdf.js)

## Verified evolution through December 2026

| Date | Change | Why it matters |
|---|---|---|
| 2026-07-17 | [Invisible password-recovery request button fixed](https://github.com/Mystify7777/CyberShield/commit/09822cabab7111e1f24f6e9bf704f6f83a66151b) | A missing primary CSS class made an existing recovery action effectively undiscoverable. |
| 2026-11-27 | [AI traffic routed through the backend](https://github.com/Mystify7777/CyberShield/pull/42) | Removed a browser-side localhost fallback and kept the internal FastAPI URL server-side. |
| 2026-11-28 | [Uploaded assets restored to same-origin delivery](https://github.com/Mystify7777/CyberShield/pull/48) | Separated asset paths from the API base path. |
| 2026-11-29 | [Production API configuration fails fast](https://github.com/Mystify7777/CyberShield/pull/51) | Avoids silently shipping a production client pointed at localhost. |
| 2026-11-29 | [Authentication lifecycle and OTP handling hardened](https://github.com/Mystify7777/CyberShield/pull/53) | In-memory access token, refresh-cookie restoration/rotation, dedicated OTP secret, and no plaintext OTP fallback. |
| 2026-11-30 to 2026-12-02 | [Client diagnostics hardened](https://github.com/Mystify7777/CyberShield/pull/54) | Added bounded intake, redaction, identity derivation, retention, safe search/export, and lazy BroadcastChannel lifecycle tests. |
| 2026-12-02 | [Public TrustScan report exposure minimized](https://github.com/Mystify7777/CyberShield/pull/55) | Added an allowlisted public DTO and owner-controlled visibility. |
| 2026-12-02 | [TrustScan target validation hardened](https://github.com/Mystify7777/CyberShield/pull/56) | Added SSRF destination policy, DNS pinning, and redirect revalidation. |
| 2026-12-03 | [TrustScan outbound execution bounded](https://github.com/Mystify7777/CyberShield/pull/57) | Added process-local concurrency, aggregate deadlines, cancellation, and response-size limits. |
| 2026-12-03 | [TrustScan lifecycle moved to a background worker](https://github.com/Mystify7777/CyberShield/pull/58) | GET became read-only and completion now follows persisted report creation. |

PR [#59](https://github.com/Mystify7777/CyberShield/pull/59), the post-deployment smoke suite, is open in the source repository at the time of this review. It requires a dedicated smoke account and stable uploaded-asset fixtures before authenticated production execution can be considered configured. It is not recorded here as merged or fully verified.

## Evidence gaps

The source documents call out retries, timeouts, and future distributed queue infrastructure. The process-local worker and its recovery behavior are implemented in current main; Redis-backed fleet-wide coordination is not. Production health, live AI integration, real external-signal behavior, end-to-end report completion, and PDF quality were not tested during this documentation pass.

## Changelog freshness

The repository contains more than one historical log artifact. The root `.logs` JSON snapshot still reports `lastUpdated: 2026-05-22` and is not a reliable chronology for the later work. `docs/CHANGELOG.md` identifies itself as the canonical development changelog and includes later Day 61 notes, but it does not capture the full November–December PR sequence. This book therefore supplements the changelog with merged PRs and commit history rather than treating either older log as complete. The legacy timeline in `docs/archive/logs_legacy.md` is useful historical context, not current implementation status.


## The wider platform is part of the engineering story

The reviewed source is not only a scanner. Its additional systems establish separate trust boundaries and deserve independent treatment:

- **Incident reporting:** structured taxonomy, anonymous and sensitive reports, encrypted sensitive descriptions, evidence upload, public-safe projections, moderation states, and non-transactional side effects.
- **Identity and sessions:** OTP verification and recovery flows, short-lived access tokens, refresh cookies and rotation, logout, role checks, and suspension state.
- **AI-assisted triage:** a separately deployed FastAPI keyword heuristic called through a configured backend URL. Its fixed confidence values and deployment dependency are part of the story, not marketing footnotes.
- **Community and awareness:** article approval, forum posts/replies, video submissions, meme voting, and admin moderation. These workflows need both content governance and ordinary application security.
- **Gamification:** XP, levels, streaks, coins, badges, server-side game-answer validation, cooldowns, and reward update semantics.
- **Administration and observability:** role hierarchy, report/user/content management, persistent counters, health/version/uptime endpoints, and client-error ingestion.
- **Cross-cutting operations:** upload validation, error masking, rate limits, database indexes, bounded pagination, environment validation, frontend request ordering, and independent service deployment.

These features should not be forced into one chapter called “miscellaneous.” They have different invariants and failure modes. The chapters explain each workflow and then connect them through shared concerns such as authorization, side effects, privacy, observability, and release verification.

The same evidence rule applies across the book: the canonical changelog records selected development changes, but a claim about current behavior should be checked against the implementation at the pinned source revision. Historical smoke reports are historical; distributed infrastructure remains planned; tests not executed during this documentation pass are not described as reproduced.
