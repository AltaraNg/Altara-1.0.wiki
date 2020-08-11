# Suppliers
## Get all Suppliers
***
* Endpoint: /api/supplier
* Method: GET
* Query:
```
{name: "jo", phoneNumber: "000800080"}
```
* Response:
```
    {
    "status": "success",
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 8,
                "name": "aqaqa",
                "sku": null,
                "address": "eettr",
                "city": "tr453ye",
                "state": "Gombe",
                "phone_number": "111111111112",
                "email": "awer@kfkf.com",
                "is_active": 1,
                "contact_person_name": "adddfd",
                "bank_account_name": "sffgf",
                "bank_account_no": "11111112222",
                "created_at": "2020-08-06 06:02:39",
                "updated_at": "2020-08-06 06:02:39"
            },
            {
                "id": 7,
                "name": "jankto",
                "sku": "LAR/LXKS/JAN/2020",
                "address": "yyrtutr",
                "city": "uyytu",
                "state": "Bayelsa",
                "phone_number": "07897788778",
                "email": "asd@jfjfj.com",
                "is_active": 1,
                "contact_person_name": "ssgsg",
                "bank_account_name": "addf",
                "bank_account_no": "1234566",
                "created_at": "2020-08-06 05:56:24",
                "updated_at": "2020-08-06 05:56:24"
            },
            {
                "id": 6,
                "name": "qadfd",
                "sku": "LAR/YSCD/QAD/2020",
                "address": "aadsfds",
                "city": "ahfhds",
                "state": "Akwa Ibom",
                "phone_number": "08123238283",
                "email": "ads@jfhf.com",
                "is_active": 1,
                "contact_person_name": "adfs",
                "bank_account_name": "fdhdsh",
                "bank_account_no": "123444345",
                "created_at": "2020-08-05 10:33:16",
                "updated_at": "2020-08-05 10:33:16"
            },
            {
                "id": 5,
                "name": "asdff",
                "sku": "LAR/V2D7/ASD/2020",
                "address": "adsff",
                "city": "asdf",
                "state": "Bayelsa",
                "phone_number": "ggdd",
                "email": "asd@jre.com",
                "is_active": 1,
                "contact_person_name": "dafsd",
                "bank_account_name": "asdf",
                "bank_account_no": "123444545",
                "created_at": "2020-08-04 10:49:59",
                "updated_at": "2020-08-04 10:49:59"
            },
            {
                "id": 4,
                "name": "Janone",
                "sku": null,
                "address": "kadjd",
                "city": "asdf",
                "state": "Abia",
                "phone_number": "0983422345",
                "email": "dasta@lakdkd.com",
                "is_active": 0,
                "contact_person_name": "Ope",
                "bank_account_name": "adf",
                "bank_account_no": "12344553",
                "created_at": "2020-07-15 07:08:01",
                "updated_at": "2020-07-23 06:07:37"
            },
            {
                "id": 3,
                "name": "Janson",
                "sku": null,
                "address": "asdf",
                "city": "asdf",
                "state": "Anambra",
                "phone_number": "0980339484",
                "email": "dastar@oone.com",
                "is_active": 1,
                "contact_person_name": "Yannibo",
                "bank_account_name": "Jjohn",
                "bank_account_no": "09834758466",
                "created_at": "2020-07-15 06:56:31",
                "updated_at": "2020-07-15 07:11:22"
            },
            {
                "id": 2,
                "name": "Tommasson",
                "sku": null,
                "address": "Topn street",
                "city": "ibadan",
                "state": "Oyo",
                "phone_number": "08155321709",
                "email": "love@hotmail.com",
                "is_active": 1,
                "contact_person_name": "James",
                "bank_account_name": "James",
                "bank_account_no": "0023456472",
                "created_at": "2020-07-15 06:53:28",
                "updated_at": "2020-07-23 07:45:05"
            },
            {
                "id": 1,
                "name": "Nokla",
                "sku": null,
                "address": "Topson avenuw",
                "city": "Lagos",
                "state": "Bauchi",
                "phone_number": "0812321234",
                "email": "darmhoo@hotmail.com",
                "is_active": 1,
                "contact_person_name": "tope",
                "bank_account_name": "tope",
                "bank_account_no": "002356472",
                "created_at": "2020-07-08 17:21:44",
                "updated_at": "2020-07-23 07:44:47"
            }
        ],
        "first_page_url": "http://localhost:7070/api/supplier?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://localhost:7070/api/supplier?page=1",
        "next_page_url": null,
        "path": "http://localhost:7070/api/supplier",
        "per_page": 15,
        "prev_page_url": null,
        "to": 8,
        "total": 8
    },
    "message": "Suppliers retrieved successfully"
}
```

## Create a Supplier
***
* Endpoint: /api/brand
* Method: POST
* Payload:
```
  {
    "name" : "Tomma",
    "address": "Topn street",
    "city": "ibadan",
    "state": "Oyo",
    "phone_number": "08155321709",
    "email": "love@hotmail.com",
    "contact_person_name": "James",
    "bank_account_name": "James",
    "bank_account_no": "0023456472"
}
```
* Response:
```
    {
       "status": "success",
       "data": {
         "id": 8,
                "name": "aqaqa",
                "sku": null,
                "address": "eettr",
                "city": "tr453ye",
                "state": "Gombe",
                "phone_number": "111111111112",
                "email": "awer@kfkf.com",
                "is_active": 1,
                "contact_person_name": "adddfd",
                "bank_account_name": "sffgf",
                "bank_account_no": "11111112222",
                "created_at": "2020-08-06 06:02:39",
                "updated_at": "2020-08-06 06:02:39"
       },
       "message": "Supplier Successfully Created"
   }
```

## UPDATE Supplier
***
* Endpoint: /api/supplier/{supplier_id}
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
      "message": "Supplier updated successfully"
    }
```


