# Chapter 8: Configuration That Refuses to Start

StockSphere's audit graded its "production safety defaults" 6.5 out of 10 in the same commit that added the code behind part of that grade. That commit also holds the repository's most instructive example of a safety check: a startup validator that is only as strong as the flag that switches it on.

## Everything comes from the environment

`application.yml` takes the database host, port, name, user and password, the JWT secret and lifetime, the allowed CORS origins, SQL logging, the schema-update mode, and the application environment from environment variables. A `.env.example` file documents them. A July change added the `spring-dotenv` library so a local `.env` file is also read.

The same July change, described in its commit message as configuring the datasource for Aiven MySQL with SSL, added a `DB_SSL_MODE` variable and changed the connection URL. The URL previously had defaults for host, port, and name; now it has none, so a missing database variable stops startup instead of connecting to localhost. A `*.pem` rule was added to `.gitignore` for the certificate.

## The validator

The `ProductionSafetyValidator` added on 2026-04-13 runs its checks when `APP_ENV` is `production`. It rejects a missing or placeholder JWT secret, schema mode `update`, or enabled SQL logging. Each error names the setting to change. The example configuration needs changes before it will pass those checks in production mode.

The validator depends on `APP_ENV`. Both the default and the example use `development`, so an operator must explicitly select production mode to activate the checks. The audit written in the same commit identifies the risk of relying on development defaults.

It also leaves things unchecked. It does not inspect the database credentials, the allowed CORS origins (the default is the local development address), or the header wildcard in Chapter 7.

The project has no migration tool or SQL migration files. The reviewed source does not establish how a production database gets its tables.

## A runner that edits the schema

`ddl-auto` is set to update by default. Hibernate's update mode adds missing columns and tables; it does not drop columns. When the pricing model changed from a single price to separate cost and selling prices, the old `price` column would have stayed in any existing database. The log does not record the failure that prompted the fix, but the response is visible: a `LegacyPriceColumnCleanupRunner` that runs at startup and drops `products.price` if it is still there, catching and logging any failure instead of aborting.

The transfer commit later edited that runner to check the database product name and skip anything that is not MySQL, because the new tests run against H2. There is no migration tool in the dependencies, so schema changes are a combination of Hibernate's automatic updates and one-off startup code. That is quick for a solo project and leaves no record of what version a given database is at.

## What the configuration cannot say

`open-in-view` was set to false on 2026-04-13, which keeps database sessions from lasting across the view layer. The test profile uses `create-drop` against H2. Beyond those, the repository holds no environment-specific files for staging or production; the deployed values live in the host's settings, outside the evidence.

## Evidence trail

- [application.yml](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/resources/application.yml) and [.env.example](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/.env.example)
- [ProductionSafetyValidator](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/config/ProductionSafetyValidator.java)
- [LegacyPriceColumnCleanupRunner](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/config/db/LegacyPriceColumnCleanupRunner.java)
- [Commit: safety validator, JPA settings, and the full-scan audit](https://github.com/Mystify7777/StockSphere/commit/7ec45ac1dc8a5f61028390ff8ed4ab460fa3c67d)
- [Commit: datasource for Aiven MySQL with SSL](https://github.com/Mystify7777/StockSphere/commit/889e075a1b9f7ff38cca79a400ed01df4213252d)
- [Commit: open-in-view disabled](https://github.com/Mystify7777/StockSphere/commit/9a5a88a61550da006ad169e3486a6b6bb4a85ca3)
- [Full-scan audit: configuration findings](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/fullscan.md)

## What was not done in this review

The validator was read, not triggered, and no deployment's environment was inspected. The explanation of why the cleanup runner exists is Hibernate's general update behavior; the repository does not record the incident behind it.
