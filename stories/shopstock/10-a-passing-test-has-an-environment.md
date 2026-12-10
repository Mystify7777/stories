# Chapter 10: A Passing Test Has an Environment

ShopStock's development history repeatedly separates a test's existence from its execution, and a local result from a result that can be reproduced in every environment.

The backend integration suite uses **mongodb-memory-server**. On a first run it needs to download a MongoDB binary from **fastdl.mongodb.org**. The repository README explains that dependency and the pretest step that downloads and caches the binary before parallel test files begin.

During development, the sandbox egress proxy blocked that download. The resulting failure was environmental: the sandbox could not obtain the test database binary. It was not evidence that the repository's MongoDB integration tests were broken. The project therefore recorded the limitation and ran the Mongo-dependent suite locally instead of quietly counting unexecuted tests as passing.

At the Phase 5 close, the handoff recorded 285 backend tests passing locally. Earlier phase notes also separated Mongo-independent subsets from integration suites requiring a MongoDB process. Those numbers are historical checkpoints, not claims about the current test count.

## Deterministic tests still need honest labels

A deterministic model or fake can test a specific interleaving without proving the real database behavior. The project notes make this distinction explicit: a test helper existing is not the same as a transaction-capable MongoDB test having executed successfully.

The same discipline applies to browser tests. A passing unit suite cannot establish that fixed chrome behaves correctly at 200% text or that a real mobile virtual keyboard leaves a focused field visible. Those required browser/device checks are recorded separately.

## A small JavaScript test trap

The December 7 Web Locks test change is another useful example. A test passed an explicit **undefined** argument to a function with a default parameter. In JavaScript, explicit undefined activates the default value, so the function used **globalThis.navigator?.locks** rather than the intended fallback path. The correction was to stub the test environment's navigator, not to change production behavior.

The test was wrong about the environment it had constructed. Fixing production code to accommodate that mistaken assumption would have been the wrong response.

## Verification is a claim with scope

ShopStock's root verification command runs frontend tests, backend tests, production-build checks, and a diff whitespace check. The README also explains which stage requires the MongoDB binary. This makes the verification contract visible, but a script is not proof that it passed on a particular commit.

A defensible verification statement needs at least:
- the commit being tested;
- the exact command;
- the environment;
- the executed result;
- tests or checks that were skipped and why.

That is less glamorous than a single green badge, but much more useful when diagnosing a release.

## Evidence trail

- [ShopStock README: verification commands and MongoDB binary dependency](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/README.md)
- [Phase 5 handoff: local backend verification and sandbox limitation](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)
- [Web Locks test-environment correction](https://github.com/Mystify7777/shopstock/commit/0609242701cbbadf70cc7e71d850bda690e3daee)
- [Phase 7 browser verification notes](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)

## What was not done in this review

No tests, builds, browsers, or deployed environments were run while preparing this book. The chapters summarize repository evidence and recorded verification reports; they do not certify the current deployment or current branch state.
