# Chapter 1: The README Describes a Larger Product Than the Code

StockSphere's README opens with a product that is considerably larger than the one in the source tree. Reading the two side by side is the fastest way to learn what the repository actually is, and it sets the standard for the rest of this book: every claim here is attached to a file, a commit, or an explicit statement that it could not be verified.

## What the README promises

The overview says users can create more than one shop, manage inventory separately for each, track stock movement, receive low-stock alerts, search and filter, make shops public or private, browse public shops and products, and send business inquiries "securely". The key-features list adds role-based access control, "restock reminders", "bulk stock add/remove", and a public marketplace with consent-based contact sharing. The project-structure diagram names backend packages called `inventory`, `inquiries`, and `notifications`.

## What the source contains

The backend packages at the reviewed revision are `auth`, `user`, `shop`, `product`, `stockmovement`, `stocktransfer`, `dashboard`, `common`, and `config`. There is no `inquiries` or `notifications` package.

| README claim | What the source shows | Status |
|---|---|---|
| Multiple shops, separate inventory | Owner-scoped shop CRUD; products belong to one shop | Implemented |
| Product CRUD, category, SKU | `Product` entity with category, SKU, cost and selling price | Implemented |
| Search, sort, filter | Repository name search, then category and low-stock filtering and five sort options in the service | Implemented |
| Track stock movement | A `stock_movements` table written on create, update, delete, adjustment and transfer | Implemented |
| Internal stock transfers "(future)" | A transactional transfer service and endpoint, added on 2026-04-13 | Implemented; the README is stale |
| Bulk stock add/remove | One signed delta per product (`PATCH /api/products/{id}/stock`) | Partial: per product, not bulk |
| Low-stock alerts, restock reminders | A low-stock flag, filter and dashboard count | Partial: nothing sends an alert or reminder |
| Public/private shops | Owners can edit `publicStatus` and read it in shop responses | No public shop directory |
| Public marketplace, inquiries, contact reveal | No controller, entity or route | Not in source |
| Notifications | No code | Not in source |
| Role-based access control | Roles exist as data; nothing checks them (Chapter 3) | Not enforced |
| Tenant data isolation | Owner-scoped queries (Chapter 2) | Implemented |
| Password hashing | `BCryptPasswordEncoder` | Implemented |

The security configuration makes the marketplace gap concrete. Only `/api/auth/**`, `/api/health`, and two actuator endpoints are public; every other route requires authentication. A public shop directory would need an unauthenticated read path, and none exists.

The staleness runs in both directions. The README still lists transfers as a future feature although the service and interface are present, and its "implemented" sections stop short of the stock-movement ledger. The documents describe a moving target and were last aligned with the code at different times.

## A log that starts with templates

`docs/logs.md` is easy to misread as history. Its first sections are a format template and then a run of entries headed `[YYYY-MM-DD]`: backend bootstrap, authentication, shop, inventory and marketplace modules. They list things like refresh tokens, a shop logo upload, spam prevention, and "quantity race conditions". These are template examples, not records. None carries a real date.

The real journal begins later in the same file with an entry titled "Backend Auth + Shop Bootstrap (Executed)" dated 2026-04-12. That word is the discriminator this book relies on: from that entry on, the log describes work that happened. Before it, the file describes work the author imagined.

One decision in the real log did not survive. The initialization entry chose "React + Vite + Tailwind". The frontend's `package.json` has no Tailwind dependency, and the README says "Custom CSS". The interface is hand-written CSS in `App.css`.

## A warning about code that is not here

A README commit on 2026-05-07 added a warning that authorization "isn't working for now" because of a conflict between SMTP and Resend and a required OTP, and a commit on 2026-05-20 revised the note. The final commit in the reviewed history, on 2026-08-08, removed the text as obsolete.

The reviewed source contains no OTP, SMTP, or Resend code in the backend or the frontend, and none of those libraries appears in either dependency file. The warning therefore describes something that is not in this repository snapshot. It may refer to a deployment variant, a branch that was never merged, or an experiment; the evidence available here does not say which. The book treats the registration and login flow as the code defines it: email, password, no verification step.

## Why this matters

StockSphere is not a weaker project because its README is ambitious. It is a smaller project than its README, and the interesting engineering is in the part that exists: tenant isolation by query shape, a stock ledger, a transactional transfer, and a deployment that had to be honest about a sleeping server. The remaining chapters follow that part.

## Evidence trail

- [README at the reviewed revision](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/README.md)
- [Project context document](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/context.md)
- [Engineering log, including the template section and the first "Executed" entry](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/logs.md)
- [SecurityConfig: the public route allowlist](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/config/security/SecurityConfig.java)
- [ShopService](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/shop/service/ShopService.java) and [ProductService](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/product/service/ProductService.java)
- [Frontend package.json](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/package.json)
- [Commit adding the README warning, 2026-05-07](https://github.com/Mystify7777/StockSphere/commit/553e60dee3bf70594b79ec91dea6b47f143b6e44)

## What was not done in this review

The absence of OTP, SMTP, and Resend code was established by searching the source at the reviewed revision, not by inspecting every branch or deployment. The live URLs in the README were not requested, so nothing here says whether either deployment is running.
