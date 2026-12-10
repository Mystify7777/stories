# Chapter 2: A Platform Split Across Service Boundaries

CyberShield uses a React and Vite client, an Express API, MongoDB persistence, and a separate FastAPI service for text classification. The API also owns authentication, authorization, reporting, moderation, policy enforcement, and TrustScan orchestration.

This split gives the AI component an independent runtime and deployment boundary. It also creates an ordinary but unforgiving distributed-systems problem: the frontend, API, and AI service must agree on where the next request goes, what contract it speaks, and what happens when a dependency is unavailable.

## Request path

The frontend is expected to call the backend through a configured API base URL. The backend AI adapter posts text to `AI_SERVICE_URL` plus `/api/predict`. The FastAPI application mounts its prediction router under `/api`, so the service route is `POST /api/predict`.

```mermaid
sequenceDiagram
  participant Browser
  participant API as Express API
  participant AI as FastAPI
  Browser->>API: POST /api/ai/predict
  API->>AI: POST {AI_SERVICE_URL}/api/predict
  AI-->>API: label and confidence
  API-->>Browser: normalized API response
```

The adapter catches downstream request errors and returns a generic “AI service failed” error. This keeps the caller from depending on the raw Axios error, but the actual service address still has to be correct. Environment-based configuration is only useful when deployment configuration matches the service topology.

## The deployment seam

The deployment guide describes separate Vercel and Render services and requires the frontend to point at the intended backend, the backend to reach the AI service, and health checks and smoke tests to run after deployment. Those are release checks, not evidence that they have been completed for every current deployment.

This was not only a hypothetical configuration concern. The production client lacked `VITE_AI_SERVICE_URL`, fell back to `http://localhost:8000`, and attempted to warm that address from the browser. PR [#42](https://github.com/Mystify7777/CyberShield/pull/42) removed the browser-side AI URL and warm-up request, routing AI traffic through the Express API while keeping `AI_SERVICE_URL` server-side. A later issue showed that the API base path also could not be reused as the uploaded-asset origin; PR [#48](https://github.com/Mystify7777/CyberShield/pull/48) restored same-origin asset delivery. These are separate URL contracts, not one generic base URL.

## The worker moved from proposal to implementation

The original source review correctly described TrustScan's dedicated worker as planned. That statement became stale after PR [#58](https://github.com/Mystify7777/CyberShield/pull/58), merged December 3, 2026. The current main branch runs TrustScan work in a process-local background worker and makes status GET read-only. Atomic claims, idempotent report persistence, bounded retries, and startup recovery are implemented. A Redis-backed distributed queue and cross-process coordination remain future work. Historical statements about polling-triggered execution should be read as describing the earlier implementation, not current behavior.

**Sources:** [System design](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/docs/engineering/SYSTEM_DESIGN.md), [deployment guide](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/docs/ops/DEPLOYMENT.md), [AI adapter](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/server/src/services/aiService.js), [FastAPI route](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/ai-service/app/routes/predict.py), [TrustScan controller](https://github.com/Mystify7777/CyberShield/blob/740a612024491ecfb0df19f869a02be68d2f55b7/server/src/controllers/trustScanController.js).
