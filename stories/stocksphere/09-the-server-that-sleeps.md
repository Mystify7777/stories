# Chapter 9: The Server That Sleeps

The StockSphere login screen warns that the first request can take 30 to 60 seconds while a free-tier backend wakes up. How should a sign-in screen behave while it waits? The client checks the server, shows a status message and lets the visitor submit the form even if that check takes too long.

This is the first of the four cold-start designs compared in [the cold-start comparison](../cold-start-handling-comparison.md), which calls StockSphere's the simplest baseline. This chapter covers what that baseline does and what it was built on.

## The deployment it answers to

The engineering log's deployment entry on 2026-04-13 records the shape: a backend Dockerfile "for container deployment on Render", a frontend with an environment-driven API address, and a deploy order "locked: backend first, frontend second". It notes that the Render runtime "required Docker path for reliable Java deployment in this setup", and the audit lists both services as live. The Dockerfile is two stages: Maven and a JDK build the jar, skipping tests, and a smaller JRE image runs it on the port the platform provides.

The skipped tests matter for later: the image build never runs them. Chapter 10 covers where they do run.

## The probe

`GET /api/health` is public and does almost nothing: it returns an OK wrapper with the text "Backend is running". It does not touch the database, so a successful probe means the web process is up, not that the database connection is. Spring's actuator health endpoint is also exposed and public, and this chapter did not inspect what it reports.

On the login and register page, the frontend calls the probe on load, aborting after eight seconds. The page shows a status line: "Waking server...", then "Server ready" or "Backend waking up (free hosting). First request may take ~30 seconds." A retry control repeats the probe, and if the server is still not ready ten seconds in, a longer-wait hint appears.

## Submitting while asleep

If a visitor submits the form while the server is not known to be ready, the handler shows an information toast saying the first request may take 30 to 60 seconds, runs the probe again, and then **continues to sign in or register regardless of the probe's outcome**. The probe is a courtesy, not a gate. The login request then goes out through the shared request helper, which sets no timeout, so a slow start is waited out by the browser instead of failing at eight seconds.

That design has an honest limit. The eight-second probe can fail on a server that is, in fact, about to answer, so the page can say "waking" about a server that is ready by the time the user reads it. It also cannot tell the difference between a sleeping server and a broken one. The comparison document makes the same point from the other direction: later projects in the portfolio warm the backend earlier and track more states.

## What stayed simple

The client offers a status line and a retry button. The audit describes this as “status + retry + delayed hint”. The reviewed client contains no scheduled keep-alive requests.

## The database moved

The July 28 commit describes a change to the datasource configuration for Aiven MySQL with SSL. It removes the connection URL's localhost defaults (Chapter 8). The repository alone cannot establish which database the deployment uses.

## Evidence trail

- [App.jsx: probe, status line, hint, submit path](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/src/App.jsx)
- [HealthController](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/common/controller/HealthController.java) and the [actuator exposure in application.yml](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/resources/application.yml)
- [Backend Dockerfile](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/Dockerfile)
- [Engineering log: deployment prep, 2026-04-13](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/logs.md)
- [Cold-start comparison across four projects](../cold-start-handling-comparison.md)
- [Commit: health check and shop creation](https://github.com/Mystify7777/StockSphere/commit/7ac753fd64671f1439d0414c275bac8c0c803e92)
- [Commit: Dockerfile](https://github.com/Mystify7777/StockSphere/commit/e1692b35f5aed13569d0dfc9fad014b0e6d88a98)

## What was not done in this review

Neither live address was requested, so nothing here says whether the services are running, how long a cold start takes today, or whether the current hosting still sleeps. The 30 to 60 second figure is the interface's own text, not a measurement.
