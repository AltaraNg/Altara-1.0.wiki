# Create an Order
***
* Endpoint: /api/new_order
* Method: post
* Response: `{
    "status": "success",
    "data": {
        "order_number": "PM5EF05BC71F",
        "product_id": "205-0962-FRE-FOU-GA",
        "repayment_duration": "three_months",
        "repayment_cycle": "custom",
        "business_type": "Altara Credit Products",
        "status": "Approved",
        "branch": "Ikoyi",
        "product_price": 69000,
        "down_payment": 15000,
        "repayment": 54000,
        "custom_date": 23,
        "amortization": [
            {
                "id": 97,
                "new_order_id": 30,
                "expected_payment_date": "2020-07-23",
                "actual_payment_date": null,
                "expected_amount": 18000,
                "actual_amount": 0,
                "created_at": "2020-06-22 07:20:39",
                "updated_at": "2020-06-22 07:20:39"
            },
            {
                "id": 98,
                "new_order_id": 30,
                "expected_payment_date": "2020-08-23",
                "actual_payment_date": null,
                "expected_amount": 18000,
                "actual_amount": 0,
                "created_at": "2020-06-22 07:20:39",
                "updated_at": "2020-06-22 07:20:39"
            },
            {
                "id": 99,
                "new_order_id": 30,
                "expected_payment_date": "2020-09-23",
                "actual_payment_date": null,
                "expected_amount": 18000,
                "actual_amount": 0,
                "created_at": "2020-06-22 07:20:39",
                "updated_at": "2020-06-22 07:20:39"
            }
        ]
    },
    "message": "Order Successfully Created"
}`
* Payload: `{
	"customer_id": 2,
        "product_id": "205-0962-FRE-FOU-GA",
        "repayment_duration_id": 2,
        "repayment_cycle_id": 3,
        "business_type_id": 1,
        "status_id": 1,
        "branch_id": 1,
        "down_payment": 15000,
        "custom_date": 23
}`

# Get an Order
***
* Endpoint: /api/new_order/{new_order_id}
* Method: get
* Response: `{
    "status": "success",
    "data": {
        "order_number": "PM5EECDF3E8D",
        "product_id": "205-0962-FRE-FOU-GA",
        "repayment_duration": "six_months",
        "repayment_cycle": "custom",
        "business_type": "Altara Credit Products",
        "status": "Approved",
        "branch": "Ikoyi",
        "product_price": 69000,
        "down_payment": 15000,
        "repayment": 54000,
        "custom_date": 23,
        "amortization": [
            {
                "id": 85,
                "new_order_id": 28,
                "expected_payment_date": "2020-07-23",
                "actual_payment_date": null,
                "expected_amount": 9000,
                "actual_amount": 0,
                "created_at": "2020-06-19 15:52:30",
                "updated_at": "2020-06-19 15:52:30"
            },
            {
                "id": 86,
                "new_order_id": 28,
                "expected_payment_date": "2020-08-23",
                "actual_payment_date": null,
                "expected_amount": 9000,
                "actual_amount": 0,
                "created_at": "2020-06-19 15:52:30",
                "updated_at": "2020-06-19 15:52:30"
            },
            {
                "id": 87,
                "new_order_id": 28,
                "expected_payment_date": "2020-09-23",
                "actual_payment_date": null,
                "expected_amount": 9000,
                "actual_amount": 0,
                "created_at": "2020-06-19 15:52:30",
                "updated_at": "2020-06-19 15:52:30"
            },
        ]
    },
    "message": "Order retrieved successfully"
}`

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
    "product_id": "205-0962-FRE-FOU-GA",
    "repayment_duration_id": 1,
    "repayment_cycle_id": 3,
    "business_type_id": 1,
    "status_id": 1,
    "branch_id": 2,
    "down_payment": 10000,
    "custom_date": 27
}
```
* Response:
```
{
    "status": "success",
    "data": [
        {
            "expected_payment_date": "2020-08-27 17:10:25",
            "expected_amount": 19666.666666666668
        },
        {
            "expected_payment_date": "2020-09-27 17:10:25",
            "expected_amount": 19666.666666666668
        },
        {
            "expected_payment_date": "2020-10-27 17:10:25",
            "expected_amount": 19666.666666666668
        }
    ],
    "message": "Requested action is successfully performed"
}
```

