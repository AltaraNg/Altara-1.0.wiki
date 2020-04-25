# Get Payment List
***
* Endpoint: /api/payment
* Method: Get
* Response: `{
    "status": "success",
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 1,
                "payment_number": "PM5EA0C807EC",
                "type": "Downpayment",
                "method": "Cash",
                "amount": 5500,
                "date": "2020-04-21 10:21:15",
                "comment": {
                    "id": 1,
                    "commentable_id": 0,
                    "commentable_type": "App\\Payment",
                    "comment": "Clear comment",
                    "created_at": "2020-04-21 10:20:15",
                    "updated_at": "2020-04-21 10:20:15"
                }
            }
        ],
        "first_page_url": "http://localhost:7070/api/payment?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://localhost:7070/api/payment?page=1",
        "next_page_url": null,
        "path": "http://localhost:7070/api/payment",
        "per_page": 15,
        "prev_page_url": null,
        "to": 4,
        "total": 4
    },
    "message": "Requested action is successfully performed"
}`
* query: `{'branch_id' : 3}`(Optional)

# Log a Payment
***
* Endpoint: /api/payment
* Method: post
* Response: `{
    "status": "success",
    "data": {
        "id": 1,
        "payment_number": "PM5EA0C807EC",
        "type": "Downpayment",
        "method": "Card",
        "amount": 5500,
        "date": "2020-04-22 20:55:04",
        "comment": {
            "id": 1,
            "commentable_id": 0,
            "commentable_type": "App\\Payment",
            "comment": "Clear comment",
            "created_at": "2020-04-21 10:20:15",
            "updated_at": "2020-04-21 10:20:15"
        }
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
	"amount": 5500,
	"customer_id": 8,
	"payment_type_id": 1,
	"payment_method_id":1,
	"comment": "Clear comment"
}`

# Update a logged Payment
***
* Endpoint: /api/payment/{id}
* Method: put
* Response: `{
    "status": "success",
    "data": {
        "id": 1,
        "payment_number": "PM5EA0C807EC",
        "type": "Downpayment",
        "method": "Card",
        "amount": 500500,
        "date": "2020-04-22 20:55:04",
        "comment": {
            "id": 1,
            "commentable_id": 0,
            "commentable_type": "App\\Payment",
            "comment": "Clear comment",
            "created_at": "2020-04-21 10:20:15",
            "updated_at": "2020-04-21 10:20:15"
        }
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
	"amount": 500500,
	"customer_id": 8,
	"payment_type_id": 1,
	"payment_method_id":1,
	"comment": "Update comment"
}`


# Get Payment Reconciliation List
***
* Endpoint: /api/payment-reconcile
* Method: Get
* Response: `{
    "status": "success",
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 2,
                "reconcile_number": "RE5EA2B64B0F",
                "branch_id": 1,
                "total": 7303,
                "cash_at_hand": null,
                "deposited": null,
                "date": "2020-04-24 00:00:00",
                "created_at": "2020-04-24 09:50:03",
                "updated_at": "2020-04-24 10:35:38",
                "comment": {
                    "id": 4,
                    "commentable_id": 2,
                    "commentable_type": "App\\PaymentReconcile",
                    "comment": "Update for Reconcile",
                    "created_at": "2020-04-24 09:50:03",
                    "updated_at": "2020-04-24 09:50:03"
                }
            }
        ],
        "first_page_url": "http://localhost:7070/api/payment-reconcile?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://localhost:7070/api/payment-reconcile?page=1",
        "next_page_url": null,
        "path": "http://localhost:7070/api/payment-reconcile",
        "per_page": 15,
        "prev_page_url": null,
        "to": 1,
        "total": 1
    },
    "message": "Requested action is successfully performed"
}`
* query: `{'branch_id' : 3}`(Optional)



# Update a Reconciled Payment
***
* Endpoint: /api/payment-reconcile/{id}
* Method: put
* Response: `{
    "status": "success",
    "data": {
        "id": 1,
        "reconcile_number": "RE5EA2AE2DA0",
        "branch_id": 2,
        "total": 100001665,
        "cash_at_hand": 200000,
        "deposited": 35500,
        "date": "2020-04-24 00:00:00",
        "created_at": "2020-04-24 09:15:25",
        "updated_at": "2020-04-24 10:42:21",
        "comment": {
            "id": 3,
            "commentable_id": 1,
            "commentable_type": "App\\PaymentReconcile",
            "comment": "Update for Reconcile",
            "created_at": "2020-04-24 09:40:47",
            "updated_at": "2020-04-24 09:43:02"
        },
        "payments": [
            {
                "id": 1,
                "payment_number": "PM5EA2AFCDDB",
                "type": "Repayments",
                "method": "direct-debit",
                "amount": 100000015,
                "date": "2020-04-24 09:22:21",
                "comment": {
                    "id": 1,
                    "commentable_id": 1,
                    "commentable_type": "App\\Payment",
                    "comment": "Check for the update",
                    "created_at": "2020-04-24 09:22:21",
                    "updated_at": "2020-04-24 09:22:21"
                }
            }
        ]
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
	"cash_at_hand": 2000,
	"deposited": 15500,
	"comment": "Update comment"
}`


# Get Payment Type
***
* Endpoint: /api/payment-type
* Method: Get
* Response: `
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "type": "Downpayment",
            "created_at": "2020-04-22 22:05:58",
            "updated_at": "2020-04-22 22:05:58"
        }
    ],
    "message": "Requested action is successfully performed"
}`
