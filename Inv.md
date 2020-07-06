# Brands
## Create an Order
***
* Endpoint: /api/new_order
* Method: post
* Response:
```
  {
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
  }
```
### Payload
```
    {
	"customer_id": 2,
        "product_id": "205-0962-FRE-FOU-GA",
        "repayment_duration_id": 2,
        "repayment_cycle_id": 3,
        "business_type_id": 1,
        "status_id": 1,
        "branch_id": 1,
        "down_payment": 15000,
        "custom_date": 23
    }
```
