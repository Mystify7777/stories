# Chapter 13: The Backend Learned to Cold-Start

ShopStock's backend began with the lifecycle of a conventional Express server: load configuration, connect to MongoDB, then listen on a port. Deploying that same lifecycle to a serverless host would be the wrong abstraction.

A serverless function has no application-owned port to listen on. Instances may be created on demand, reused for a while, and then discarded. A process-wide startup failure is not the same thing as a request-time failure, and calling process.exit from a function would terminate the instance handling the request.

The November serverless migration kept the Express application and its routes, but changed how the application is constructed and how the database connection is acquired.

## Reuse the application, change the lifecycle

The serverless adapter builds the same createApp application lazily on the first request. It reads configuration through readConfig, which throws a sanitized error rather than exiting the process. The MongoDB connection is opened on demand and reused while the instance remains alive.

Concurrent requests share one connection attempt. If it fails, the attempt is cleared so a later request can try again. If a connection drops, a later request can reopen it. The adapter waits for the database before forwarding ordinary requests, while a CORS preflight does not need to wait for MongoDB.

The connection pool is deliberately small because every serverless instance can own a pool. A large per-instance pool multiplied across many instances could exhaust the database's connection limit.

## Keep the same API contract

The adapter does not create a second set of routes or duplicate authentication logic. It forwards requests to the same Express app, preserving route behavior, auth, rate limiting, and error response shapes.

The tests inject the connection function and connection-state check, then exercise the real app without a database. They verify lazy initialization, one shared connection attempt for concurrent requests, reuse, reconnection, retry after a failed attempt, sanitized failures, and the fact that the process is never exited.

This is a meaningful test seam: the lifecycle boundary is replaceable, while the application behavior under test remains real.

## The trade-off that did not disappear

The serverless adapter also documents a limitation: the auth rate limiter stores counters in memory. Each function instance therefore counts requests independently. That is not equivalent to a shared rate limit across all instances.

This is exactly the kind of consequence that can disappear in a deployment checklist if the migration is described only as "Express now runs on Vercel." The hosting model changes the meaning of in-memory state.

The migration is therefore an operational evolution, not a claim that serverless hosting is behaviorally identical to a single long-running process.

## Evidence trail

- [Serverless migration commit](https://github.com/Mystify7777/shopstock/commit/4791aeee123d08287f41003c6df61833669e6755)
- [Serverless adapter](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/backend/src/serverless.js)
- [Serverless lifecycle tests](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/backend/tests/serverless.test.js)
- [MongoDB connection configuration](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/backend/src/config/db.js)
- [Deployment documentation](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/DEPLOYMENT.md)

## What remains true

The adapter reuses the same application logic, but the deployment still depends on MongoDB availability and correct host configuration. The in-memory rate limiter remains per instance. The tests exercise the adapter with injected dependencies; they do not prove production cold-start latency or behavior under a real Vercel scaling event.
