# Brands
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
