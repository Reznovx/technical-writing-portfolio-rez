# Stored Procedure Documentation

## Procedure Name

sp_validate_customer_loan

---

## Purpose

Validates whether a customer is eligible to apply for a loan.

---

## Input Parameters

| Parameter | Type | Description |
|----------|------|-------------|
| @order_id | VARCHAR(10) | Unique identifier of the order |

---

## Processing Steps

1. Retrieve customer credit score
2. Check active loan records
3. Evaluate eligibility rules
4. Return eligibility status

---

## Output Result

| Result | Description |
|------|-------------|
| ELIGIBLE | Customer is eligible |
| NOT_ELIGIBLE | Customer not eligible |