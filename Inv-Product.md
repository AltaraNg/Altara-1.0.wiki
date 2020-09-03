# Products
## Get all Products
***
* Endpoint: /api/product
* Method: GET
* Payload:
```
```
* Query:
```

{
  "name": "nokia", "brand": "nokia", "category": "phones", "productType": 1, "isActive": "true"
} (optional)
* Response:
```
    {
    "status": "success",
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 3,
                "name": "Iphone",
                "brand": "Infinix",
                "category": "Freezers",
                "retail_price": "25000.5",
                "img_url": null,
                "feature": "Apple98 dsa sssss",
                "product_type": "Trssss",
                "is_active": 1,
                "user": "ibeanu hillary Arinze",
                "created_at": "2020-07-15 07:55:41"
            },
            {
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
            }
        ],
        "first_page_url": "http://localhost:7070/api/product?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://localhost:7070/api/product?page=1",
        "next_page_url": null,
        "path": "http://localhost:7070/api/product",
        "per_page": 15,
        "prev_page_url": null,
        "to": 2,
        "total": 2
    },
    "message": "Products retrieved successfully"
}
```

## Create a Product
***
* Endpoint: /api/product
* Method: POST
* Payload:
```
  {
    "name": "Sony TV",
    "brand_id": 2,
    "category_id": 1,
    "retail_price": 125000.50,
    "feature": "This is a special feature",
    "product_type_id": 1
}
```
* Response:
```
    {
    "status": "success",
    "data": {
        "id": 4,
        "name": "Sony TV",
        "brand": "Infinix",
        "category": "Freezers",
        "retail_price": 125000.5,
        "img_url": null,
        "feature": "This is a special feature",
        "product_type": "Trssss",
        "is_active": null,
        "user": "ibeanu hillary Arinze",
        "created_at": "2020-07-17 08:46:28"
    },
    "message": "Product Successfully Created"
}
```

## UPDATE product
***
* Endpoint: /api/product/{product_id}
* Method: PUT
* Payload:
```
  {
    "name": "Renamed"
  }
```
* Response:
```
    {
    "status": "success",
    "data": {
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
    "message": "Product updated successfully"
}
```

## Delete Product
***
* Endpoint: /api/product/{product_id}
* Method: DELETE
* Payload:
```
```
* Response:
```
    {
      "status": "success",
      "data": [],
      "message": "Product Deleted Successfully"
   }
```
