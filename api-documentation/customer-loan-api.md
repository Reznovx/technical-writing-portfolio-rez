# Customer Loan API

## Method

GET

## Endpoint

`GET /api/v1/customer/loan`

## Description

Retrieves loan information associated with a specific Order ID.

---

## Request Parameters

| Parameter | Type | Required | Description |
|----------|------|----------|-------------|
| order_id | VARCHAR(10) | yes | Unique identifier of the order |

### Example Request

`GET /api/v1/customer/loan?order_id=BGRCX10213`

---

## Example Response

```json
{
  "order_id": "BGRCX10213",
  "loan_number": "LN-99213",
  "loan_amount": 15000000,
  "loan_status": "ACTIVE"
}
```

## Error Response

```json
{
  "error_code": "404",
  "message": "Customer not found"
}
```


