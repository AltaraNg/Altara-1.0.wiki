## Create an Order
***
* Endpoint: /api/new_order
* Method: POST
* Payload:
```
  {
    "customer_id": 50,
    "inventory_id": 1,
    "repayment_duration_id": 1,
    "repayment_cycle_id": 3,
    "business_type_id": 1,
    "branch_id": 5,
    "down_payment": 5000,
    "custom_date": 31,
    "repayment": 45000,
    "product_price": 50000,
    "payment_type_id": 1,
    "payment_method_id":3
}
```
* Response:
```
{
    "status": "success",
    "data": {
        "order_number": "AT5F2941C849",
        "product_id": 1,
        "repayment_duration": "three_months",
        "repayment_cycle": "custom",
        "business_type": "Altara Credit Products",
        "status": "Pending",
        "branch": "Challenge",
        "product_price": 50000,
        "down_payment": 5000,
        "repayment": 45000,
        "custom_date": 31,
        "amortization": [
            {
                "id": 74,
                "new_order_id": 9,
                "expected_payment_date": "2020-08-31",
                "actual_payment_date": null,
                "expected_amount": 15000,
                "actual_amount": 0,
                "created_at": "2020-08-04 11:08:56",
                "updated_at": "2020-08-04 11:08:56"
            },
            {
                "id": 75,
                "new_order_id": 9,
                "expected_payment_date": "2020-09-30",
                "actual_payment_date": null,
                "expected_amount": 15000,
                "actual_amount": 0,
                "created_at": "2020-08-04 11:08:56",
                "updated_at": "2020-08-04 11:08:56"
            },
            {
                "id": 76,
                "new_order_id": 9,
                "expected_payment_date": "2020-10-31",
                "actual_payment_date": null,
                "expected_amount": 15000,
                "actual_amount": 0,
                "created_at": "2020-08-04 11:08:56",
                "updated_at": "2020-08-04 11:08:56"
            }
        ]
    },
    "message": "Order Successfully Created"
}
```

## Get an Order
***
* Endpoint: /api/new_order/{new_order_id}
* Method: GET
* Response:
```
{
    "status": "success",
    "data": {
        "order_number": "AT5F2941C849",
        "product_id": 1,
        "repayment_duration": "three_months",
        "repayment_cycle": "custom",
        "business_type": "Altara Credit Products",
        "status": "Pending",
        "branch": "Challenge",
        "product_price": 50000,
        "down_payment": 5000,
        "repayment": 45000,
        "custom_date": 31,
        "amortization": [
            {
                "id": 74,
                "new_order_id": 9,
                "expected_payment_date": "2020-08-31",
                "actual_payment_date": null,
                "expected_amount": 15000,
                "actual_amount": 0,
                "created_at": "2020-08-04 11:08:56",
                "updated_at": "2020-08-04 11:08:56"
            },
            {
                "id": 75,
                "new_order_id": 9,
                "expected_payment_date": "2020-09-30",
                "actual_payment_date": null,
                "expected_amount": 15000,
                "actual_amount": 0,
                "created_at": "2020-08-04 11:08:56",
                "updated_at": "2020-08-04 11:08:56"
            },
            {
                "id": 76,
                "new_order_id": 9,
                "expected_payment_date": "2020-10-31",
                "actual_payment_date": null,
                "expected_amount": 15000,
                "actual_amount": 0,
                "created_at": "2020-08-04 11:08:56",
                "updated_at": "2020-08-04 11:08:56"
            }
        ]
    },
    "message": "Order retrieved successfully"
}
```

# Get all business types
***
* Endpoint: /api/business_type
* Method: get
* Response: `{
    "status": "success",
    "data": [
            {
                "id": 1,
                "name": "Altara Credit Products",
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
            {
                "id": 2,
                "name": "Altara Pay Products",
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
            {
                "id": 3,
                "name": "Altara Pay Cash Loan",
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
            {
                "id": 4,
                "name": "Altara Credit Cash Loan",
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            }
        ],
    "message": "Order retrieved successfully"
}`

# Get all down payment rates
***
* Endpoint: /api/down_payment_rate
* Method: get
* Response: `{
    "status": "success",
    "data": [
            {
                "id": 1,
                "name": "zero",
                "percent": 0,
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
            {
                "id": 2,
                "name": "twenty",
                "percent": 20,
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
            {
                "id": 3,
                "name": "forty",
                "percent": 40,
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
        ],
    "message": "Order retrieved successfully"
}`


# Get all repayment duration
***
* Endpoint: /api/repayment_duration
* Method: get
* Response: `{
    "status": "success",
    "data": [
            {
                "id": 1,
                "name": "three_months",
                "value": "90",
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
            {
                "id": 2,
                "name": "six_months",
                "value": "180",
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
        ],
    "message": "Order retrieved successfully"
}`

# Get all repayment cycles
***
* Endpoint: /api/repayment_cycle
* Method: get
* Response: `{
    "status": "success",
    "data": [
            {
                "id": 1,
                "name": "bi_monthly",
                "value": "14",
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
            {
                "id": 2,
                "name": "monthly",
                "value": "28",
                "status": 1,
                "created_at": "2020-06-23 04:31:04",
                "updated_at": "2020-06-23 04:31:04"
            },
        ],
    "message": "Order retrieved successfully"
}`

## Preview Amortization
***
* Endpoint: /amortization/preview
* Method: POST
* Payload:
```
  {
    "customer_id": 5,
    "product_id": 1,
    "repayment_duration_id": 1,
    "repayment_cycle_id": 3,
    "business_type_id": 1,
    "product_price": 10000,
    "repayment": 8000,
    "down_payment": 2000,
    "custom_date": 31
}
```
* Response:
```
{
    "status": "success",
    "data": [
        {
            "expected_payment_date": "2020-08-31 11:01:58",
            "expected_amount": 2666.6666666666665
        },
        {
            "expected_payment_date": "2020-09-30 11:01:58",
            "expected_amount": 2666.6666666666665
        },
        {
            "expected_payment_date": "2020-10-31 11:01:58",
            "expected_amount": 2666.6666666666665
        }
    ],
    "message": "Requested action is successfully performed"
}
```

