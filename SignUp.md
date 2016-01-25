## Content

* [Facebook Sign Up](#facebook-sign-up) - *POST /signup/facebook* - **DONE**
* [Twitter Sign Up](#twitter-sign-up) - *POST /signup/twitter* - **DONE**
* [Email Sign Up](#email-sign-up) - *POST /signup/email* - **DONE**



## Facebook Sign Up

### Request

~~~HTTP
POST /signup/facebook HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
  "facebook_token": "sadkjfhaskdzjfiasz"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
facebook_token |  | no | fb access token

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": {
    "user_id": 1,
    "access_token": "NFSAjOHIgqvMAkRIwjQKk2Dp",
    "photo_url": "http://image.jpg",
    "first_name": "Jan",
    "last_name": "Zimandl",
    "just_created": true
  }
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
user_id              | no       |
access_token         | no       |
photo_url            | no       | 
first_name           | no       | 
last_name            | no       | 
just_created         | yes      | 

### Errors

Name                       | Description
-------------------------- | -----------
InvalidFacebookAccessToken | Invalid facebook access token.





## Facebook Sign Up

### Request

~~~HTTP
POST /signup/facebook HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
  "facebook_token": "sadkjfhaskdzjfiasz"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
facebook_token |  | no | fb access token

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": {
    "user_id": 1,
    "access_token": "NFSAjOHIgqvMAkRIwjQKk2Dp",
    "photo_url": "http://image.jpg",
    "first_name": "Jan",
    "last_name": "Zimandl",
    "just_created": true
  }
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
user_id              | no       |
access_token         | no       |
photo_url            | no       | 
first_name           | no       | 
last_name            | no       | 
just_created         | yes      | 

### Errors

Name                       | Description
-------------------------- | -----------
InvalidFacebookAccessToken | Invalid facebook access token.






## Email Sign Up

### Request

~~~HTTP
POST /signup/email HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
  "email": "sadkjfhaskdzjfiasz",
  "password": "fsdxgsdfadg",
  "first_name": "First",
  "last_name": "Last"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
email |  | no | user's email
password |  | no | user's password
first_name |  | no | user's first name
last_name |  | no | user's last name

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
    "first_name": "Jan",
    "last_name": "Zimandl",
    "photo_url": "http://image.jpg",
    "location_name": "Location, CA",
    "is_tastemaker": false,
    "score": 0,
    "facebook_name": null,
    "twitter_name": null,
    "signup_type": "Email",
    "just_created": true,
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
location_name        | no       | 
is_tastemaker        | no       | 
score                | no       | 
facebook_name        | no       | 
twitter_name         | no       | 
signup_type          | no       | 
just_created         | no       | 
access_token         | no       |

### Errors

Name                       | Description
-------------------------- | -----------
EmailAlreadyUsed | Email used by another user for sign up


