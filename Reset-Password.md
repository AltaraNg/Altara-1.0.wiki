# Send Reset Password Link
***
* Endpoint: /password/reset
* Method: post
* Response: `{"data":[],"message":"Reset Password Email Successfully Sent"}`
* Payload: `{"email": "fooBar@altaracredit.com"}`

# Reset Password
***
* Endpoint: /password/reset
* Method: put
* Response: `{"data":[],"message":"Password Successfully Reset"}`
* Payload: `{"token": "27271e7e502ffd8fbe57ae14a1b49da3",
	"password": 111111,
	"password_confirmation": 111111}`