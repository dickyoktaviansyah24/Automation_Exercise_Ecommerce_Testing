# Test Cases

Status: Not Run / Pass / Fail / Blocked

| ID | Module | Scenario and steps | Expected result | Priority | Status |
|---|---|---|---|---|---|
| TC01 | Register | Sign up with new name and email, complete all required fields | Account is created | High | Not Run |
| TC02 | Register | Sign up with an already registered email | Rejected with error message | High | Not Run |
| TC03 | Register | Leave name empty, submit | Form is not submitted | Medium | Not Run |
| TC04 | Register | Enter email without "@" | Invalid email warning | Medium | Not Run |
| TC05 | Register | Leave a required account field empty (e.g. password) | Field is flagged, no account created | High | Not Run |
| TC06 | Register | Enter only spaces as name | Input is rejected | Low | Not Run |
| TC07 | Login | Log in with valid email and password | User is logged in, name is shown | High | Not Run |
| TC08 | Login | Valid email, wrong password | Error message, not logged in | High | Not Run |
| TC09 | Login | Unregistered email | Error message, not logged in | High | Not Run |
| TC10 | Login | Submit with empty fields | Form is not submitted | Medium | Not Run |
| TC11 | Login | Log out after logging in | Session ends, login page is shown | High | Not Run |
| TC12 | Login | Log out, then press browser Back and refresh | User remains logged out | Medium | Not Run |
| TC13 | Search | Search an existing product name | Matching products are shown | High | Not Run |
| TC14 | Search | Search a partial keyword | Relevant products are shown | Medium | Not Run |
| TC15 | Search | Search with different letter case | Same results regardless of case | Low | Not Run |
| TC16 | Search | Search a nonexistent product | Empty result with clear message | Medium | Not Run |
| TC17 | Search | Search with empty keyword | No error; all products or a prompt is shown | Low | Not Run |
| TC18 | Search | Search special characters such as @#$% | No crash, empty result | Low | Not Run |
| TC19 | Cart | Add one product from the product list | Product appears in cart with correct price | High | Not Run |
| TC20 | Cart | Add two different products | Both appear with correct totals | High | Not Run |
| TC21 | Cart | Add the same product twice | Quantity is 2, total is correct | High | Not Run |
| TC22 | Cart | Set quantity to 4 on product detail page, add to cart | Cart quantity is 4 | Medium | Not Run |
| TC23 | Cart | Set quantity to 0 or -1, add to cart | Input is rejected | Medium | Not Run |
| TC24 | Cart | Remove a product | Product is removed from cart | High | Not Run |
| TC25 | Cart | Add product, refresh the page | Cart content remains | Medium | Not Run |
| TC26 | Checkout | Proceed to checkout while logged out | User is asked to log in or register | High | Not Run |
| TC27 | Checkout | Check address and order summary while logged in | Data matches account and cart | High | Not Run |
| TC28 | Checkout | Place order with dummy payment data | Order confirmation is shown | High | Not Run |
| TC29 | Checkout | Submit payment with empty fields | Payment is not processed | High | Not Run |
| TC30 | Checkout | Enter letters as card number and expiry | Input is rejected | Medium | Not Run |
