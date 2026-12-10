# Measure the query before buying a search engine

**Evidence type:** Implemented benchmark and recorded CI measurements  
**Issue:** [#239](https://github.com/Mystify7777/aquaveda-v2/issues/239)  
**Pull request:** [#285](https://github.com/Mystify7777/aquaveda-v2/pull/285)  
**Merged:** 2026-12-01

## The deployment constraint shaped the search design

AquaVeda's current deployment uses self-managed MongoDB 7 rather than MongoDB Atlas Search. The Learn discovery API therefore uses MongoDB's built-in version-3 text index over Knowledge title and body.

That choice provides token-based full-text matching without an unbounded case-insensitive regular-expression scan over article bodies. It does not promise arbitrary substring matching. Search results use text relevance first, then `updatedAt DESC`, then `_id ASC` for deterministic pagination.

The project added only the indexes justified by the actual query shapes: title/body text search, approved Category/Region pagination, and approved Topic pagination. It deliberately avoided speculative taxonomy and Region-only indexes.

## A benchmark that exercises the real query

Issue #239 required measurable evidence rather than an intuition that the indexes “should be fast.” PR #285 added a deterministic 10,000-document Knowledge fixture and reuses the production filter/sort builders and related-Knowledge pipeline.

The benchmark:

- runs four primary discovery scenarios plus related Knowledge;
- performs three warm-up executions and thirty measured executions per scenario;
- records median and p95 latency separately from `explain("executionStats")` query-plan evidence;
- reports winning-plan stages, indexes, keys/documents examined, returned rows, and blocking sorts;
- writes only to a database whose name ends in `_knowledge_benchmark`;
- runs in CI against MongoDB 7 and uploads a JSON artifact.

The fixture is recreated deterministically, so the benchmark does not depend on hand-prepared local data.

## What the recorded run showed

The recorded CI run used 10,000 documents: 7,000 approved, 1,000 draft, 1,000 pending review, and 1,000 rejected. It included ten active Categories, fourteen Topics, eight Regions, and multi-topic coverage.

| Scenario | Median | p95 | Documents examined | Keys examined |
|---|---:|---:|---:|---:|
| Selective approved + Category + Topic + Region | 1.620 ms | 3.586 ms | 52 | 53 |
| Approved + broad text search | 7.302 ms | 8.460 ms | 4,000 | 2,000 |
| Combined text + all facets | 6.763 ms | 9.154 ms | 4,000 | 2,000 |
| Approved-only pagination | 8.327 ms | 8.992 ms | 20 | 7,000 |

No collection scan was observed in the measured plans. A blocking `SORT` stage did appear for broad text search and approved-only pagination. The benchmark reports that as diagnostic evidence rather than making CI fail on every plan shape that may legitimately vary with MongoDB version and data distribution.

The related-Knowledge aggregation was more expensive: approximately 6,999 documents and 21,555 index keys examined per source in the fixture, with median latency around 38–40 ms and p95 around 42–50 ms.

## The numbers are not an SLO

These measurements establish a reproducible baseline for the current query strategy. They do not establish production latency, real traffic capacity, or a service-level objective.

The project recorded an explicit revisit trigger: reconsider the text-index strategy if broad-search latency or text-index storage/write cost becomes material for production traffic, or if corpus and traffic growth justify Atlas Search operationally. A search-engine migration remains a separate architecture decision.

This is the useful trade-off: measure the current system at a controlled scale, preserve the option to evolve, and do not pay the operational cost of a new search platform before the evidence calls for it.

## Verification boundary

The architecture document records CI run [#46656424960](https://github.com/Mystify7777/aquaveda-v2/actions/runs/46656424960). The measurements below are taken from that recorded artifact/documentation, not freshly reproduced during this story-writing pass.

## Sources

- [PR #285](https://github.com/Mystify7777/aquaveda-v2/pull/285)
- [Issue #239](https://github.com/Mystify7777/aquaveda-v2/issues/239)
- [Knowledge discovery query contract and recorded measurements](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/architecture/knowledge-discovery-query.md)
- [CI benchmark workflow](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/.github/workflows/ci.yml)
