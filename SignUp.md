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
    "email": "user@email.com",
    "first_name": "First",
    "last_name": "Last",
    "photo_url": "http://image.jpg",
    "location_name": "Location, CA",
    "is_tastemaker": false,
    "score": 0,
    "facebook_name": "Name",
    "twitter_name": null,
    "signup_type": "Facebook",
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
location_name        | yes      | 
is_tastemaker        | no       | 
score                | no       | 
facebook_name        | yes      | 
twitter_name         | no       | 
signup_type          | no       | 
just_created         | no       | 
access_token         | no       |
### Errors

Name                       | Description
-------------------------- | -----------
FacebookUnauthorized | Invalid facebook access token.
FacebookAccountAlreadyUsed | Another user is using this FB account for signup





## Twitter Sign Up

### Request

~~~HTTP
POST /signup/twitter HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
  "twitter_token": "sadkjfhaskdzjfiasz",
  "twitter_token_secret": "dfhtyjdhsgdfjgd"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
twitter_token |  | no | tw access token
twitter_token_secret | | no | tw token secret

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
    "score": 0,
    "facebook_name": null,
    "twitter_name": "Name",
    "signup_type": "Twitter",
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
location_name        | yes      | 
is_tastemaker        | no       | 
score                | no       | 
facebook_name        | yes      | 
twitter_name         | no       | 
signup_type          | no       | 
just_created         | no       | 
access_token         | no       |

### Errors

Name                       | Description
-------------------------- | -----------
TwitterUnauthorized | Invalid Twitter access tokens.
TwitterAccountAlreadyUsed | Another user is using this TW account for signup






## Email Sign Up

### Request

~~~HTTP
POST /signup/email HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
  "email": "user@email.com",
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
    "first_name": "First",
    "last_name": "Last",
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
EmailAlreadyUsed | Email used by another user for sign up


