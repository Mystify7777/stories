# Inline images: a security contract before an upload button

**Evidence type:** Accepted architecture; runtime implementation remains gated  
**Issue:** [#297](https://github.com/Mystify7777/aquaveda-v2/issues/297)  
**ADR:** [ADR-0017](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0017-knowledge-inline-images.md)  
**Documentation PR:** [#306](https://github.com/Mystify7777/aquaveda-v2/pull/306), merged 2026-12-07

## The requirement was not merely to display an image

Inline images in Knowledge articles introduce upload, ownership, moderation, publication, delivery, and cleanup concerns. A public URL embedded in article text would bypass the platform's control over whether an asset belongs to an author, a particular article, and the currently published revision.

The architecture therefore defines a Knowledge-specific asset contract rather than broadening the shared user-text renderer.

## Stable application identity, provider-specific delivery

The accepted design selects Cloudinary Free as the initial provider, conditional on proving that the actual target account supports authenticated delivery for both originals and eager derivatives.

The application-facing asset ID is opaque, stable, backend-generated, and provider-independent. The Knowledge body remains a string and stores a reference using the agreed Markdown form:

`![alt](asset:knowledge-image-id "Optional caption")`

Provider IDs, delivery URLs, signatures, and secrets are not stored in the body.

Knowledge gets its own parser/renderer. The shared `UserText` renderer remains unchanged, so a new image capability cannot silently broaden how Issue descriptions or other user text are interpreted.

## Publication is the visibility boundary

Assets are scoped to the stable Knowledge identity, immutable author, and logical working revision. Pending and rejected assets remain inaccessible. Only references in the exact currently published Knowledge revision may be publicly delivered.

The design excludes public uploads, arbitrary URLs, raw HTML, and SVG. Alt text is required; captions are optional.

This means an asset uploaded for a draft or pending revision cannot become public merely because its storage URL is guessable.

## The implementation gate is real

The actual Cloudinary Free account must demonstrate:

- authenticated delivery for originals;
- authenticated delivery for eager derivatives;
- signed delivery URLs;
- anonymous denial.

Cloudinary documentation did not explicitly establish that this entitlement exists on the target Free plan. Therefore the accepted ADR does not authorize implementation until the account-level proof succeeds. If it fails, the team must stop and report the constraint; it must not fall back to public uploads or public derivatives.

That is an important distinction: ADR-0017 is an accepted architecture/content contract, not evidence that image upload and rendering are shipped.

## The trade-off

The design prioritizes private-by-default asset handling and publication correctness over shipping an easy public-image upload. It also avoids speculative provider abstraction: Cloudinary is the selected initial provider, but the application identity remains independent of provider-specific IDs.

The cost is an explicit external capability gate. That is preferable to quietly weakening the security model to fit a free-tier limitation.

## Sources

- [ADR-0017](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0017-knowledge-inline-images.md)
- [PR #306](https://github.com/Mystify7777/aquaveda-v2/pull/306)
- [Issue #297](https://github.com/Mystify7777/aquaveda-v2/issues/297)
- [Decision register](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/architecture/decision-register.md)
