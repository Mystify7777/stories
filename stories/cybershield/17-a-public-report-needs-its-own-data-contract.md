# Chapter 17: A Public Report Needs Its Own Data Contract

A report that can be shared publicly is not just a private database document with its identifier removed. CyberShield's TrustScan report endpoint originally needed a stronger boundary between persisted report state and fields safe to expose to an unauthenticated reader.

PR [#55](https://github.com/Mystify7777/CyberShield/pull/55) addressed that boundary directly. It replaced raw `report.toObject()` exposure with an explicit public DTO and removed internal identifiers and metadata such as user IDs, job IDs, visibility state, internal scan metadata, and undeclared factor properties from the public response.

The change also introduced explicit `isPublic` state, an owner-only visibility control, and a public endpoint that serves a report only while it is public. Existing share-link behavior was preserved by defaulting the new field to public, while allowing an owner to revoke visibility. The authenticated share flow was changed to publish before copying the public link.

## Why an allowlist is stronger than deleting known secrets

A denylist asks developers to remember every field that must not escape. That becomes fragile as the database model grows. An allowlist defines the public contract deliberately: only fields selected for the public representation are returned.

This matters especially for security reports. Internal metadata can reveal account relationships, execution identifiers, implementation details, or fields added for operational reasons. A public consumer should receive the evidence and explanation intended for sharing, not the entire persistence model.

## The lesson

Public and private representations should be separate contracts, even when they describe the same underlying record. Visibility is an explicit state transition owned by the report owner, and public serialization should be reviewed as a security boundary.

This work was scoped separately from SSRF protection. PR #55 explicitly left target validation to PR #56. Keeping those changes separate made the two risks easier to reason about: one governs what report data leaves the system; the other governs where the system may send requests.

**Sources:** [PR #55](https://github.com/Mystify7777/CyberShield/pull/55), [merged commit 0434ee5](https://github.com/Mystify7777/CyberShield/commit/0434ee528d2346a8ab7bcb5e614e5ad243c22f59).
