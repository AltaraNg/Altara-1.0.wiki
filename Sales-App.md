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
* Endpoint: /api/contact_notification/{customer_contact_id}
* Method: POST
* Payload:
```
  {
    "feedback": "Customer promised to get back"
 }
```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Notification saved successfully"
}
```