# Inventory
## Get Inventories
***
* Endpoint: /api/inventory
* Method: GET
* query:
```
{
  "branch": 4,
  "productName": "so",
  "isActive": true
}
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
                "product_id": 4,
                "product_name": "Sony TV",
                "receiver_id": 3,
                "branch_id": 4,
                "supplier_id": 1,
                "inventory_sku": "AEEDDDD1211",
                "price": 1000,
                "received_date": "19-01-2020",
                "sold_date": "21-05-2020",
                "inventory_status": {
                    "id": 1,
                    "status": "Available"
                },
        "transfers": [
           {
              "id": 3,
              "inventory_id": 1,
              "inventory_name": "Reanmed",
              "to": "Gate",
              "from": "Dugbe",
              "user": "ibeanu hillary Arinze",
              "created_at": "2020-11-20 12:15:13"
           }
        ]
                "created_at": "2020-07-23 12:55:02",
                "updated_at": "2020-07-23 12:55:02"
            }
        ],
        "first_page_url": "http://localhost:7070/api/inventory?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://localhost:7070/api/inventory?page=1",
        "next_page_url": null,
        "path": "http://localhost:7070/api/inventory",
        "per_page": 15,
        "prev_page_url": null,
        "to": 1,
        "total": 1
    },
    "message": "Inventory retrieved successfully"
}
```