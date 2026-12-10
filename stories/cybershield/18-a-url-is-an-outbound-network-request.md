# Chapter 18: A URL Is an Outbound Network Request

TrustScan accepts a URL from a user and asks the backend to inspect it. That turns ordinary-looking input into an instruction for the server to make network requests. The security boundary is therefore not just URL syntax validation. It is control over the addresses, redirects, protocols, and resources the server is willing to contact.

PR [#56](https://github.com/Mystify7777/CyberShield/pull/56) hardened this boundary against server-side request forgery (SSRF). It centralized HTTP(S) target validation; rejected loopback, private, link-local, multicast, reserved, documentation, and shared-address ranges; rejected DNS answers that mixed public and private addresses; and pinned HTTP/TLS connections to validated addresses to reduce DNS-rebinding risk. Redirect destinations were revalidated and capped at five. Unsafe targets were rejected before a scan job was created.

The work included regression cases for special IP ranges, mixed DNS answers, DNS pinning, blocked redirects, and redirect limits. Later fixes also covered IPv6 transition and NAT64 paths. This is evidence of a security review and hardening effort, not evidence that CyberShield was successfully exploited. No successful SSRF incident is established by these records.

## Reachability is also a resource-consumption problem

Even a permitted public destination can be slow, large, or unresponsive. A scanner that fans out to external services without aggregate bounds can occupy workers and sockets for too long.

PR [#57](https://github.com/Mystify7777/CyberShield/pull/57) added process-local concurrency limits, an aggregate scan deadline, cancellation propagation, response-size bounds for RDAP and Google Safe Browsing, and bounded/cancellable HTTP and TLS operations. Transient timeouts preserve “unavailable evidence” semantics instead of being misclassified as a negative security signal.

These controls answer different questions:

- **Target policy:** where may the server connect?
- **Connection pinning and redirect checks:** does the actual connection remain within that policy?
- **Execution bounds:** how much time, concurrency, and response data may one scan consume?

The limits are process-local. They constrain one backend process, but do not provide distributed coordination across multiple replicas.

## The lesson

A URL scanner is an outbound network client with an adversarial input surface. It needs a policy for destinations and a budget for work. Syntax checks alone are not SSRF protection, and a timeout on one provider call is not an aggregate scan deadline.

**Sources:** [PR #56: SSRF target validation](https://github.com/Mystify7777/CyberShield/pull/56), [merged commit e8e2c6f](https://github.com/Mystify7777/CyberShield/commit/e8e2c6ffd38d5b1e8d3d0aa9f33546d3da441e40), [PR #57: outbound execution bounds](https://github.com/Mystify7777/CyberShield/pull/57).
