# Chapter 11: An Error Code Can Be Inherited

ShopStock's backend uses a closed error vocabulary. Services throw an AppError with one of the approved codes, and the central error handler converts it into the API response shape. The point of a closed set is to make failure semantics explicit: an unknown code should fail immediately instead of quietly becoming an undefined status.

A review found that the constructor was checking membership with JavaScript's **in** operator. That looks reasonable until the vocabulary is represented by an ordinary object.

## The prototype chain was part of the lookup

A frozen object still inherits from Object.prototype. The expression **'toString' in ERROR_CODES** therefore returns true even though toString is not one of the declared error codes. The same applies to names such as constructor and hasOwnProperty.

The constructor accepted the inherited name, then looked it up in the separate status map. That map had no corresponding entry, so the resulting AppError could carry an undefined HTTP status. A supposedly closed vocabulary was not actually closed.

The fix was an own-property check with **Object.hasOwn(ERROR_CODES, code)**. That asks the question the contract intended: was this key declared directly in the vocabulary?

## The regression test proves the old code was wrong

The new test constructs an AppError using an inherited Object.prototype name and asserts that the constructor throws. The progress note records that the test was run against the old implementation and failed there, then passed after the fix.

That is stronger than a test that merely exercises the new code. It demonstrates that the regression test distinguishes the defective behavior from the corrected one.

## Why this belongs at the boundary

The error vocabulary is not a convenience map. It defines the public failure contract shared by routes, services, middleware, and clients. A malformed code should never make it as far as an HTTP response.

The correction is small, but the underlying lesson generalizes: when a JavaScript object is being used as a set of allowed keys, prototype inheritance is not part of the allowed vocabulary. Use an own-property check or a data structure whose membership semantics match the contract.

## Evidence trail

- [AppError implementation at the reviewed revision](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/backend/src/middleware/AppError.js)
- [Regression test for inherited property names](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/backend/tests/middleware/AppError.test.js)
- [Progress log: prototype-chain bug and corrective test](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)
- [Backend foundation commit](https://github.com/Mystify7777/shopstock/commit/1eaa75d717f222504bd71f5447b9a577b66350b9)

## Status

The current source uses the own-property check. This chapter documents a corrected defect, not an open issue.
