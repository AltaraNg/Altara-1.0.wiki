# Save Customer Paystack Code
***
* Endpoint: /api/pay_stack_customers_code
* Method: Post
* Response: `{
    "status": "success",
    "data": {
        "id": 124,
        "customer_code": "CUS_ue819ya17yrg3sp",
        "updated_at": "2020-12-15T13:38:50.000000Z",
        "created_at": "2020-12-15T13:38:50.000000Z"
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
    "id" : "124",
    "customer_code" : "CUS_ue819ya17yrg3sp"    
}`




# Save Paystack Auth Code
***
* Endpoint: /api/pay_stack_auth_code
* Method: Post
* Response: `{
    "status": "success",
    "data": {
        "order_id": "AT5F8788DDCB",
        "auth_code": "AUTH_atr75eavwy",
        "updated_at": "2020-12-15T12:57:54.000000Z",
        "created_at": "2020-12-15T12:57:54.000000Z",
        "id": 0
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
     "order_id" : "AT5F8788DDCB",
    "auth_code" : "AUTH_atr75eavwy"  
}`



# Save Direct Debit Results
***
* Endpoint: /api/dd_result
* Method: Post
* Response: `{
    "status": "success",
    "data": {
        "order_id": "AT5F8788DDCB",
        "date": "2020-10-20",
        "next_try_date": "2020-11-20",
        "amount": 10000,
        "level": "Yeah",
        "status": "ok",
        "updated_at": "2020-12-15T16:07:52.000000Z",
        "created_at": "2020-12-15T16:07:52.000000Z",
        "id": 1
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
   "id" : "124",
    "order_id" : "AT5F8788DDCB",
    "date" : "2020-10-20",
    "next_try_date" : "2020-11-20",
    "amount" : 10000,
    "level" : "level 1",
    "status" : "ok",
    "g_res" : "Done",
    "ref"  : "Banks stuffs
}`


# Save Direct Debit Data
***
* Endpoint: /api/dd_data
* Method: POST
* Payload:
```
  {
    "customer_id": 1,
    "order_id": "AT5F27F9B15F",
    "sal_sug_date_1": 1,
    "sal_sug_date_2": 1,
    "sal_sug_date_3": 1,
    "proof_of_salary_bank": "SMS Alert Screenshot",
    "guarantor_signed": "Yes",
    "address_visited": "No",
    "credit_point": "Good",
    "credit_report": "Fair",
    "mode": "0"
  }
```
* Response:
```
{
    "status": "success",
    "data": {
        "customer_id": 1,
        "order_id": "AT5F27F9B15F",
        "sal_sug_date_1": 1,
        "sal_sug_date_2": 1,
        "sal_sug_date_3": 1,
        "proof_of_salary_bank": "SMS Alert Screenshot",
        "guarantor_signed": "Yes",
        "address_visited": "No",
        "credit_point": "Good",
        "credit_report": "Fair",
        "mode": "0",
        "id": 1
    },
    "message": "Requested action is successfully performed"
}
```

# Get Paystack Key
***
* Endpoint: /api/dd_k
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
            "name": "public",
            "key": "pk_test_4b6tyds46yjkncsqerty8iiii"
        },
        {
            "id": 2,
            "name": "secret",
            "key": "sk_test_7plkjsqa245fcc678nde46"
        }
    ],
    "message": "Requested action is successfully performed"
}
```





