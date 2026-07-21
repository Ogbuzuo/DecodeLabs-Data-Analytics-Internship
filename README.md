# Data Cleaning Change Log

**Project 1:** Data Cleaning & Preparation  
**Dataset:** `Dataset_for_Data_Analytics.xlsx`  
**Date:** July 21, 2026[cite: 1]  

---

## Dataset Summary
- **Total Records:** 1,200 rows, 14 columns[cite: 1]
- **Scope:** E-commerce order data covering Order ID, Date, Customer ID, Product, Quantity, Unit Price, Shipping Address, Payment Method, Order Status, Tracking Number, Items in Cart, Coupon Code, Referral Source, and Total Price[cite: 1].

---

## Change Log

| Change ID | Description | Impact | Status |
| :--- | :--- | :--- | :--- |
| **CR001** | Identified missing values in `CouponCode` column and replaced nulls with `"No Coupon"` placeholder | 309 records updated (25.75% of dataset) | Resolved |
| **CR002** | Audited `OrderID` column for duplicate values using Group By / Count | 0 duplicates found across 1,200 rows | Verified |
| **CR003** | Audited full rows for exact duplicates | 0 duplicate rows found | Verified |
| **CR004** | Verified `Date` column formatting and type consistency | 0 formatting errors found; all dates valid and in consistent Date type | Verified |
| **CR005** | Verified `TrackingNumber` column for duplicate values | 0 duplicates found across 1,200 rows | Verified |
| **CR006** | Checked categorical columns (`Product`, `PaymentMethod`, `OrderStatus`, `ReferralSource`) for inconsistent labeling/spelling | 0 inconsistencies found; values already standardized | Verified |
| **CR007** | Checked `TotalPrice` against $Quantity \times UnitPrice$ for calculation errors | No discrepancies beyond floating-point rounding noise (<0.00001) | Verified |

---

## Verification Summary

| Check | Result |
| :--- | :--- |
| **Duplicate unique identifiers (`OrderID`)** | 0% error rate |
| **Incorrectly formatted dates** | 0% error rate |

---
*Prepared by Blessing Ogbuzuo | DecodeLabs Data Analytics Internship, Batch 2026*
