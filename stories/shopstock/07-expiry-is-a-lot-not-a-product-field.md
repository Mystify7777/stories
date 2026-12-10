# Chapter 7: Expiry Is a Lot, Not a Product Field

A product can arrive more than once, and each arrival can have a different expiry date. A single expiry date on Product cannot represent that inventory without discarding information.

Consider one product received in three batches: 20 units expiring first, 15 units expiring later, and another 30 units with a later date still. The product is one catalogue identity, but the physical stock consists of several lots. Removing ten units must identify which lot quantities were consumed. Undo must restore the exact allocations.

ShopStock's roadmap recognizes this as a domain-model problem, not a form-design problem. Issue [#29](https://github.com/Mystify7777/shopstock/issues/29) defines the investigation required before implementation: lot identity, received and remaining quantities, ADD event linkage, REMOVE allocation, reversal restoration, date-only semantics, legacy stock without known expiry, and synchronization behavior.

## Why the obvious field is wrong

Adding one date to Product would make the first screen look complete while making the data model less truthful. It cannot answer which batch a removal came from, what remains in each batch, or how to reverse a partially allocated removal.

The proposed sequence separates the work:

- #29 defines the expiry-aware stock-lot contract.
- #30 persists lots across local storage, API, and synchronization.
- #31 allocates removals using FEFO (first-expiry, first-out).
- #32 adds expiry status, filtering, and priority UI.

These are roadmap items, not claims that expiry lots are already implemented.

## Synchronization is a prerequisite, not an afterthought

Lots and allocations must survive offline operation, duplicate delivery, partial removal, and reversal. But the repository's inbound-sync investigation (#39) identified that a complete pull-and-merge path was not yet present. Building lot persistence before defining multi-device convergence could create a second class of inventory state that devices cannot reconcile.

Issue #29 therefore requires the lot contract to account for offline sync, backend transactions, duplicate delivery, partial removal, and reversal. The sequence protects the product from a locally plausible feature that becomes inconsistent across devices.

## Unknown expiry must remain unknown

Existing inventory may have no expiry information. Assigning an invented date would create false certainty and could incorrectly prioritize stock. The investigation explicitly requires a representation for stock with no known expiry and date-only comparisons that do not drift across time zones.

## Evidence trail

- [Issue #29: expiry-aware stock-lot contract](https://github.com/Mystify7777/shopstock/issues/29)
- [Issue #39: inbound sync and multi-device convergence](https://github.com/Mystify7777/shopstock/issues/39)
- [Product capability roadmap and dependency discussion](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)
- [Issue #33: product metadata forms](https://github.com/Mystify7777/shopstock/issues/33)

## Status

This chapter documents a deliberate non-implementation decision and its rationale. It must be revised when the lot contract is approved and the persistence/allocation work is actually shipped.
