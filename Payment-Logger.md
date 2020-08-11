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
                "branch": "Challenge",
                "customer": {},
                "method": "Cash",
                "amount": 5500,
                "date": "2020-04-21 10:21:15",
                "comment": {
                    "commentable_id": 0,
                    "commentable_type": "App\\Payment",
                    "comment": "Clear comment"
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
* query: `{'branch' : 3, 'method' : 1, "from": "2020-04-01", "to": "2020-04-01", "date": "2020-04-01"}`(Optional)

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
        "branch": "Challenge",
        "customer": {},
        "method": "Card",
        "amount": 5500,
        "date": "2020-04-22 20:55:04",
        "comment": {
            "commentable_id": 0,
            "commentable_type": "App\\Payment",
            "comment": "Clear comment"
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

## Log a Payment
***
* Endpoint: /api/payment
* Method: POST
* Payload:
```
  {
	"model_id": 44,
	"model": "new_order",
	"amount": 3500.50,
	"payment_type_id": 2,
	"payment_method_id":1,
	"customer_id": 50
}
```
* Response:
```
    {
    "status": "success",
    "data": {
        "id": 15,
        "payment_number": "PM5F3266067D",
        "type": "Repayments",
        "branch": "Dugbe",
        "customer": {
            "id": 50,
            .......
         },
        "method": "cash",
        "amount": 3500.5,
        "date": "2020-08-11 09:33:58",
        "comment": null
    },
    "message": "Requested action is successfully performed"
}
```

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
            "commentable_id": 0,
            "commentable_type": "App\\Payment",
            "comment": "Clear comment"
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
    "data": [{
        "current_page": 1,
        "data": {
        "id": 2,
        "reconcile_number": "RE5EBAA2A566",
        "payment_method": "transfer",
        "user": "ibeanu hillary Arinze",
        "branch": "Challenge",
        "total": 5505,
        "cash_at_hand": 2055000,
        "deposited": 355000,
        "date": "2020-05-12 13:20:37",
        "comment": {
            "commentable_id": 2,
            "commentable_type": "App\\PaymentReconcile",
            "comment": "Account Balanced"
        },
        "finance": {
            "bank_statement": 150000,
            "comment": {
                "commentable_id": 1,
                "commentable_type": "App\\FinanceReconcile",
                "comment": "Rejected by finance"
            }
        }
    }],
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
* query: `{'branch' : 3, 'method' : 1, "from": "2020-04-01", "to": "2020-04-01", "date": "2020-04-01"}`(Optional)



# Reconcile Payment By show room
***
* Endpoint: /api/payment-reconcile/{id}
* Method: put
* Response: `{
    "status": "success",
    "data": {
        "id": 4,
        "reconcile_number": "RE5EBAA3AB0E",
        "payment_method": "pos",
        "user": "ibeanu hillary Arinze",
        "branch": "Ikoyi",
        "total": 1505,
        "cash_at_hand": 2055000,
        "deposited": 3550,
        "date": "2020-05-12 13:24:59",
        "comment": {
            "commentable_id": 4,
            "commentable_type": "App\\PaymentReconcile",
            "comment": "Showroom comment"
        },
        "finance": null
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
	"cash_at_hand": 2055000,
	"deposited": 3550,
	"comment": "Update comment"
}`

# Reconcile Payment by Finance
***
* Endpoint: /api/payment-reconcile/{id}/finance
* Method: patch
* Response: `{
    "status": "success",
    "data": {
        "bank_statement": 15500,
        "comment": {
            "commentable_id": 3,
            "commentable_type": "App\\FinanceReconcile",
            "comment": "Comment by finance"
        }
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
	"bank_statement": 15500,
	"comment": "Comment by finance"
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
