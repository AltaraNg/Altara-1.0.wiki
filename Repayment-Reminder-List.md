## Get all Orders that are due for reminder
***
* Endpoint: /api/repayment_reminder
* Method: GET
* Query:
```
{days: 4, startDate: 2020-11-2, type: second_call, status: called}
```
* Response:
```
    {
    "status": "success",
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 44,
                "order_number": "AT5F27F9B15F",
                "product_id": 3,
                "product": {
                    "id": 3,
                    "name": "Reanmed",
                    "brand": "Itel",
                    "category": "Freezers",
                    "retail_price": "25000.5",
                    "img_url": null,
                    "feature": "Apple98 dsa sssss",
                    "product_type": "Trssss",
                    "is_active": 1,
                    "user": "ibeanu hillary Arinze",
                    "created_at": "2020-07-15 07:55:41"
                },
                "repayment_duration": "twelve_months",
                "repayment_cycle": "custom",
                "customer_id": 51,
                "customer_name": "YEMISI AYO-OMOLE",
                "customer_phone": "08034539715",
                "business_type": "Altara Credit Products",
                "status": "Pending",
                "branch": "Dugbe",
                "product_price": 5000,
                "down_payment": 5000,
                "repayment": 98.1,
                "custom_date": 31,
                "amortization": [
                    {
                        "id": 214,
                        "new_order_id": 44,
                        "expected_payment_date": "2020-08-31",
                        "actual_payment_date": "2020-07-11",
                        "expected_amount": 0,
                        "actual_amount": 3800,
                        "created_at": "2020-08-03 11:49:05",
                        "updated_at": "2020-08-03 11:49:05"
                    },
                    {
                        "id": 215,
                        "new_order_id": 44,
                        "expected_payment_date": "2020-10-26",
                        "actual_payment_date": null,
                        "expected_amount": 0,
                        "actual_amount": 0,
                        "created_at": "2020-08-03 11:49:05",
                        "updated_at": "2020-08-03 11:49:05"
                    }
                ],
                "notifications": [
                    {
                        "id": "1e9485c6-1149-4742-8cf3-debf650697c6",
                        "type": "App\\Notifications\\CallReminder",
                        "notifiable_type": "App\\NewOrder",
                        "notifiable_id": 44,
                        "data": {
                            "type": "second_call",
                            "feedback": "This is your second_call",
                            "status": "called"
                        },
                        "read_at": null,
                        "created_at": "2020-11-01 15:20:16",
                        "updated_at": "2020-11-01 15:20:16"
                    },
                ]
            }
        ],
        "first_page_url": "http://localhost:7070/api/repayment_reminder?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://localhost:7070/api/repayment_reminder?page=1",
        "next_page_url": null,
        "path": "http://localhost:7070/api/repayment_reminder",
        "per_page": 15,
        "prev_page_url": null,
        "to": 1,
        "total": 1
    },
    "message": "Orders retrieved successfully"
}
}
```


## Log a Reminder Call
***
* Endpoint: /api/repayment_reminder
* Method: POST
* Payload:
```
{
   "feedback": "This is your second_call",
    "order_id": 44,
    "type": "second_call",
    "status": "called"
}
```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Saved Successfully"
}
```

## Log a Collection
***
* Endpoint: /api/collection
* Method: POST
* Payload:
```
      {
	"visited": 1,
	"feedback": "Come back",
	"type": "first_collection",
	"order_id": 106
      }
```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Saved Successfully"
}
```