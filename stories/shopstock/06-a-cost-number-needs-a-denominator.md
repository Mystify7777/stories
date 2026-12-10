# Chapter 6: A Cost Number Needs a Denominator

A product can have 35 units on hand while only 30 of them have a recorded purchase cost. Displaying one average cost without saying what it covers would imply a completeness the data does not have.

ShopStock's cost model is deliberately modest. It is a shop-facing reference, not an accounting inventory valuation system. Stock additions may record a cost per unit. The application can calculate the latest known cost and an average over units with recorded cost, while keeping units with unknown cost visible as unknown.

The distinction matters: an average over 30 costed units is not automatically the average cost of all 35 units.

## Coverage is part of the value

The cost summary classifies coverage as complete, partial, or none. A complete average can describe all current stock. A partial average must identify how many units it covers. With no recorded cost, the system must not manufacture an average.

The latest known cost can be used as an estimate for units whose cost is unknown, but it must remain labelled as an estimate. It does not become historical fact merely because a calculation needs a number.

The product-form work carries this distinction into pricing. The suggested price is calculated from the exact average of recorded-cost units, not from a rounded display value and not from an estimated cost substituted for missing history. The latest cost is presented only as an estimate for units without a known cost.

## Precision and malformed data

The implementation also had to distinguish floating-point noise from a real missing-cost quantity. A fixed precision tolerance handles equivalent decimal sums such as 0.1 + 0.2 and 0.3. A tolerance that grows with total quantity would be dangerous: at very large quantities it could hide a meaningful fractional shortfall.

The review hardened the summary boundary further. Counts must be present, finite, non-negative, and consistent with the declared coverage state. A malformed or contradictory summary is treated as no usable cost information rather than being allowed to generate a confident-looking price.

This is an example of a UI feature forcing a domain question into the open: before showing a derived number, the application must know what source data the number actually represents.

## The product boundary

The PRD explicitly avoids FIFO/LIFO or formal weighted-average-cost accounting. The average known cost is a practical shop metric. That limitation is not a missing implementation detail; it is a product constraint.

## Evidence trail

- [Product form rules and cost-summary implementation](https://github.com/Mystify7777/shopstock/commit/6b271e1f40016d42eaa7e208b5c076e4a040f1c7)
- [Progress log: #33A slice 4a cost coverage and pricing rules](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)
- [Architecture and product requirements](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/ARCHITECTURE.md)
- [PRD](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PRD.md)

## Limits

The implementation records and summarizes costs supplied with stock additions. It does not prove the correctness of supplier invoices, taxes, margins in a formal accounting sense, or inventory valuation for financial statements.
