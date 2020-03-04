# Get Renewal List
***
* Endpoint: /api/renewal-list
* Method: Get
* Response: {}
* Payload: `{'branch_id' : 3}`

# Get Renewal List By Status
***
* Endpoint: /api/renewal-list/status/{status}
* Method: Get
* Response: {}
* Example: /api/renewal-list/status/1
* ``Status = successful, callback, unreachable `` 
* Payload: `{'branch_id' : 3}`

# Save a RenewalList
***
* Endpoint: /api/renewal-list/
* Method: post
* Response: {}
* Payload: `{
	"order_id",
	"feedback"
	"status"
	"callback_date"
	"callback_time"
}`
* Example: `{
	"order_id": "0000006",
	"feedback": "This is spectacular callback 1459 2000000",
	"status": "callback",
	"callback_date": "5050-05-25",
	"callback_time": "14:50pm"
}`

# Update a RenewalList
***
* Endpoint: /api/renewal-list/{renewal_list}
* Method: put
* Response: {}
* Payload: `{
	"feedback"
	"status"
	"callback_date"
	"callback_time"
}`
* Example: `{
	"feedback": "This is spectacular callback 1459 2000000",
	"status": "callback",
	"callback_date": "5050-05-25",
	"callback_time": "14:50pm"
}`

# Get Renewal List Statuses
***
* Endpoint: /api/renewal-list-status
* Method: Get
* Response: `
{
            "id": 1,
            "status": "successful",
            "created_at": "2020-02-27 12:46:28",
            "updated_at": "2020-02-27 12:46:28"
        }`