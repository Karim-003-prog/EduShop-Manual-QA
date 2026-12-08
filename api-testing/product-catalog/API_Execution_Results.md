# Product Catalog API Execution Results

Execution date: 2026-12-08  
Tool: Postman  
Endpoint: `GET /api/product`  
Environment/build: Not recorded.

| Acceptance criterion | Tester-reported status | Actual result / evidence |
|---|---|---|
| AC-02 | FAIL | Tester reported case-sensitive category filtering. Earlier supplied response for `Category=SPORTS` showed HTTP 200, empty items and totalCount 0. Exact comparison responses for Electronics variants were not supplied. |
| AC-03 | PASS | Tester reported correct results with MinPrice=42 and MaxPrice=519. Raw response and exact boundary product evidence were not supplied. |
| AC-04 | PASS | Tester reported sorting passed. Two supplied responses support creation-date ordering if SortBy=created was used; name and price responses were not supplied. |

## AC-04 supplied response comparison

| SortDescending | Returned product IDs | Creation-date ordering |
|---|---|---|
| false | 1, 2, 3, 4, 5 | Oldest first |
| true | 2, 3, 4, 5, 1 | Oldest last |

Product 1: `2026-09-17T12:55:44.152726Z`. Products 2–5: `2026-09-17T12:55:44.152826Z`. Both responses contain five products. Equal timestamps do not require reverse ordering. Full query strings and HTTP status codes were not supplied for these responses.

## Summary

- Acceptance-criterion-level test cases: 3
- Tester-reported passed: 2
- Tester-reported failed: 1
- Tester-reported pass rate: 66.7%
- Defects documented: 1

AC-01 is outside this execution batch. The pass rate reflects tester-reported outcomes, not independently verified coverage of every sorting scenario or price boundary.
