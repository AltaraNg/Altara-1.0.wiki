# DSA Apps
## Get all Customer Stages
***
* Endpoint: /api/customer_stage
* Method: GET
* Query:
```
```
* Response:
```
   {
    "status": "success",
    "data": [
        {
            "id": 1,
            "name": "Contacted",
            "is_ative": 1,
            "created_at": null,
            "updated_at": null
        }
    ],
    "message": "Stages retrieved successfully"
}
```

## Get all Employment Statuses
***
* Endpoint: /api/employment_status
* Method: GET
* Query:
```
```
* Response:
```
   {
    "status": "success",
    "data": [
        {
            "id": 1,
            "name": "Employed",
            "is_ative": 1,
            "created_at": null,
            "updated_at": null
        }
    ],
    "message": "Stages retrieved successfully"
}
```


## Get all Contacts
***
* Endpoint: /api/customer_contact
* Method: GET
* Query:
```
employmentStatus=2&stage=1
```
* Response:
```
   {
    "status": "success",
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 1,
                "reg_id": "DS5FF9",
                "phone": "07101455283",
                "email": "kl@wr",
                "name": null,
                "monthly_income": 0,
                "user_id": 1,
                "employment_status_id": 2,
                "customer_stage_id": 1,
                "created_at": "2021-01-09T15:12:39.000000Z",
                "updated_at": "2021-01-09T15:58:54.000000Z"
            }
        ],
        "first_page_url": "http://localhost:7070/api/customer_contact?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://localhost:7070/api/customer_contact?page=1",
        "links": [
            {
                "url": null,
                "label": "&laquo; Previous",
                "active": false
            },
            {
                "url": "http://localhost:7070/api/customer_contact?page=1",
                "label": 1,
                "active": true
            },
            {
                "url": null,
                "label": "Next &raquo;",
                "active": false
            }
        ],
        "next_page_url": null,
        "path": "http://localhost:7070/api/customer_contact",
        "per_page": 20,
        "prev_page_url": null,
        "to": 1,
        "total": 1
    },
    "message": "Contact retrieved successfully"
}
```

## Create a Customer Contact
***
* Endpoint: /api/customer_contact
* Method: POST
* Payload:
```
  {
    "phone": "06101455289",
    "employment_status_id": 2,
    "email": "test@test.com",
    "name": "John Doe",
    "monthly_income": 20500.00
  }
```
* Response:
```
    {
    "status": "success",
    "data": {
        "phone": "06101455289",
        "email": "test@test.com",
        "name": "John Doe",
        "monthly_income": 20500,
        "employment_status_id": 2,
        "user_id": 1,
        "reg_id": "CW70P0",
        "customer_stage_id": 1,
        "updated_at": "2021-01-09T22:18:08.000000Z",
        "created_at": "2021-01-09T22:18:08.000000Z",
        "id": 19
    },
    "message": "Contact Successfully Created"
}
```

## UPDATE Customer Contact
***
* Endpoint: /api/customer_contact/{customer_contact_id}
* Method: PUT
* Payload:
```
  {
    "phone": "07401455283",
    "employment_status_id": 3,
    "email": "admin@wr"
 }
```
* Response:
```
    {
    "status": "success",
    "data": {
        "id": 1,
        "reg_id": "DS5FF9",
        "phone": "07401455283",
        "email": "admin@wr",
        "name": null,
        "monthly_income": 0,
        "user_id": 1,
        "employment_status_id": 3,
        "customer_stage_id": 1,
        "created_at": "2021-01-09T15:12:39.000000Z",
        "updated_at": "2021-01-09T22:20:24.000000Z"
    },
    "message": "Contact updated successfully"
}
```

## LOG Feedback
***
* Endpoint: /api/feedback
* Method: POST
* Payload:
```
  {
    "customer_id": 1,
    "reason_id" : 1,
    "user_id" : 1,
    "todo_id" (optional): 1


 }
```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Feedback successfully created"
}
```

## Fetch All Feedbacks
***
* Endpoint: /api/feedback
* Method: GET
* Filter params:
```
  {
    "customer": 1,
    "reason" : 1,
    "user" : 1,
    


 }
```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Feedbacks retrieved Successfully"
}
```

## Fetch One Feedback
***
* Endpoint: /api/feedback/:id
* Method: GET

```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Feedback retrieved Successfully"
}
```

## Update A Feedback
***
* Endpoint: /api/feedback/:id
* Method: PUT
* Payload:
```
  {
    "customer_id": 1,
    "reason_id" : 1,
    "user_id" : 1,
    "todo_id" (optional): 1


 }

```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Feedback updated Successfully"
}
```

## LOG Todo
***
* Endpoint: /api/todo
* Method: POST
* Payload:
```
  {
    "todo" : "Call tomiwa",
    "due_date"(optional): "10-03-2020",
    "type": "call",
    "status" : "done",
    "customer_id": 1,
    "user_id": 1
 }
```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Todo successfully created"
}
```

## Fetch All Todos
***
* Endpoint: /api/todo
* Method: GET
* Filter params:
```
  {
    "user": 1,
    "customer" : 1,
    
    


 }
```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Todos retrieved Successfully"
}
```

## Fetch One Todo
***
* Endpoint: /api/todo/:id
* Method: GET

```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Todo retrieved Successfully"
}
```

## Update A Todo
***
* Endpoint: /api/todo/:id
* Method: PUT
* Payload:
```
  {
   "todo" : "Call tomiwa",
    "due_date"(optional): "10-03-2020",
    "type": "call",
    "status" : "done",
    "customer_id": 1,
    "user_id": 11


 }

```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Feedbacks retrieved Successfully"
}
```

## Fetch All Reasons
***
* Endpoint: /api/reason
* Method: GET

```
* Response:
```
   "reasons": [
        {
            "id": 1,
            "reason": "Product Unavailable (We don't sell product type/brand)",
            "is_active": 1,
            "created_at": "2021-01-18 20:17:54",
            "updated_at": "2021-01-18 20:17:54"
        },
        {
            "id": 2,
            "reason": "Product Out of Stock ",
            "is_active": 1,
            "created_at": "2021-01-18 20:17:54",
            "updated_at": "2021-01-18 20:17:54"
        },
        {
            "id": 3,
            "reason": "Approval Criteria Disinterest",
            "is_active": 1,
            "created_at": "2021-01-18 20:17:54",
            "updated_at": "2021-01-18 20:17:54"
        },
        {
            "id": 4,
            "reason": "Process too long",
            "is_active": 1,
            "created_at": "2021-01-18 20:17:54",
            "updated_at": "2021-01-18 20:17:54"
        },
        {
            "id": 5,
            "reason": "Poor Customer Service",
            "is_active": 1,
            "created_at": "2021-01-18 20:17:54",
            "updated_at": "2021-01-18 20:17:54"
        },
        {
            "id": 6,
            "reason": "Already Purchased from somwhere else",
            "is_active": 1,
            "created_at": "2021-01-18 20:17:54",
            "updated_at": "2021-01-18 20:17:54"
        },
        {
            "id": 7,
            "reason": "Not Applicable (Customer Purchased)",
            "is_active": 1,
            "created_at": "2021-01-18 20:17:54",
            "updated_at": "2021-01-18 20:17:54"
        }
    ]
}
```
