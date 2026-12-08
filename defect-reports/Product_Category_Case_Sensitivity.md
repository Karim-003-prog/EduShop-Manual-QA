# Category filtering is case-sensitive

- Component: Product API
- Related acceptance criterion: AC-02 — Search and Filter Products
- Type: Functional
- Severity: Medium (proposed)
- Priority: Medium (proposed)
- Status: Open (proposed; not filed in a tracker)
- Reported date: 2026-12-08
- Environment/build: Not recorded

## Preconditions

The API is available and an existing category contains products.

## Steps to reproduce

1. In Postman, send `GET /api/product?Category=Electronics`.
2. Repeat with `Category=electronics`.
3. Repeat with `Category=ELECTRONICS`.
4. Compare matching product IDs and total counts, keeping other parameters unchanged.

## Expected result

All three requests return the same matching products regardless of letter case, as required by AC-02.

## Actual result

The tester reported that category filtering is case-sensitive and marked AC-02 as failed. The API Reference also documents case-sensitive exact matching as the current implementation, which conflicts with the intended backlog behavior.

## Evidence and limitations

An earlier supplied response for `Category=SPORTS` returned HTTP 200 with empty items and totalCount 0. Complete comparison responses for the three Electronics variants are not available; attach them to strengthen reproduction evidence. No root cause is asserted.
