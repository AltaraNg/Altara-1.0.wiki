# Categories
## Get all Categories
***
* Endpoint: /api/category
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
                "id": 1,
                "name": "Freezers",
                "is_active": 1,
                "created_at": "2020-07-06 10:34:34",
                "updated_at": "2020-07-06 10:34:34"
            },
            {
                "id": 2,
                "name": "Fridges",
                "is_active": 1,
                "created_at": "2020-07-06 10:34:34",
                "updated_at": "2020-07-06 10:34:34"
            }
        ],
        "first_page_url": "http://localhost:7070/api/category?page=1",
        "from": 1,
        "last_page": 4,
        "last_page_url": "http://localhost:7070/api/category?page=4",
        "next_page_url": "http://localhost:7070/api/category?page=2",
        "path": "http://localhost:7070/api/category",
        "per_page": 2,
        "prev_page_url": null,
        "to": 5,
        "total": 8
    },
    "message": "Categories retrieved successfully"
}
```

## Create a Category
***
* Endpoint: /api/category
* Method: POST
* Payload:
```
  {
    "name": "Appliances",
    "is_active": false
  }
```
* Response:
```
    {
       "status": "success",
       "data": {
         "name": "Appliances",
         "is_active": false,
         "updated_at": "2020-07-06 07:29:18",
         "created_at": "2020-07-06 07:29:18",
         "id": 18
       },
       "message": "Category Successfully Created"
   }
```

## UPDATE Category
***
* Endpoint: /api/category/{category_id}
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
         "id": 12,
         "name": "Renamed",
         "is_active": 1,
         "created_at": "2020-07-02 11:09:16",
         "updated_at": "2020-07-06 07:37:06"
      },
      "message": "Category updated successfully"
    }
```