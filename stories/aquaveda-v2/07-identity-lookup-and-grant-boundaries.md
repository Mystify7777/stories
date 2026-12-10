# Finding remediation recipients without leaking governance state

**Evidence type:** Implemented API and authoring workflow  
**Issue:** [#304](https://github.com/Mystify7777/aquaveda-v2/issues/304)  
**Pull request:** [#312](https://github.com/Mystify7777/aquaveda-v2/pull/312)  
**Merged:** 2026-12-08

## The old form exposed an implementation detail

The remediation Grant form originally required an administrator/expert to work with a raw grantee ObjectId. That is stable for the API but a poor human selection interface.

PR #312 adds a searchable display-name prefix lookup at `GET /api/v1/identity/users` and replaces the raw ObjectId field with an accessible searchable picker. The picker supports keyboard and pointer selection, displays the selected identity, can copy the exact ID, and cancels stale searches.

The grant request still submits the existing `granteeId` contract. The UI changes how a person is found, not what the backend accepts as the stable identity.

## Searchability follows grant policy, not account status

The accepted recipient policy permits any existing User as a grant recipient. The lookup therefore searches every persisted User regardless of role or account state.

That can sound counterintuitive if a directory is assumed to be a list of currently active accounts. But this endpoint is not an Admin account directory and it does not grant authority by itself. Existing account-state and contribution middleware still govern whether the recipient can perform the action.

The lookup returns only the allowlisted `{ id, name, role }` DTO. It does not return account state or restriction details. This preserves recipient policy without turning a remediation picker into a second governance-inspection endpoint.

## Bound the query and keep the result deterministic

The backend enforces authentication and EXPERT role, normalizes and bounds query length, bounds pagination/page size, applies deterministic name/ID ordering, and rate-limits by IP. A case-insensitive compound name/ID index matches the prefix query and ordering.

The frontend cancels stale searches so a slower earlier query cannot overwrite a newer selection state.

## Why this is a useful boundary story

Three concerns remain distinct:

1. **Identity discovery:** find a stable existing User ID.
2. **Grant authorization:** preserve ADR-0007's authority rules and request contract.
3. **Recipient eligibility at action time:** existing account-state and contribution middleware decide whether the recipient can act.

The lookup does not decide the latter two. That separation prevents a convenient picker from becoming an accidental policy engine.

## Verification boundary

The PR summary records backend coverage for authorization, bounds, DTO privacy, duplicate-name ordering, account-state visibility, and rate limiting, plus frontend keyboard/pointer/copy/submission coverage. It was merged on December 8. The PR summary at review time stated CI validation pending; this chapter therefore does not claim a fresh CI result.

## Sources

- [PR #312](https://github.com/Mystify7777/aquaveda-v2/pull/312)
- [Issue #304](https://github.com/Mystify7777/aquaveda-v2/issues/304)
- [ADR-0007 grant model](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0002-backend-architecture.md)
- [Decision register](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/architecture/decision-register.md)
