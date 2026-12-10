# Discovery metadata is a publication invariant

**Evidence type:** Implemented validation and legacy remediation  
**Issue:** [#282](https://github.com/Mystify7777/aquaveda-v2/issues/282)  
**Pull request:** [#287](https://github.com/Mystify7777/aquaveda-v2/pull/287)  
**Merged:** 2026-12-04

## The problem was not just a missing filter

A public Knowledge article needs enough structured metadata to be discoverable. A title and body can be readable while the article remains absent from meaningful Category, Topic, and Region discovery.

The Learn taxonomy work made those fields controlled identities rather than arbitrary strings. Categories and Topics have stable slugs and display names; active terms can be assigned and filtered, while retired terms remain renderable on existing content but cannot be newly assigned or used in discovery. Region retains source display text while a shared normalization function produces its canonical key.

The public metadata contract was tightened to require:

- exactly one active Category;
- at least one active Topic;
- a non-empty Region.

The rule applies to create, revise, submit, and approve. Approval remains a final guard rather than trusting that earlier authoring validation was sufficient.

## Legacy content forced a real policy decision

The new invariant exposed older approved records that did not satisfy it. Silently keeping those records public would have created exceptions to the very rule the API was supposed to enforce. Guessing missing metadata would have been worse: the platform would be inventing classification on behalf of authors.

PR #287 therefore added deterministic remediation for legacy approved records. The migration audits the records and, when run with `--apply`, demotes incomplete records from `approved` to `draft` using an expected `status=approved` condition. Dry-run is the default.

Authors can then complete the metadata and resubmit through the normal review workflow.

This is a meaningful product trade-off: a legacy article may temporarily lose public visibility rather than remain publicly discoverable under fabricated or incomplete metadata.

## Region normalization was intentionally conservative

The taxonomy contract preserves the original Region display value and uses one shared server-side normalization sequence: Unicode NFKC, collapse Unicode whitespace, trim, lowercase, then apply explicit aliases. It is not full Unicode case folding and it does not merge similar-looking places by intuition.

For example, `Bihar` and `Bihar, India` remain distinct without a reviewed alias. Blank values are unclassified. Unresolved legacy values are reported rather than guessed. Multi-region articles are outside the current v1 taxonomy scope.

That conservatism prevents a migration from silently changing the author's meaning.

## Why this is worth recording

The interesting decision was not “make three form fields required.” It was to treat public discoverability as a data-quality invariant across the entire lifecycle, including old records.

The migration also demonstrates a useful governance rule: when legacy data violates a newly accepted invariant, do not silently bless it or manufacture a correction. Produce an audit, make the change conditional, and return the record to an author-controlled workflow.

## Evidence and limits

PR #287 merged on December 4, 2026. Its summary records the validation changes and deterministic remediation. This documentation review did not run the migration or inspect a production report, so it does not claim that production records have already been remediated.

## Sources

- [PR #287](https://github.com/Mystify7777/aquaveda-v2/pull/287)
- [Issue #282](https://github.com/Mystify7777/aquaveda-v2/issues/282)
- [ADR-0011: Learn taxonomy and faceted discovery](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0011-learn-knowledge-taxonomy-and-faceted-discovery.md)
- [Knowledge discovery query contract](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/architecture/knowledge-discovery-query.md)
