# Chapter 5: Opening Stock Belongs in the History

Creating a product and recording its opening quantity look like one form submission. They are still two domain facts: a product was created, and stock was added.

The tempting shortcut is to create a Product with a non-zero quantity and treat that as the starting state. ShopStock rejects that shortcut. Quantity is a projection of stock events, so an opening balance must be represented by an ADD StockEvent.

This keeps the first inventory value explainable. The product has a record, and its initial stock has a dated operation in the same history model used for later receipts and removals.

## One user action, one local transaction

The create flow uses **createProductWithOpeningStock**. It writes the product, the opening ADD event, and their sync queue entries atomically in IndexedDB. If any part fails, the transaction rolls back rather than leaving a product with a quantity that has no corresponding event.

The queue order matters too. The product create must precede the stock event that refers to it. The later sync lifecycle work preserves dependent operations when product creation fails.

The service derives the expected quantity through the same **applyStockEvent** domain function and checks that the resulting quantity agrees with the event application. This avoids introducing a second formula just for the form.

## Quantity is not a generic product field

Ordinary product create/update paths reject a quantity property. This is a useful guard against accidental bypasses. A metadata form can edit a name, category, or price; it cannot quietly change inventory by submitting a stale quantity value.

The same principle is enforced on the backend: direct Product persistence does not own stock quantity mutation. The transactional StockEvent path does.

## Why the atomic boundary matters

If product creation succeeds but opening-stock creation fails, the user could see a product with no opening inventory even though the form represented one combined action. If the stock event succeeds but the product create has not reached the server, the remote event may reference a missing product. The local transaction and ordered queue entries address different halves of that problem.

This is a small example of matching transaction boundaries to user-visible domain operations rather than to individual database tables.

## Evidence trail

- [Atomic product/opening-stock implementation](https://github.com/Mystify7777/shopstock/commit/bb5f9a937fa9dc9ae102c836eb309a9f70772463)
- [Latest-state edit and form-model milestone](https://github.com/Mystify7777/shopstock/commit/6b271e1f40016d42eaa7e208b5c076e4a040f1c7)
- [Architecture: Product quantity projection](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/ARCHITECTURE.md)
- [Progress log: #33A slice 3 and slice 4a](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)

## What remains separate

Opening stock does not implement batch or expiry tracking. It is an ADD event with the current stock-event contract. Expiry-aware lots require a separate domain design, including partial removal allocation and reversal semantics.
