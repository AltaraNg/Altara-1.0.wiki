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
                "payment_tag": "PM5EA0C807EC",
                "type": "Downpayment",
                "method": "Cash",
                "amount": 5500,
                "date": "2020-04-21 10:21:15",
                "comment": {
                    "id": 1,
                    "commentable_id": 0,
                    "commentable_type": "App\\PaymentList",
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
        "payment_tag": "PM5EA0C807EC",
        "type": "Downpayment",
        "method": "Card",
        "amount": 5500,
        "date": "2020-04-22 20:55:04",
        "comment": {
            "id": 1,
            "commentable_id": 0,
            "commentable_type": "App\\PaymentList",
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
        "payment_tag": "PM5EA0C807EC",
        "type": "Downpayment",
        "method": "Card",
        "amount": 500500,
        "date": "2020-04-22 20:55:04",
        "comment": {
            "id": 1,
            "commentable_id": 0,
            "commentable_type": "App\\PaymentList",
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
