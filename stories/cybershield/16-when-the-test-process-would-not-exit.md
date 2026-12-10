# Chapter 16: When the Test Process Would Not Exit

A test suite can pass its assertions and still fail as a process. CyberShield's browser-auth coordination introduced a `BroadcastChannel` used to share refresh-session updates across tabs. In the Node-based client test environment, eagerly constructing that channel could leave an open event-loop handle behind. The tests had finished their useful work, but the process did not reliably terminate.

The fix was not to disable the cross-tab behavior. The channel lifecycle was changed to be lazy: create it only when the browser-side coordination path needs it, and provide explicit cleanup. Regression coverage was added for that lifecycle.

The change appears in the work merged through PR [#54](https://github.com/Mystify7777/CyberShield/pull/54); its commit history explicitly includes “make refresh BroadcastChannel lifecycle test-safe” and tests for the lazy lifecycle. The same fix was carried across the related TrustScan branches so the branches did not reintroduce the test-process problem while security work was being developed.

## Why this mattered

The browser API was valid in its intended runtime, but its presence in a Node test process changed process lifetime. This is a runtime-boundary issue, not a reason to abandon cross-tab refresh coordination.

The useful design distinction is between:

- defining a browser capability;
- allocating the capability;
- using it;
- releasing it.

Those are separate lifecycle decisions. Eager allocation at module import time makes unrelated tests pay for a resource they may never use.

## The engineering lesson

Testability is not achieved only by mocking browser APIs. Resource ownership must also be explicit. Long-lived channels, timers, sockets, file handles, and workers should be created near the code that needs them and closed when their owner is done.

The record does not imply that every earlier CI failure had this single cause. It documents the specific open-handle issue addressed by the lazy `BroadcastChannel` change.

**Sources:** [PR #54](https://github.com/Mystify7777/CyberShield/pull/54), [merged commit f552565](https://github.com/Mystify7777/CyberShield/commit/f552565254eb782dbce2e683c8c39893e6980db6).
