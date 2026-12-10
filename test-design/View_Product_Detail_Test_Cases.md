# View product detail — EQ-17

## EQ-T22 — Verify that the product's page shows the description, category, current stock, and all reviews

- User Story: EQ-17
- Design Status: Draft
- Priority: Normal
- Precondition: The user should be on product's page

| Step | Test Data | Expected Result |
|---|---|---|
| 1. Open the home page.<br>2. click ''view''.<br>3. Check for description. | Product: Adjustable Dumbbells Set.<br>Description: 25kg adjustable dumbbell set with storage rack. | The product's page should display the product description. |
| 1. Open the home page.<br>2. click ''view''.<br>3. Check for category. | Product: Adjustable Dumbbells Set.<br>Category: Sports | The product's page should display the product's category. |
| 1. Open the home page.<br>2. click ''view''.<br>3. Check for current stock. | Product: Adjustable Dumbbells Set.<br>Current stock: 11 | The product's page should display the product's current stock. |
| 1. Open the home page.<br>2. click ''view''.<br>3. Check for reviews. | Product: Adjustable Dumbbells Set.<br>Reviews: "Great product". | The product's page should display the product's reviews. |

## EQ-T23 — Verify that the discounted price is correct

- User Story: EQ-17
- Design Status: Draft
- Priority: Normal
- Precondition: The user is on the home page

| Step | Test Data | Expected Result |
|---|---|---|
| 1. Navigate to the selected product page from the home page.<br>2. Check the displayed discounted price for that product. | Product: 4K Smart TV 55"<br>discount percentage: -20%<br>price before the discount: 649.99<br>price after the discount is : 519.99<br><br>Product: Introduction to Algorithms<br>discount percentage: 0%<br>price before the discount: $50<br>price after the discount is : $50 | The system should calculate the discounted price correctly. |

## EQ-T24 — Verify that opening a removed product returns a clean not found state

- User Story: EQ-17
- Design Status: Draft
- Priority: Normal
- Precondition: Log in with an admin account

| Step | Test Data | Expected Result |
|---|---|---|
| 1. Select a specific product and open it.<br>2. Save the URL and the product's ID.<br>3. Go to the Admin dashboard.<br>4. Delete the product.<br>5. Open a new tab and put the same URL for that product. | Product: Design Patterns book<br>ID: 11 | The system should display a clean not found state. |
