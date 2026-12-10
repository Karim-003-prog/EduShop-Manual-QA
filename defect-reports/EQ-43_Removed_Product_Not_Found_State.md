# EQ-43 — Opening a removed product doesn't return a clean "Not found " state.

- User Story: EQ-17
- Linked test: EQ-T24
- Status: TO DO
- Date: 2026-12-10
- Preconditions: Log in with an admin account
- Test data: Design Patterns book, ID: 11

## Steps to reproduce
1. Select a specific product and open it.
2. Save the URL and the product's ID.
3. Go to the Admin dashboard.
4. Delete the product.
5. Open a new tab and put the same URL for that product.

## Expected Result
The system should display a clean not found state.

## Actual Result
The system displayed a broken page not a "Not Found" state.

Related API check returned 404 Not Found (tester reported). Severity and priority not supplied.
