# Chapter 10: One Test Class and a Self-Assessment

StockSphere is unusual among the portfolio's projects in how openly it grades itself, and the grades are a useful lens on the evidence. This chapter sets what the repository says about its quality beside what the repository can show, and ends with the plain statement of what was and was not run to write this book.

## The self-assessment

On 2026-04-13 the author committed a full-scan audit alongside the production-safety validator. It lists verified changes, risks sorted into critical, high and medium, an improvement agenda in four phases, and a scorecard from one to ten: core feature completeness 8.5, authentication and session experience 8.5, onboarding 8.0, deployment readiness 7.5, production safety defaults 6.5, observability 5.5, operational runbooks 4.0, and **automated testing 3.0**, for an overall 7.1. Its own interpretation is that the project has a "real product trajectory, not yet reliably production-mature until testing and operations are upgraded."

The grades are the author's judgment, not independent evidence, and they were written on the day of the audit. They are still a better guide than most README claims, because the lowest grades go where the code is thinnest.

## What testing exists

The backend has one test class, `StockTransferServiceTest`, with five tests (Chapter 6). It arrived in the same commit as the feature it tests. The test configuration uses an in-memory H2 database in MySQL compatibility mode and the `create-drop` schema mode. The frontend has no test files and no test script: its package scripts are `dev`, `build`, `lint`, and `preview`.

The audit's own high-severity list says "No backend automated tests yet" and asks for integration tests for auth, shops, and products first. That line is stale in the same file that was edited in the commit adding the transfer test; the transfer test exists and the line says none do. The audit's intent still stands: no test in the reviewed revision exercises registration, login, shop CRUD, product CRUD, the dashboard, or the stock-movement reads. The tenant-isolation pattern of Chapter 2 is tested at exactly one boundary.

## What the pipeline runs

The CI workflow, added on 2026-04-13, is a single job with ordered steps. It sets up Java 17 and runs the Maven test phase, then packages the jar with tests skipped. It then sets up Node 22, installs the frontend dependencies from the lock file, and builds. It does not run the linter; the frontend has no tests to run. The Dockerfile skips tests during the image build (Chapter 9). The workflow does not establish whether a deployment waits for CI to pass.

## The audit's open items

Several findings in the audit have no resolution recorded in the reviewed revision. The two critical items, schema updates and placeholder secrets as defaults, are mitigated by the validator only in production mode (Chapter 8). The high-severity item "mvn spring-boot:run exits non-zero while package succeeds" is recorded as a symptom seen repeatedly, with the action "capture and document root-cause startup logs"; the repository holds no root-cause note. That does not mean it persists. It means the book cannot say.

## How the project taught its author to label evidence

The pattern across the repository is a developer who writes down both what was done and what was not. The log's entries have separate lists for completed work, work in progress, issues, decisions, and next steps. It labels the first real entry "Executed", which is what lets a reader skip the template entries before it (Chapter 1). Where the repository falls short is in keeping the documents current: the audit's test line, the README's transfer line, and the log's Tailwind decision each describe a state the code left behind.

## What this book ran

For the record, and in the discipline the other books in this collection use:

- **Read:** the backend source, the five tests and their configuration, the frontend source, the CI workflow, the Dockerfile, the documentation set, and the full commit history (32 commits between 2026-04-12 and 2026-08-08, 27 of them in the first two days).
- **Not run:** the tests, the Maven build, the frontend build, any request against a server, and any browser. The GitHub Actions results for the reviewed commit were not retrieved, so whether the tests pass in CI is unknown to this review.
- **Not requested:** the two live deployments.

A claim in this book about behavior is therefore a claim about the code. The few places that predict runtime behavior say so.

## Evidence trail

- [Full-scan audit and scorecard](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/fullscan.md)
- [StockTransferServiceTest](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/test/java/com/stocksphere/stocktransfer/service/StockTransferServiceTest.java) and [test configuration](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/test/resources/application-test.yml)
- [CI workflow](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/.github/workflows/ci.yml) and [frontend package.json](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/package.json)
- [Backend Dockerfile](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/Dockerfile)
- [Commit: CI workflow](https://github.com/Mystify7777/StockSphere/commit/12f5442bf499846b5863f6e8289a89e18e2c6fb8)
- [Commit: audit, validator, and configuration](https://github.com/Mystify7777/StockSphere/commit/7ec45ac1dc8a5f61028390ff8ed4ab460fa3c67d)
