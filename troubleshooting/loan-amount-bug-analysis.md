# Loan Amount Bug Analysis

## Issue

Loan amount displayed in the dashboard did not match database value.

---

## Investigation

1. Verified loan data in `loan_transaction`
2. Checked API response `/loan-summary`
3. Reviewed stored procedure `sp_generate_loan_summary`

---

## Root Cause

Stored procedure rounded loan amount incorrectly due to numeric data type mismatch.

---

## Resolution

Updated stored procedure logic to correct data type conversion.