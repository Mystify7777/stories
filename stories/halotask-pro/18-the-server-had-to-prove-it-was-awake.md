# Chapter 18: The Server Had to Prove It Was Awake

A sleeping backend creates an awkward first impression. The browser sends a request, the host may be waking from inactivity, and the user sees a spinner or an error without knowing whether to wait, retry, or assume the application is broken. HaloTask Pro first treated this as a visual problem. Its later design treated it as a readiness and access problem.

The original cold-start overlay appeared after a short delay and closed when the request settled. A review found that “settled” was not the same as “succeeded”: a failed request could make the overlay behave as though the server were ready. A separate animation race could also overwrite a manual dismissal. The fix made success and failure explicit and added a keyboard-accessible close control.

## Readiness is not a timer

Issue #12 extended the warm-up experience to sign-in and registration, where no authenticated session exists yet. The server gained a public health endpoint that reports only whether the application and database are ready. The client probes it without credentials and without using the authenticated API client. A warm-up appears only when the first probe is slow or unhealthy; readiness is granted only by the exact successful status and response body.

The client distinguishes a slow cold start from an unhealthy backend. If no healthy response arrives within the bounded wait, the user gets a timeout state. Consecutive unavailable responses produce a separate unhealthy state. The form remains available with a Check again action; the warm-up does not submit credentials or actions on the user's behalf.

There is an important operational limitation: the server connects to MongoDB before it starts listening. A sleeping host therefore cannot answer the health endpoint while it is waking. The endpoint can report that a running server has lost its database, but it cannot expose internal startup progress before the listener exists. The logs document that a failed wait can take roughly 90 to 102 seconds, depending on probe timing. That is a real bound, not a promise that the host will wake within that time.

## One launch decision, not competing probes

Issue #49 consolidated readiness into one LaunchProvider and one shared probe. Routing, protected content, sign-in, registration, and the waiting room use the same launch decision. A trusted existing session can continue into the application while the server is down and is told that local work remains available. An unverified session receives a waiting room with a reason, automatic re-checks, Check now, and sign-out. Anonymous visitors stay in the sign-in flow and see the pre-authentication warm-up when needed.

The Task Tapper game also had to stop pretending that every slow request required an interruption. It had opened automatically after a timer, including when the server was healthy but a queue was slow, and could reopen after a recovery reload. The final behavior opens the game only after the user chooses Play while you wait. A real recovery closes it; a closed game does not reopen itself.

The progression is instructive: a loading animation became an explicit readiness signal, then a shared launch decision, then separate access behavior for trusted sessions and visitors. The interface now communicates what the system has actually established instead of treating elapsed time as evidence.

### Evidence trail

- [Original pre-authentication readiness implementation](https://github.com/Mystify7777/Halotask-Pro/commit/23531a9ffe0981f174527550dbde9cd8e3686cc3)
- [Launch provider and readiness evolution](https://github.com/Mystify7777/Halotask-Pro/commit/7ce4eecdfda087267b34c3c4d5814f1515ef39ae)
- [Waiting-room and launch routing](https://github.com/Mystify7777/Halotask-Pro/commit/18c372c5f209a4eccacda73d39ad06fd89c8f25d)
- [Calm copy and accessibility follow-up](https://github.com/Mystify7777/Halotask-Pro/commit/1f8677336e1b5f5079e786961c7568ef9d40fa51)
- [Health endpoint](https://github.com/Mystify7777/Halotask-Pro/blob/23531a9ffe0981f174527550dbde9cd8e3686cc3/halotasks-server/src/routes/health.routes.ts) · [Readiness hook](https://github.com/Mystify7777/Halotask-Pro/blob/23531a9ffe0981f174527550dbde9cd8e3686cc3/halotasks-client/src/hooks/useBackendReadiness.ts)
- [Launch provider](https://github.com/Mystify7777/Halotask-Pro/blob/7ce4eecdfda087267b34c3c4d5814f1515ef39ae/halotasks-client/src/launch/LaunchProvider.tsx) · [Warm-up component](https://github.com/Mystify7777/Halotask-Pro/blob/1f8677336e1b5f5079e786961c7568ef9d40fa51/halotasks-client/src/components/BackendWarmup.tsx)
- [Recorded cold-start constraints](https://github.com/Mystify7777/Halotask-Pro/blob/0fc6b4320424e367a07a5b670dada803f9f4b100/docs/logs.md)

### What this does not prove

The readiness contract is covered by tests and browser checks recorded in the project log. The log explicitly says the sleeping Render host was not exercised as part of the local implementation work. A deterministic health endpoint test cannot prove the latency or availability of an external hosting platform.
