# Product Transfers
## Get all Product Transfers
***
* Endpoint: /api/product_transfer
* Method: GET
* Payload:
```
```
* Response:
```
    {
    "status": "success",
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 4,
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
                "branch": "Gate",
                "user": "ibeanu hillary Arinze",
                "created_at": "2020-07-15 07:56:08"
            },
            {
                "id": 3,
                "product": {
                    "id": 1,
                    "name": "Apple98555",
                    "brand": "Infinix",
                    "category": "Washing Machines",
                    "retail_price": "1000",
                    "img_url": null,
                    "feature": "Apple98",
                    "product_type": "Trssss",
                    "is_active": 1,
                    "user": "ibeanu hillary Arinze",
                    "created_at": "2020-07-15 07:10:37"
                },
                "branch": "Dugbe",
                "user": "ibeanu hillary Arinze",
                "created_at": "2020-07-15 07:31:25"
            },
            {
                "id": 2,
                "product": {
                    "id": 1,
                    "name": "Apple98555",
                    "brand": "Infinix",
                    "category": "Washing Machines",
                    "retail_price": "1000",
                    "img_url": null,
                    "feature": "Apple98",
                    "product_type": "Trssss",
                    "is_active": 1,
                    "user": "ibeanu hillary Arinze",
                    "created_at": "2020-07-15 07:10:37"
                },
                "branch": "Iwo Road",
                "user": "ibeanu hillary Arinze",
                "created_at": "2020-07-15 07:27:47"
            },
            {
                "id": 1,
                "product": {
                    "id": 1,
                    "name": "Apple98555",
                    "brand": "Infinix",
                    "category": "Washing Machines",
                    "retail_price": "1000",
                    "img_url": null,
                    "feature": "Apple98",
                    "product_type": "Trssss",
                    "is_active": 1,
                    "user": "ibeanu hillary Arinze",
                    "created_at": "2020-07-15 07:10:37"
                },
                "branch": "Challenge",
                "user": "ibeanu hillary Arinze",
                "created_at": "2020-07-15 07:25:40"
            }
        ],
        "first_page_url": "http://localhost:7070/api/product_transfer?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://localhost:7070/api/product_transfer?page=1",
        "next_page_url": null,
        "path": "http://localhost:7070/api/product_transfer",
        "per_page": 15,
        "prev_page_url": null,
        "to": 4,
        "total": 4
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
    "branch_id": 5,
    "product_id": 3
 }
```
* Response:
```
    {
    "status": "success",
    "data": {
        "id": 5,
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
        "branch": "Gate",
        "user": "ibeanu hillary Arinze",
        "created_at": "2020-07-17 09:23:20"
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
    "branch_id": 4
  }
```
* Response:
```
    {
    "status": "success",
    "data": {
        "id": 2,
        "product": {
            "id": 1,
            "name": "Apple98555",
            "brand": "Infinix",
            "category": "Washing Machines",
            "retail_price": "1000",
            "img_url": null,
            "feature": "Apple98",
            "product_type": "Trssss",
            "is_active": 1,
            "user": "ibeanu hillary Arinze",
            "created_at": "2020-07-15 07:10:37"
        },
        "branch": "Gate",
        "user": "ibeanu hillary Arinze",
        "created_at": "2020-07-15 07:27:47"
    },
    "message": "Product Transfer updated successfully"
}
```