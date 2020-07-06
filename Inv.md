# Brands
## Get all Brands
***
* Endpoint: /api/brand
* Method: get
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
                "name": "Polystar",
                "is_active": 1,
                "created_at": "2020-07-02 11:09:16",
                "updated_at": "2020-07-02 11:09:16"
            },
            {
                "id": 2,
                "name": "Infinix",
                "is_active": 1,
                "created_at": "2020-07-02 11:09:16",
                "updated_at": "2020-07-02 11:09:16"
            },
            {
                "id": 3,
                "name": "Itel",
                "is_active": 1,
                "created_at": "2020-07-02 11:09:16",
                "updated_at": "2020-07-02 11:09:16"
            },
            {
                "id": 4,
                "name": "Gionee",
                "is_active": 1,
                "created_at": "2020-07-02 11:09:16",
                "updated_at": "2020-07-02 11:09:16"
            },
            {
                "id": 5,
                "name": "Elepaq",
                "is_active": 1,
                "created_at": "2020-07-02 11:09:16",
                "updated_at": "2020-07-02 11:09:16"
            }
        ],
        "first_page_url": "http://localhost:7070/api/brand?page=1",
        "from": 1,
        "last_page": 4,
        "last_page_url": "http://localhost:7070/api/brand?page=4",
        "next_page_url": "http://localhost:7070/api/brand?page=2",
        "path": "http://localhost:7070/api/brand",
        "per_page": 5,
        "prev_page_url": null,
        "to": 5,
        "total": 17
    },
    "message": "Brands retrieved successfully"
}
```

## Create a Brand
***
* Endpoint: /api/brand
* Method: post
* Payload:
```
  {
    "name": "Apple",
    "is_active": false
  }
```
* Response:
```
    {
       "status": "success",
       "data": {
         "name": "Apple",
         "is_active": false,
         "updated_at": "2020-07-06 07:29:18",
         "created_at": "2020-07-06 07:29:18",
         "id": 18
       },
       "message": "Brand Successfully Created"
   }
```

## Create a Brand
***
* Endpoint: /api/brand
* Method: post
* Payload:
```
  {
    "name": "Apple",
    "is_active": false
  }
```
* Response:
```
    {
       "status": "success",
       "data": {
         "name": "Apple",
         "is_active": false,
         "updated_at": "2020-07-06 07:29:18",
         "created_at": "2020-07-06 07:29:18",
         "id": 18
       },
       "message": "Brand Successfully Created"
   }
```

## Create a Brand
***
* Endpoint: /api/brand
* Method: post
* Payload:
```
  {
    "name": "Apple",
    "is_active": false
  }
```
* Response:
```
    {
       "status": "success",
       "data": {
         "name": "Apple",
         "is_active": false,
         "updated_at": "2020-07-06 07:29:18",
         "created_at": "2020-07-06 07:29:18",
         "id": 18
       },
       "message": "Brand Successfully Created"
   }
```
