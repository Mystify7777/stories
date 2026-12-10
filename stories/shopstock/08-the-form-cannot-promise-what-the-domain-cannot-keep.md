# Chapter 8: The Form Cannot Promise What the Domain Cannot Keep

A redesign can make an application feel finished before its data model is ready. ShopStock's Phase 7 UI work deliberately resisted that temptation.

The product form initially exposed only the fields that the current product contract could actually save: name and notes. A later product-form redesign was constrained to restyle the fields that existed; it was not allowed to smuggle in future metadata such as unit, category, location, tags, price, cost, margin, threshold, stock, or expiry merely because those fields appeared in older product plans.

That restriction was correct. A field is not implemented because a control can render it. It must load, validate, persist, survive reload, synchronize, and display with the correct ownership semantics.

## Product identity and stock transactions are different forms

The Add Stock screen already handled transaction metadata: quantity, cost per unit, purchase date, and comment. Those values describe a stock addition. Product metadata describes the product itself. Combining them into one form would blur the difference between what a product is and what happened to its inventory.

The roadmap therefore treated product metadata as a separate capability track. Issue #33 required each field to be checked against the end-to-end contract before exposing it. It also preserved dirty-only updates and explicitly excluded expiry-lot work.

The later #33A slice 4a added a pure form model and validation rules. It supported sparse edit patches, consistent field messages, cost coverage, and latest-state updates. The product-form screen was a separate 4b slice; at the pinned source revision for this book, that screen patch was still being reviewed and is not represented as shipped here.

## The visual language followed the actual user

The product is a mobile-first stock register for a small physical shop. The redesign direction was intentionally calm: quantity first, labelled stock status, a restrained primary action, rows rather than dashboard decoration, and existing design tokens rather than a second design system.

This was a product constraint as much as a styling preference. The most frequent tasks are finding a product, checking its quantity, and adding or removing stock. A dashboard full of ornamental metrics would not make those tasks more dependable.

## A useful distinction: visual completion versus product completion

The Phase 7 redesign made existing behavior more coherent, but did not complete every planned product capability. The project notes explicitly distinguish the UI redesign from underlying metadata, expiry, photo, and product-history work.

That distinction matters when presenting project status. A polished form does not mean every domain field exists, and a clean product detail page does not mean lot tracking or inbound sync is complete.

## Evidence trail

- [Issue #33: product metadata forms](https://github.com/Mystify7777/shopstock/issues/33)
- [Phase 7 design and scope transfer](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)
- [Architecture and product requirements](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/ARCHITECTURE.md)
- [Product form rules and validation milestone](https://github.com/Mystify7777/shopstock/commit/6b271e1f40016d42eaa7e208b5c076e4a040f1c7)

## What remains open

The product metadata roadmap includes more than a form. Photos, product-change history, dashboard financial metrics, and expiry lots have separate dependencies and unresolved contracts. The implementation should continue to expose only what the domain and persistence layers can actually support.
