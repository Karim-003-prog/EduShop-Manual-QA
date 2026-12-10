# View product detail — API test cases (EQ-17)

## Opening a removed product's detail page returns a clean “not found” state, not a broken page.

- Method: GET
- Endpoint: `/api/product/{id}`
- Authentication: None
- Path parameter: `id` (integer)
- Preconditions: A previously existing product has been removed; API is available.
- Test data: Removed product ID. Exact ID used in Postman was not confirmed (UI test used 11).

| Step | Test Data | Expected Result |
|---|---|---|
| 1. Send a GET request for the removed product ID. | `/api/product/{id}` | HTTP 404 Not Found; API reference specifies `Product not found.` |

UI error handling is covered separately by EQ-T24.
