# Save Customer Paystack Code
***
* Endpoint: /api/pay_stack_customers_code
* Method: Post
* Response: `{
    "status": "success",
    "data": {
        "id": 0,
        "customer_code": "AT5F876353DDCB",
        "updated_at": "2020-12-15T13:38:50.000000Z",
        "created_at": "2020-12-15T13:38:50.000000Z"
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
    "id" : "124",
    "customer_code" : "AT5F876353DDCB"    
}`




# Save Paystack Auth Code
***
* Endpoint: /api/pay_stack_auth_code
* Method: Post
* Response: `{
    "status": "success",
    "data": {
        "order_id": "AT5F8788DDCB",
        "auth_code": "A5467284",
        "updated_at": "2020-12-15T12:57:54.000000Z",
        "created_at": "2020-12-15T12:57:54.000000Z",
        "id": 0
    },
    "message": "Requested action is successfully performed"
}`
* Payload: `{
     "order_id" : "AT5F8788DDCB",
    "auth_code" : "A5467284"  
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




