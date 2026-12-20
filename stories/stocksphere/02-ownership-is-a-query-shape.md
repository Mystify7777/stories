# Chapter 2: Ownership Is a Query Shape

StockSphere is described as multi-tenant: one person's shops and stock must never leak into another's. The implementation of that promise is not a framework feature or a database policy. It is a convention about how repository methods are written, and understanding it explains both why the isolation works and where it would stop working.

## The decision

The engineering log records the choice on 2026-04-12, in the first executed entry: "Enforce ownership scoping at service/repository boundary for shops," alongside using UUID primary keys from the start and keeping authentication stateless. Two days of commits then applied the same pattern to every resource.

## The mechanism

The shop and product controllers pass the authenticated user's email into the service. For operations on an existing shop or product, the following queries combine the resource identifier with an ownership check.

- `ShopRepository.findByIdAndOwnerEmail(id, ownerEmail)`
- `ProductRepository.findByIdAndShopOwnerEmail(id, ownerEmail)`, which reaches the owner through the product's shop
- `ProductRepository.findByShopIdAndShopOwnerEmail(shopId, ownerEmail)` for listings
- `ProductRepository.findByIdAndShopIdAndShopOwnerEmail(id, shopId, ownerEmail)` for the transfer's source product

A record that exists but belongs to someone else is indistinguishable from one that does not exist. Both produce the same message, "Shop not found or access denied" or "Product not found or access denied". There is one error for two situations, which means the API does not confirm that a guessed ID is real.

The dashboard works the same way. `findByShopOwnerEmail` returns every product across the caller's shops, and the five summary figures are computed from that list. Stock movements are slightly different: the `stock_movements` table stores a bare `shop_id` rather than a foreign key, so `StockMovementService` first loads the shop by ID and owner and only then reads movements for it.

## The transfer shows the pattern most clearly

A transfer touches two shops and a product, and the service checks all three in order. It loads the source shop for the owner, loads the destination shop for the owner, and loads the source product by ID, source shop, and owner. Only then does it look up the destination product by SKU. That last lookup, `findByShopIdAndSku`, is not owner-scoped, and it does not need to be: the shop it searches was ownership-checked earlier in the same operation. The safety is a property of call order, not of the method signature.

The one test that targets this boundary is `transfer_unauthorizedDestinationShopBlocked_throws`. It creates a second user with a shop, tries to transfer into it, and asserts the "Destination shop not found or access denied" message and zero movement rows.

## What the approach does not give you

Some repository methods rely on the caller to check ownership. The transfer service calls `findByShopIdAndSku` after checking the destination shop. The shop service checks ownership before calling `existsByShopId` during deletion. Movement reads also rely on an earlier shop check. Reusing these queries elsewhere requires the same care.

The distinction between identity and storage matters here. The services use the authenticated email to look up the owner. The shop stores a relationship to that user through `owner_id`. When listing shops, `ShopService` resolves the user by email and queries by the user's ID.

Finally, tests cover this boundary for one operation. Product listing, product update and delete, shop update and delete, the dashboard, and stock-movement reads rely on the same pattern without a test asserting a foreign user is refused.

## Evidence trail

- [ShopRepository](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/shop/repository/ShopRepository.java) and [ProductRepository](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/product/repository/ProductRepository.java)
- [Shop entity](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/shop/entity/Shop.java) and [ShopService](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/shop/service/ShopService.java)
- [StockTransferService: the three ownership checks](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/stocktransfer/service/StockTransferService.java)
- [StockMovementService: shop check before the read](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/stockmovement/service/StockMovementService.java)
- [DashboardService](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/dashboard/service/DashboardService.java)
- [The foreign-shop transfer test](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/test/java/com/stocksphere/stocktransfer/service/StockTransferServiceTest.java)
- [Ownership hardening log entries, 2026-04-12](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/logs.md)
- [Commit: owner-scoped shop update and delete](https://github.com/Mystify7777/StockSphere/commit/4e53136c406a574009ddeca7b91517d11e6a3ecb)

## What was not done in this review

No request was made against a running instance, so cross-tenant refusal was established by reading the queries and the one test, not by exercising the API. The test file was read, not executed.
