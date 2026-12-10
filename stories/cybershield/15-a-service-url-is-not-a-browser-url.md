# Chapter 15: A Service URL Is Not Necessarily a Browser URL

CyberShield's production deployment exposed a recurring distributed-systems mistake: treating every service address as if it were meaningful from every runtime.

The application has a browser client, an Express backend, and a separately deployed FastAPI service. Those components do not share a localhost namespace. A URL that works from one process may point somewhere entirely different when used by another.

## The AI request took the wrong path

The production Vercel build did not have `VITE_AI_SERVICE_URL`, so the browser-side helper fell back to `http://localhost:8000`. The app shell attempted to warm that address on page load, producing a visible connection-refused error. The AI page itself already used the correct architecture: browser → `/api/ai/predict` → Express → FastAPI.

PR [#42](https://github.com/Mystify7777/CyberShield/pull/42) removed the browser-side AI service URL and warm-up call. AI traffic was kept behind the backend proxy, while the Render backend received its own server-side `AI_SERVICE_URL`. The frontend's `VITE_API_URL` was set to the same-origin `/api` path.

This was an important boundary correction: browser code should call the public application API, not discover or directly address an internal service.

## The uploaded-file URL was a different boundary error

A later production issue affected uploaded images and report evidence. The frontend API base was configured as `/api`, but uploaded files were served by Express under `/uploads`. Reusing the API base as the asset origin produced paths such as `/api/uploads/...`, which did not match the backend's static-file route.

PR [#48](https://github.com/Mystify7777/CyberShield/pull/48) restored same-origin asset delivery through the frontend origin and its Vercel rewrite. It added regression coverage for asset URL construction. The fix treated API routing and asset routing as related but distinct contracts.

## The broader lesson

A deployment URL needs an owner and a caller:

- Browser-facing API paths should resolve from the browser's public origin.
- Internal service URLs belong in the server runtime that calls those services.
- Static asset paths need to match the route that actually serves the files.
- A successful build proves neither that the URL points to the right service nor that the route exists in production.

The later production configuration hardening in PR [#51](https://github.com/Mystify7777/CyberShield/pull/51) made a missing production `VITE_API_URL` fail clearly instead of silently falling back to localhost. That is preferable to a plausible-looking configuration that sends real users to their own machines.

**Engineering lesson:** configuration variables are part of the system's API. Name and validate them according to the runtime that consumes them; do not collapse browser origins, backend service addresses, API prefixes, and asset paths into one generic “base URL.”

**Sources:** [PR #42: route production AI traffic through backend](https://github.com/Mystify7777/CyberShield/pull/42), [PR #48: restore same-origin uploaded asset delivery](https://github.com/Mystify7777/CyberShield/pull/48), [PR #51: fail fast on missing production API configuration](https://github.com/Mystify7777/CyberShield/pull/51).
