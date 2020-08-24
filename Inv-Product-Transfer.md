# Product Transfers
## Get all Product Transfers
***
* Endpoint: /api/product_transfer
* Method: GET
* params:
```
toBranch=3&fromBranch=2
```
* Response:
```
   {
    "status": "success",
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 2,
                "product": {
                    "id": 1,
                    "name": "2gig Paulappz Laptop Computers",
                    "brand": "Paulappz",
                    "category": "Laptop Computers",
                    "retail_price": "20000",
                    "img_url": null,
                    "feature": "2gig",
                    "product_type": "Altara Pay",
                    "is_active": 1,
                    "user": "Ojekunle Victor Olutayo",
                    "created_at": "2020-07-29 09:08:08"
                },
                "to": "Ikoyi",
                "from": "Challenge",
                "user": "Ojekunle Victor Olutayo",
                "created_at": "2020-08-24 12:10:36"
            },
            {
                "id": 1,
                "product": {
                    "id": 1,
                    "name": "2gig Paulappz Laptop Computers",
                    "brand": "Paulappz",
                    "category": "Laptop Computers",
                    "retail_price": "20000",
                    "img_url": null,
                    "feature": "2gig",
                    "product_type": "Altara Pay",
                    "is_active": 1,
                    "user": "Ojekunle Victor Olutayo",
                    "created_at": "2020-07-29 09:08:08"
                },
                "to": "Bodija",
                "from": "Challenge",
                "user": "Ojekunle Victor Olutayo",
                "created_at": "2020-08-24 12:10:03"
            }
        ],
        "first_page_url": "http://staging.altaracredit.com/api/product_transfer?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://staging.altaracredit.com/api/product_transfer?page=1",
        "next_page_url": null,
        "path": "http://staging.altaracredit.com/api/product_transfer",
        "per_page": 15,
        "prev_page_url": null,
        "to": 2,
        "total": 2
    },
    "message": "Product Transfers retrieved successfully"
}
```

## Create a Product Transfer
***
* Endpoint: /api/product_transfer
* Method: POST
* Payload:
```
  {
    "to_id": 5,
    "product_id": 1
  }
```
* Response:
```
    {
    "status": "success",
    "data": {
        "id": 3,
        "product": {
            "id": 1,
            "name": "2gig Paulappz Laptop Computers",
            "brand": "Paulappz",
            "category": "Laptop Computers",
            "retail_price": "20000",
            "img_url": null,
            "feature": "2gig",
            "product_type": "Altara Pay",
            "is_active": 1,
            "user": "Ojekunle Victor Olutayo",
            "created_at": "2020-07-29 09:08:08"
        },
        "to": "Gate",
        "from": "Challenge",
        "user": "Ojekunle Victor Olutayo",
        "created_at": "2020-08-24 12:15:10"
    },
    "message": "Product Transfer Successfully Created"
}
```

## UPDATE Product Transfer
***
* Endpoint: /api/product_transfer/{product_transfer_id}
* Method: PUT
* Payload:
```
  {
    "to_id": 5,
    "current": true(Optional)
 }
```
* Response:
```
    {
    "status": "success",
    "data": {
        "id": 3,
        "product": {
            "id": 1,
            "name": "2gig Paulappz Laptop Computers",
            "brand": "Paulappz",
            "category": "Laptop Computers",
            "retail_price": "20000",
            "img_url": null,
            "feature": "2gig",
            "product_type": "Altara Pay",
            "is_active": 1,
            "user": "Ojekunle Victor Olutayo",
            "created_at": "2020-07-29 09:08:08"
        },
        "to": "Gate",
        "from": "Challenge",
        "user": "Ojekunle Victor Olutayo",
        "created_at": "2020-08-24 12:15:10"
    },
    "message": "Product Transfer updated successfully"
}
```