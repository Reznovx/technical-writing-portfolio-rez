# Loan Application Validation Workflow

This document describes how the system processes loan application data.

---

## Step 1 — User Submission

User submits the loan application form through the internal system.

---

## Step 2 — System Validation

The system validates submitted data based on:

- Required field validation
- Customer identity verification
- Loan eligibility rules

---

## Step 3 — Database Processing

Validated data is stored in the **Loan Application** table.

Stored procedures are triggered to process eligibility rules.

---

## Step 4 — Eligibility Evaluation

System evaluates:

- Customer credit score
- Existing loan records
- Loan amount threshold

---

## Step 5 — Result Generation

| Status | Description |
|------|-------------|
| Approved | Loan application accepted |
| Pending Review | Requires manual review |
| Rejected | Application rejected |