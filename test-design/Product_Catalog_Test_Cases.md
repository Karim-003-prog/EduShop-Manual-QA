# Product Catalog — UI Test Cases

Source: Zephyr export. Execution outcomes are tester-reported; Draft is the test-case lifecycle status. Credentials are redacted.

## EQ-T17 — Verify that only active products appear

**Jira Story:** EQ-15

**Preconditions:**

    * The system contains at least one active product.
    * The system contains at least one removed (inactive) product.

**Reported execution:** PASS — Removed product was not displayed in listings.

**Steps:**

1. Log in with valid admin credentials.
2. Go to the Products page in the admin panel.
3. Delete a specific product.
4. Log in with valid user credentials.
5. Search for the removed product.

**Test data:** Appropriate test account credentials (redacted).

**Expected result:** The system shouldn’t display the removed product in any listing.

## EQ-T18 — Verify that each product card shows the name, price, the discounted price when a discount applies, an image, and the average review rating.

**Jira Story:** EQ-15

**Preconditions:**

- Have at least one product to check

**Reported execution:** PASS — Product cards displayed required information and applicable discounted price.

**Steps:**

1. Log in with valid credentials.

   2.  Verify that all product cards have a name, a price, a discounted
      price when a discount applies, an image, and the average review
      rating.

**Test data:** Appropriate test account credentials (redacted).

**Expected result:** Each product cards have a name, price, the discounted price when a discount 
applies, an image, and the average review rating.

## EQ-T19 — Verify that the pages are paginated with 12  requests per page.

**Jira Story:** EQ-15

**Preconditions:**

Browser DevTools (Network tab) is open.

**Reported execution:** PASS — Storefront requested pageSize=12 and pagination behaved as expected.

**Steps:**

1. Open inspect

   2. Open the Pagination request 

   3. Check the (PageSize)

**Test data:** Not specified in export.

**Expected result:** The storefront should request 12 products per page, display a maximum of 12 
products on each page, and allow navigation between available pages.
