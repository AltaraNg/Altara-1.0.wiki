## Check Credit Worthiness
***
* Endpoint: https://altara-test.herokuapp.com/api/credit-check
* Method: POST
* Payload:
```
  {
    "balances": [
        [30000, 2400, 1200, 6000],
        [20000, 5000, 40000, 2000],
        [40000, 10000, 24000, 5000]
    ]
  }
```
* Response:
```
    {
    "data": {
        "40000": "Approved",
        "50000": "Approved",
        "60000": "Approved",
        "70000": "Rejected",
        "80000": "Rejected",
        "90000": "Rejected",
        "100000": "Rejected",
        "110000": "Rejected",
        "120000": "Rejected"
    }
}
```