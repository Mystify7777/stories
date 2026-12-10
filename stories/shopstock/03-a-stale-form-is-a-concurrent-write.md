# Chapter 3: A Stale Form Is a Concurrent Write

A product edit form is a snapshot. The database is not obligated to remain at that snapshot while the user is reading and editing it.

That becomes visible when stock changes while the product form is open. A user may load a product at quantity 12, leave the form open, and later save a metadata change after a stock operation has moved the current quantity to 15. Applying the form's entire old product object back to storage can either fail a quantity consistency check or overwrite fields that the user never intended to edit.

ShopStock's product-edit path was changed to apply a sparse patch to the latest stored product instead of replacing the current record with the form's stale copy.

## Send intent, not a stale snapshot

The update payload contains only fields that actually changed. Unchanged fields are omitted. This is not merely a bandwidth optimization. It prevents an old device or old form from sending values for fields the user did not touch and overwriting newer data.

The same rule applies to list-valued metadata. The form model compares location and tag IDs by set membership, deduplicates repeated IDs, and preserves stored references that are not represented by the currently selectable list. Cleared values are explicit nulls where the contract requires clearing; omission means no change.

The quantity field is excluded from ordinary product updates. Stock quantity belongs to stock events, not metadata patches.

## The read and write must share a transaction

Sparse patches alone do not solve concurrent edits within one device or across tabs. Consider two edits that both read the same stored product. If each computes a full replacement before either write completes, the later write can erase the earlier one.

The implemented **updateLatest** path reads the latest product, runs a synchronous patch-computation callback, builds product-change events, and persists the product and related sync entries within one Dexie read-write transaction. The synchronous callback is intentional: it prevents an asynchronous gap between the transaction's read and write steps.

The shared write path keeps normal updates and latest-state updates aligned. Tests cover quick saves, multiple database connections, competing writes, same-field event chaining, and rollback at write boundaries.

## A real failure led to the contract

The recorded development note explains the trigger: applying the patch to the form's older copy failed when stock had moved because the repository correctly rejected a stale quantity. Without that guard, the same approach could have written old untouched values over newer ones.

The correction did not weaken the quantity invariant. It changed which product state the edit was based on.

That is the more durable fix: preserve the guard and make the update operate on current state.

## Evidence trail

- [Product edit and form-model implementation milestone](https://github.com/Mystify7777/shopstock/commit/6b271e1f40016d42eaa7e208b5c076e4a040f1c7)
- [Two-device sparse-payload synchronization commit](https://github.com/Mystify7777/shopstock/commit/cf185edbe4361b929cbbe2bed473b910106b6819)
- [Architecture: Product quantity and metadata ownership](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/ARCHITECTURE.md)
- [Progress log: #33A slice 4a](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)

## Boundary still open

Sparse outbound patches protect newer fields from stale writes. They do not by themselves provide a complete remote-to-local pull and merge protocol. The repository's inbound-sync gap remains tracked separately in [#39](https://github.com/Mystify7777/shopstock/issues/39).
