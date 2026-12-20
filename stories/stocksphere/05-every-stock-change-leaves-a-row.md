# Chapter 5: Every Stock Change Leaves a Row

A quantity on a product answers "how many are there now?" and nothing else. StockSphere added a second table so the system could also answer "what happened?". The stock-movement ledger arrived in two commits on 2026-04-13, a day after the first inventory endpoints, and it shapes how every write path in the backend is written.

## What a movement records

A `StockMovement` row holds the shop, the product, the product's name and SKU at the time, the email of the person who acted, a movement type, the quantity before, the quantity after, the delta, a short reason, and a creation timestamp. The recording method calculates the delta by subtracting the previous quantity from the new one.

The movement type is an enum: `CREATE`, `UPDATE`, `ADJUSTMENT`, `DELETE`, `SALE`, `PURCHASE`, `TRANSFER`, `TRANSFER_OUT`, and `TRANSFER_IN`. The code writes six of them. Creating a product records `CREATE` (0 to the opening quantity). Editing a product records `UPDATE` only if the quantity changed. The quick +1, +5, -1, -5 buttons record `ADJUSTMENT`. Deleting a product records `DELETE` (quantity to 0) before the row is removed. A transfer records `TRANSFER_OUT` and `TRANSFER_IN`. `SALE`, `PURCHASE`, and plain `TRANSFER` are never written; the enum anticipates a point-of-sale and a purchasing workflow that does not exist.

## A history that outlives its subject

The movement table keeps a copy of the product's name and SKU instead of pointing at the product with a foreign key. The product ID is stored but nullable and is not a constraint. That is why deleting a product works: the `DELETE` row is written first, the product row is then removed, and the history remains readable with the name the product had.

The same denormalization is why the history cannot be rebuilt from the product table. A name change after the fact does not rewrite old rows, which is correct for an audit trail and a little surprising when scanning it.

## Reading it

`GET /api/stock-movements` takes a shop and optional page and size parameters. It loads the shop for the caller first, which is the ownership check from Chapter 2, then returns movements newest first. Page size is clamped to between 1 and 100 and the page number cannot go negative. The frontend requests one shop's movements without paging parameters and shows the default first twenty in an activity panel. A leftover repository method, `findTop20ByShopIdOrderByCreatedAtDesc`, is not used anywhere.

## What "audit" means here

The application treats the ledger as append-only. There is no endpoint for editing or deleting a movement. The entity still exposes setters, and the reviewed source does not establish that the database prevents changes to existing rows.

It also is not atomic with the change it describes, except in transfers. Chapter 6 covers the one place a transaction ties the two together; Chapter 7 covers what that leaves open elsewhere.

## Why it was worth doing early

The first inventory endpoints changed quantities and returned. The engineering log shows the ledger being planned across three entries on 2026-04-12 ("Add stock movement table and audit entries for stock changes", then "Add stock movement ledger with reason/before/after quantity"), and the commit on 2026-04-13 implemented it. Every mutation path in `ProductService` calls the same `recordMovement` method, so the later transfer feature could reuse it: it needed two more types and two more calls. The log's earlier "Use stock movement logs" line sits in the template section described in Chapter 1 and is not evidence of a decision.

## Evidence trail

- [StockMovement entity](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/stockmovement/entity/StockMovement.java) and [type enum](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/stockmovement/entity/StockMovementType.java)
- [StockMovementService](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/stockmovement/service/StockMovementService.java) and [controller](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/stockmovement/controller/StockMovementController.java)
- [ProductService: where each type is written](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/product/service/ProductService.java)
- [Commit: stock movement tracking](https://github.com/Mystify7777/StockSphere/commit/5a2f2fe0b1fc032effa1168f26043ee0adf8aaaf)
- [Commit: pagination and the type enumeration](https://github.com/Mystify7777/StockSphere/commit/8512dbf251494cde12e80105d4e785edfca540e2)

## What was not done in this review

No movement rows were produced or queried. The statement that six of nine types are written comes from searching for every call to the recording method.
