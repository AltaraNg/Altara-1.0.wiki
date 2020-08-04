# Price Calculator
## Get all Price Calculator Details
***
* Endpoint: /api/price_calculator
* Method: GET
* Payload:
```
```
* Response:
```
    {
    "status": "success",
    "data": [
        {
            "id": 1,
            "business_type_id": 1,
            "down_payment_rate_id": 2,
            "repayment_duration_id": 2,
            "label": "Altara20Custom",
            "margin": 2,
            "interest": 50,
            "tax": 10,
            "status": 1,
            "created_at": "2020-07-28 09:36:52",
            "updated_at": "2020-07-28 09:36:52"
        },
        {
            "id": 2,
            "business_type_id": 1,
            "down_payment_rate_id": 3,
            "repayment_duration_id": 2,
            "label": "AltaraCredit3months14Days",
            "margin": 2,
            "interest": 50,
            "tax": 10,
            "status": 1,
            "created_at": "2020-07-28 09:38:47",
            "updated_at": "2020-07-28 09:38:47"
        }
    ],
    "message": "Requested action is successfully performed"
}
```

## Create a Price Calculator
***
* Endpoint: /api/brand
* Method: POST
* Payload:
```
  {
    "label": "AltaraPay206Month",
    "margin": 2,
    "tax": 2.2,
    "interest": 5,
    "business_type_id": 2,
    "down_payment_rate_id": 1,
    "repayment_duration_id": 3
}
```
* Response:
```
    {
    "status": "success",
    "data": {
        "label": "AltaraPay206Month",
        "margin": 2,
        "tax": 2.2,
        "interest": 5,
        "business_type_id": 2,
        "down_payment_rate_id": 1,
        "repayment_duration_id": 3,
        "updated_at": "2020-07-28 10:13:12",
        "created_at": "2020-07-28 10:13:12",
        "id": 6
    },
    "message": "Price Calc Created Successfully"
}
```

## UPDATE Price Calculator
***
* Endpoint: /api/price_calculator/{price_calculator}
* Method: PUT
* Payload:
```
  {
    "label": "Sony TV12233",
    "margin": 20020,
    "tax": 10,
    "interest": 50,
    "business_type_id": 3,
    "down_payment_rate_id": 2,
    "repayment_duration_id": 3
}
```
* Response:
```
    {
    "status": "success",
    "data": {
        "id": 4,
        "business_type_id": 3,
        "down_payment_rate_id": 2,
        "repayment_duration_id": 3,
        "label": "Sony TV12233",
        "margin": 20020,
        "interest": 50,
        "tax": 10,
        "status": 1,
        "created_at": "2020-07-28 09:39:38",
        "updated_at": "2020-07-28 09:48:49"
    },
    "message": "Price Calc updated successfully"
}
```