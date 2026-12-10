# Chapter 12: Configuration Values Have Shapes

An environment variable is a string, but the application usually expects something more specific. A port is an integer in a valid range. A refresh-token lifetime is a finite positive number. A CORS origin is an origin, not an arbitrary URL that happens to parse.

ShopStock's backend moved configuration checks to startup rather than allowing malformed values to fail later, during the first request that happened to use them.

## Presence is not validation

The initial backend foundation introduced a dedicated environment module. It accepts an explicit environment object so validation can be tested without mutating global process state. Required variables are checked together, and failures are reported by variable name rather than by printing secret values.

A later corrective pass added shape checks that presence-only validation could not provide. The refresh-token lifetime must parse to a finite positive number. If PORT is supplied, it must be a positive integer. Missing required values are not also reported as invalid, avoiding duplicate diagnostics for the same absence.

The current module has expanded beyond those two numeric checks. It also validates CORS origins, TRUST_PROXY, and production JWT-secret strength. The important architectural point is that parsing and validation are centralized, and successful configuration is returned in a normalized object rather than making every caller reinterpret process.env.

## Fail loudly, but do not leak

For a traditional long-running server, invalid configuration prevents startup. The diagnostic names the missing or invalid variables but never prints their values, because the same environment contains secrets.

The serverless host needs a different failure mechanism. It cannot call process.exit on every bad request without terminating the function instance. The separate readConfig path applies the same validation contract but throws a sanitized error for the serverless adapter to handle.

This is a useful example of one validation rule with two lifecycle-specific failure boundaries.

## Tests make the contract concrete

The recorded tests cover non-numeric, zero, and negative refresh-token lifetimes; invalid ports including fractions and zero; the absent-port default; and combined missing-plus-invalid diagnostics. The same testability principle is carried into the serverless adapter, where environment input is injected and invalid configuration is tested without killing the process.

A startup validator should not be a list of variables that happen to exist in a sample file. It should be an executable statement of the shape each consumer requires.

## Evidence trail

- [Environment parsing and validation](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/backend/src/config/env.js)
- [Environment validation tests](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/backend/tests/config/env.test.js)
- [Backend foundation commit](https://github.com/Mystify7777/shopstock/commit/1eaa75d717f222504bd71f5447b9a577b66350b9)
- [Serverless configuration boundary](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/backend/src/serverless.js)

## Limits

The validation contract is intentionally specific rather than pretending to validate every possible semantic property of every variable. For example, MongoDB URI shape and reachability are handled by the connection layer. Configuration validation can reject malformed input early; it cannot guarantee that an external database is reachable.
