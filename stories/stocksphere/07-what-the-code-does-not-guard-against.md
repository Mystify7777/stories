# Chapter 7: What the Code Does Not Guard Against

Earlier chapters describe what StockSphere does on purpose. This one collects what reading the source shows it does **not** do, each item checked against the reviewed revision. They are not a list of defects ranked by severity. They are the places where the application's behavior is decided by omission, which is where an inventory system tends to surprise its owner. None of these was reproduced against a running server; each is a statement about the code.

## 1. Nothing enforces one product per SKU in a shop

The `products` table has an index on the SKU column, not a unique constraint. `createProduct` and `updateProduct` do not check for an existing product with the same SKU in the shop. The transfer feature (Chapter 6) merges into the destination product by looking it up with a method that returns a single optional result. If a shop held two products with the same SKU, that lookup would not return a clean answer, and the framework raises an error when a single-result query finds several rows. The merge-by-SKU rule only works while the application's other paths happen never to create a duplicate.

## 2. Which writes share a transaction?

The transfer service wraps product and movement writes in one transaction. The ordinary product operations have no equivalent service-level transaction. Creation, quantity edits and adjustments save the product first. If the ledger write then fails, the history can miss a change. Deletion reverses the order. It records the movement first, so a failed delete can leave a history entry for a product that still exists.

Nothing in the repository applies optimistic or pessimistic locking either: there is no version column on `Product` and no lock mode on a query. A stock adjustment reads the quantity, adds a delta, and saves, so two near-simultaneous adjustments can both start from the same number. The database's default isolation may or may not prevent that for a given interleaving, and no test explores it.

## 3. A refused shop delete is reported as a server error

`ShopService.deleteShop` refuses to delete a shop that still has products by throwing `IllegalStateException("Cannot delete shop with active products")`. The exception handler maps validation errors and `IllegalArgumentException`, and sends everything else to a catch-all that answers 500 "Unexpected server error". By reading the handler, the specific message is lost.

The interface makes the mismatch visible. The confirmation dialog says deleting a shop "will remove the shop and its products". The server's actual rule is the opposite: it will not remove a shop that has products.

## 4. A validation failure says it succeeded

For a request that fails bean validation, the handler returns HTTP 400 with a body built by the success factory: the response's `success` flag is true, the message is "Validation failed", and the field errors travel in the data. The frontend's request helper throws when the HTTP status is not OK, using only the message. The per-field errors are discarded, so a user sees "Validation failed" and not which field was wrong.

## 5. A wrong password probably does not return 401

Login delegates to Spring Security's authentication manager, which throws an authentication exception for bad credentials. That exception is not one the handler lists, so it would reach the catch-all and become a 500. The frontend suppresses its error toast only for 401 and 403 responses, which suggests the author expected those codes. This is a prediction from reading both sides; no test covers a failed login.

## 6. Declared but unused

`ProductStatus` defines `DISCONTINUED` and `ARCHIVED`; no code sets either. The status the code does compute is only `ACTIVE` or `OUT_OF_STOCK`. Three movement types are never written (Chapter 5), and one repository method is unused. Low stock is derived from the quantity and the limit, not stored as a status.

## 7. Where filtering happens

The product repository can filter by name in the database. The service applies category and low-stock filters and sorts the results in memory. Product listing has no pagination, so the service loads every matching row. The dashboard also loads the owner's products across shops before calculating its totals.

## 8. CORS allows any header, with credentials

The CORS configuration reads its allowed origins from the environment, which is the right place for them, but sets the allowed headers to a wildcard and enables credentials. The audit lists constraining those headers as an item to do; the reviewed code still has the wildcard.

## How to read this chapter

Each item is a place where the code is silent. Silence is sometimes a deliberate scope decision: the log calls pagination a later task, and the audit names several of these gaps itself. The useful distinction is between a decision the project wrote down and a behavior nobody chose. Items 3 and 4 fall in the second group, because the interface and the server disagree about what will happen.

## Evidence trail

- [ProductService](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/product/service/ProductService.java), [Product entity](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/product/entity/Product.java), and [ProductStatus](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/product/entity/ProductStatus.java)
- [ShopService](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/shop/service/ShopService.java) and [GlobalExceptionHandler](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/common/exception/GlobalExceptionHandler.java)
- [ApiResponse](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/common/api/ApiResponse.java) and the frontend [request helper](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/src/services/productApi.js)
- [Delete-shop confirmation in Products.jsx](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/src/pages/Products.jsx)
- [SecurityConfig: CORS](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/config/security/SecurityConfig.java) and the [full-scan audit](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/fullscan.md)

## What was not done in this review

Nothing in this chapter was executed. Items 3 through 5 predict what a client would receive from reading the exception handler and the calling code; confirming them means sending the requests. The transaction and concurrency points (item 2) describe the absence of guards, not an observed lost update.
