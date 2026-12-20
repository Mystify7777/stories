# Chapter 6: A Transfer Is Two Rows and One Transaction

A transfer changes two product quantities and writes one movement for each shop. The service groups these writes in one transaction. A single commit on 2026-04-13 added the service, its endpoint, the frontend modal and the repository's only test class. The same commit added H2 for tests and limited the startup schema cleanup to MySQL.

## The rules

The service method is annotated as transactional and applies its validations in a deliberate order. It rejects a missing or non-positive quantity, rejects identical source and destination shops, loads the source shop and then the destination shop for the owner, loads the source product by ID within the source shop and owner, and rejects the request if the source has less stock than the quantity. Every check happens before any write.

The destination is found by SKU. If the destination shop already has a product with the same SKU, the quantity is added to it. If not, the service creates a copy with the same name, prices, category and low-stock limit, starting at zero, and then adds the quantity. The log calls this "destination SKU merge logic". Merging by SKU assumes a SKU identifies one product within a shop, which Chapter 7 returns to.

Both products' quantities and statuses are updated and saved, and then two movements are recorded: `TRANSFER_OUT` for the source shop with its before and after quantities, and `TRANSFER_IN` for the destination. The reason text names the other shop. The response reports both resulting quantities.

## The client's half

The products table has a transfer action per row that opens a modal asking for a destination shop and a quantity. The client repeats the server's checks (a positive integer, a different shop, no more than the displayed stock) so most mistakes never leave the browser, and it disables the submit button while the request is in flight. The log records that last guard as preventing double-submit. After success the page reloads the products, the dashboard figures, and the activity panel.

The client's check against the displayed quantity can be stale: it compares to the number the page last loaded, not to the server's current stock. The server's insufficient-stock check is the authority.

## What the five tests check

`StockTransferServiceTest` is a Spring Boot integration test against an in-memory H2 database in MySQL mode. It creates two owners, with two shops for one and one for the other, and checks five behaviors:

1. A successful transfer leaves 40 at the source and creates a destination product with 10, and writes exactly two movements of the two transfer types.
2. A request for more than the available stock fails with "Insufficient stock" and writes no movements.
3. A transfer to the same shop fails with its own message and writes no movements.
4. A destination that already has the SKU is reused: the source goes from 50 to 41, the destination from 7 to 16, and exactly one product with that SKU exists there.
5. A destination shop owned by someone else fails with "Destination shop not found or access denied" and writes no movements.

## What they do not establish

The test class wraps each case in an outer transaction that rolls back at the end. In the three rejection cases, validation happens before the first write. The assertions check that no movements were recorded. None of these tests forces a failure after one write to check whether the service rolls it back.

The tests also do not cover a source product that belongs to another owner, a zero quantity (blocked earlier by request validation), two transfers racing for the same stock, or duplicate SKUs in the destination. H2's MySQL mode approximates the production database; it is not the same engine.

## Evidence trail

- [StockTransferService](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/stocktransfer/service/StockTransferService.java), [controller](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/stocktransfer/controller/StockTransferController.java), and [request DTO](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/stocktransfer/dto/CreateStockTransferRequest.java)
- [StockTransferServiceTest](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/test/java/com/stocksphere/stocktransfer/service/StockTransferServiceTest.java) and [test configuration](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/test/resources/application-test.yml)
- [Frontend transfer handler in Products.jsx](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/src/pages/Products.jsx)
- [Engineering log: Inter-Shop Stock Transfer Sprint](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/logs.md)
- [Commit: inter-shop transfer with validation and audit logging](https://github.com/Mystify7777/StockSphere/commit/23069454a458fad29650a0db953af3b7b27d2b22)

## What was not done in this review

The tests were read, not run. The log's own next step for this feature was a manual smoke check of edge cases on the live deployment and integration tests for failure scenarios; the reviewed revision contains no record of the first and has only the five tests above for the second.
