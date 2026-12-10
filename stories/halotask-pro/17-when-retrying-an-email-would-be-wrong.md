# Chapter 17: When Retrying an Email Would Be Wrong

A reminder service normally tries to deliver a message and retries when something fails. That sounds harmless until the provider accepts the email but the application loses the response. The application now has an ambiguous outcome: it cannot tell whether the message was delivered. Retrying may send a duplicate. Not retrying may leave the user without a reminder.

Issue #29 added server-side email reminders and a daily digest, but the central design decision was not the SMTP integration. It was how to behave when delivery cannot be known.

## Claim before sending

An external cron calls an authenticated POST endpoint. The server runs a pure reminder engine, applies user preferences and quiet hours, enforces a per-user daily cap, claims a durable EmailDelivery ledger record, sends through the configured email service, and settles the claim. The same reminder rules are represented on the client and server with parity tests. Email delivery is kept away from task CRUD: the reminder engine and delivery path do not mutate task records.

The ledger makes claims durable across server instances. The daily cap is checked against that durable ledger after a claim, not merely against an in-memory count. If the cap has been reached, the claim is released without sending. This avoids two server instances independently believing they are below the limit.

The delivery policy is at-most-once after an ambiguous outcome. A fallback provider is used only when the first provider definitely failed before acceptance. If the result is ambiguous, or a delivery lease expires without a known outcome, the record is marked unknown and is not sent again. This may lose a reminder that was never actually delivered, but avoids knowingly duplicating a message that may already have reached the user's inbox.

That is not exactly-once delivery. No application-side ledger can prove what an external mail provider did after a connection disappears. The implementation chooses the failure mode it considers less harmful and documents the guarantee and the non-guarantee.

## Preferences and time

The feature is opt-in. Users can enable start-time, due-soon, overdue, work-session reminders, and a daily digest. Preferences and quiet hours are server-side. The account timezone is the default, with an explicit email timezone override. Logs contain masked recipients and short diagnostic codes rather than full addresses or provider payloads.

The provider configuration is operationally significant. The cron secret is required and the endpoint returns not found when it is absent. The cron can be replayed safely because the durable ledger owns the claim state. The reminder engine itself is pure, making schedule decisions testable without a network call.

## Evidence has a boundary

The project log records server and client test suites, typechecks, builds, and mutation checks. It also says the real-MongoDB ledger suite was typechecked but not run in the authoring sandbox, and that real SMTP and Brevo delivery were not exercised there. This chapter therefore describes the implementation contract, not proof that a deployed mail provider always behaves as expected.

### Evidence trail

- [Issue #29: email reminders and digest](https://github.com/Mystify7777/Halotask-Pro/issues/29)
- [Merged email reminders pull request](https://github.com/Mystify7777/Halotask-Pro/pull/68)
- [Email delivery ledger and run service](https://github.com/Mystify7777/Halotask-Pro/tree/2bf1254b9609a729f3facf62cf37edfd019a1c13/halotasks-server/src/services)
- [Pure reminder engine](https://github.com/Mystify7777/Halotask-Pro/tree/2bf1254b9609a729f3facf62cf37edfd019a1c13/halotasks-server/src/utils/emailReminderEngine.ts)
- [Cron setup and operational contract](https://github.com/Mystify7777/Halotask-Pro/blob/2bf1254b9609a729f3facf62cf37edfd019a1c13/docs/ops/email-reminder-cron.md)
- [Recorded delivery guarantees and verification limits](https://github.com/Mystify7777/Halotask-Pro/blob/2bf1254b9609a729f3facf62cf37edfd019a1c13/docs/logs.md)

### The trade-off

At-most-once is a deliberate product choice, not a claim of perfect delivery. It prefers avoiding duplicate notifications over automatically retrying an outcome the system cannot know. That is a defensible policy only because the uncertainty is visible in the design and not disguised as a successful delivery.
