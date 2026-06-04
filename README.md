# Evershop Website Testing Project

## Overview

This project focuses on Software Quality Assurance (SQA) testing of the Evershop demo e-commerce platform. The objective was to evaluate the functionality, usability, and reliability of the application's Search, Cart, and Checkout modules through manual testing and API testing.

The project includes:

* Test Case Design
* Test Case Execution
* API Testing
* UI Testing
* Defect Identification
* Test Reporting

---

## Project Information

**Application Under Test (AUT):**
https://demo.evershop.io/

**Testing Type:**

* Manual Testing
* Functional Testing
* API Testing
* UI Testing
* Defect Reporting

**Tester:**
Ananna Ayshi Rozario

---

## Project Structure

```text
├── Assignment-Project01.xlsx
│   ├── Test Scenarios
│   ├── Test Cases
│   ├── Bug Reports
│
├── Test Case Execution Report.pdf
│
├── API & UI Test Report.pdf
│
└── README.md
```

---

## Modules Tested

### Search Functionality

The following search-related features were tested:

* Search suggestions
* Search history
* Search filters
* Product search by attributes
* Empty search handling
* Invalid product searches
* Search result display
* Search response speed

### Cart Functionality

* Add product to cart
* Update product quantity
* Remove product from cart

### Checkout Functionality

* Shipping options
* Billing information
* Coupon validation
* User interaction flow

---

## API Testing

The following API endpoints were tested:

| Method | Endpoint         | Result                             |
| ------ | ---------------- | ---------------------------------- |
| GET    | Search Products  | Passed                             |
| POST   | Add Cart Item    | Passed                             |
| PATCH  | Update Cart Item | Passed                             |
| DELETE | Remove Cart Item | Failed (500 Internal Server Error) |

### API Testing Objectives

* Validate response status codes
* Verify JSON structure
* Confirm data integrity
* Test CRUD operations
* Check error handling behavior

---

## Test Case Execution Summary

| Total Test Cases | Passed | Failed |
| ---------------- | ------ | ------ |
| 10               | 5      | 5      |

### Passed Test Cases

* Special Character Search
* Search by Product Fields
* Empty Search Handling
* Invalid Product Search
* Search Response Speed

### Failed Test Cases

* Search Suggestions
* Search History
* Search Filters
* Product Display Limit
* Product Sorting Logic

---

## UI Defects Identified

### High Severity

* Shipping method clickable only on text
* Billing address section not clickable
* Cart not found warning despite valid inputs
* Express shipping selected automatically

### Medium Severity

* Search box visibility issue
* Missing guidance for minimum search keyword
* Warning popup does not auto-dismiss

### Low Severity

* Search result dropdown width issue
* Coupon warning popup color issue

---

## Key Findings

### Functional Issues

* Search suggestions appear only after multiple characters.
* Search history functionality is missing.
* Search filters are not visible.
* Product sorting mechanism is not implemented.
* Pagination/display limit does not follow expected behavior.

### API Issues

* DELETE endpoint returns Internal Server Error (500).
* Error handling requires improvement for failed requests.

### UI Issues

* Several checkout interactions are not user-friendly.
* Clickable areas should be expanded for better usability.
* Validation and warning messages require better visual design.

---

## Tools Used

### Testing Tools

* Browser Developer Tools
* Postman
* Manual Testing Techniques

### Documentation Tools

* Microsoft Excel
* PDF Reports
* GitHub

---

## Recommendations

1. Implement search history functionality.
2. Display search suggestions after the first character input.
3. Enable and verify search filters.
4. Add proper sorting options.
5. Fix DELETE API endpoint error handling.
6. Improve checkout page usability.
7. Enhance user feedback and validation messages.
8. Improve pagination and product display controls.

---

## Conclusion

The testing process successfully identified several functional, API, and UI-related defects within the Evershop application. While core search and cart operations are partially functional, improvements are needed in search usability, filtering mechanisms, sorting logic, checkout interactions, and API error handling.

The findings and recommendations provided in this project can help improve application quality, user experience, and overall system reliability.

---

## Repository Contents

* Test Case Design
* Test Execution Report
* API Testing Report
* UI Testing Report
* Defect Analysis
* Recommendations for Improvement

**Project Type:** Software Quality Assurance (SQA)

**Domain:** E-Commerce Web Application Testing
