# Product Catalog API Test Cases

Epic: Product Catalog & Discovery  
Story: Search and Filter Products  
Endpoint: `GET /api/product` (public; no authentication required)

Sources: EduShop Test Backlog, Search and filter products; EduShop API Reference, Product endpoints.

## AC-02 — Verify case-insensitive category filtering

**Preconditions:** API available; Electronics contains products.

**Steps:** Send the following requests and compare returned product IDs and total counts (all other parameters unchanged).

- `GET /api/product?Category=Electronics`
- `GET /api/product?Category=electronics`
- `GET /api/product?Category=ELECTRONICS`

**Expected:** HTTP 200 for each request; identical matching product sets regardless of case. Compare all pages if necessary.

## AC-03 — Verify inclusive minimum and maximum price filters

**Preconditions:** API available; products exist at both boundary prices to verify inclusion.

**Steps:** Send `GET /api/product?MinPrice=42&MaxPrice=519`. Inspect returned prices and verify boundary products are included; check all pages if necessary.

**Expected:** HTTP 200; matching products within the inclusive range 42–519, including products priced exactly 42 and 519, and no out-of-range products.

## AC-04 — Verify sorting in both directions

**Preconditions:** API available; products with distinguishable names, prices and creation timestamps. Keep filters and pagination consistent across requests.

**Steps and expected order:**

| Query string | Expected order |
|---|---|
| `SortBy=name&SortDescending=false` | Name ascending |
| `SortBy=name&SortDescending=true` | Name descending |
| `SortBy=price&SortDescending=false` | Price ascending |
| `SortBy=price&SortDescending=true` | Price descending |
| `SortBy=created&SortDescending=false` | Oldest to newest |
| `SortBy=created&SortDescending=true` | Newest to oldest |

Send each query to `GET /api/product`. Verify HTTP 200 and the actual ordering of the relevant field across results. Equal sort keys need not reverse order unless a tie-break rule is specified.
