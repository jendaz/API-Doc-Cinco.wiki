<!--- ------------------------------ -->
# Login
<!--- ------------------------------ -->

## Content

* [Email Login](#email-login) - *POST /login*
* [Reset Password](#reset-password) - *POST /login/resetpassword*
* [New Password](#new-password) - *POST /login/newpassword*



## Email Login

### Request

~~~HTTP
POST /login HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
    "email": "user@email.com",
    "password": "pwd"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
email |  | no | 
password |  | no | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": {
    "user_id": 1,
    "email": "user@email.com",
    "first_name": "First",
    "last_name": "Last",
    "photo_url": "http://image.jpg",
    "location_name": "Location, CA",
    "is_tastemaker": false,
    "score": 10,
    "facebook_name": null,
    "twitter_name": null,
    "signup_type": "Email",
    "just_created": false,
    "access_token": "NFSAjOHIgqvMAkRIwjQKk2Dp"
  }
}
~~~

Parameter            | Optional | More info
-------------------- | -------- | ---------
user_id              | no       |
email                | no       |
first_name           | no       | 
last_name            | no       | 
photo_url            | no       | 
location_name        | yes      | 
is_tastemaker        | no       | 
score                | no       | 
facebook_name        | yes      | 
twitter_name         | yes      | 
signup_type          | no       | 
just_created         | no       | 
access_token         | no       |



### Errors

Name                       | Description
-------------------------- | -----------
LoginFailed | Login failed because any reason




## Reset Password

### Request

~~~HTTP
POST /login/resetpassword HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
    "email": "user@email.com"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
email |  | no | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
}
~~~


### Errors

Name                       | Description
-------------------------- | -----------
UserNotFound | User was not found




## New Password

### Request

~~~HTTP
POST /login/newpassword HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
    "new_password": "dzfkgjhd",
    "token": "fdsgsdfzxdfzg"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
new_password |  | no | 
token |  | no | token from email

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
}
~~~


### Errors

Name                       | Description
-------------------------- | -----------
NotFound | password reset request not found
