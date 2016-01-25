## Content

* [My Profile](#my-profile) - *GET /me* - **DONE**
* [Search Friends](#search-friends) - *GET /me/friends?q=jan* - DONE without pagination
* [My Facebook Friends](#my-facebook-friends) - *GET /me/facebook-friends* - **DONE**
* [My Twitter Friends](#my-twitter-friends) - *GET /me/twitter-friends* - **DONE**
* [My Top5s](#my-top5s) - *GET /me/top5s* - **DONE**
* [Add Twitter Account](#add-twitter-account) - *POST /me/twitter* - **DONE**
* [Update Twitter Account](#update-twitter-account) - *PUT /me/twitter* - **DONE**
* [Delete Twitter Account](#delete-twitter-account) - *DELETE /me/twitter* - **DONE**
* [Add Facebook Account](#add-facebook-account) - *POST /me/facebook* - **DONE**
* [Update Facebook Account](#update-facebook-account) - *PUT /me/facebook* - **DONE**
* [Delete Facebook Account](#delete-facebook-account) - *DELETE /me/facebook* - **DONE**
* [Update Locality](#update-locality) - *PUT /me/locality* - **DONE**
* [Upload Profile Picture](#update-profile-picture) - *POST /me/picture* - **DONE**


## My Profile

Required authentication.

### Request

~~~HTTP
GET /me HTTP/1.1
~~~

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": {
    "user_id": 16,
    "email": "j.zimandl@email.cz",
    "first_name": "Jenda",
    "last_name": "Zimandl",
    "photo_url": "https://scontent.xx.fbcdn.net/hprofile-xft1/v/t1.0-1/p200x200/10478732_10202373702691704_1664910723578270453_n.jpg?oh=c57b65ac154124f799ec0327e151c860&oe=5732750F",
    "location_name": "Beverly Hills, Los Angeles, CA",
    "locality": {
      "postal_code": "90210",
      "locality": "Beverly Hills",
      "province": "Los Angeles",
      "state": "California",
      "state_code": "CA",
      "text": "Beverly Hills, Los Angeles, CA"
    },
    "is_tastemaker": true,
    "score": 110,
    "facebook_name": "Jenda",
    "twitter_name": "jendaz87",
    "signup_type": "Facebook",
    "is_friend": false,
    "friends": 10,
    "lists": 14
  }
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
user_id | no
email | no
first_name | no     
last_name | no 
photo_url | yes
location_name | yes
locality | yes
_posta_code | no
_locality | no
_province | no
_state | no
_state_code | no
_text | no
is_tastemaker | no
score | no
facebook_name | yes
twitter_name | yes
signup_type | no
is_friend | no
friends | no
lists | no





## Search Friends

Required authentication.

### Request

~~~HTTP
GET /me/friends?q=jan HTTP/1.1
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
q |  | yes      | search term, all friends if it is null

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "total_count": 10,
  "result": [
    {
      "user_id": 17,
      "first_name": "Jan",
      "last_name": "Zimandl",
      "photo_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xpa1/v/t1.0-1/p200x200/10478732_10202373702691704_1664910723578270453_n.jpg?oh=7245129fb32f031d584201550dbae7ce&oe=561D9A0F&__gda__=1444685726_5ec7160787a0cc26ff657bc1ae153fa1",
      "location_name": "Prague, Czech Republic",
      "is_tastemaker": false,
      "is_friend": true
    }, 
    ...
  ]
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
user_id | no
first_name | no     
last_name | no 
photo_url | yes
location_name | yes
is_tastemaker | no
is_friend | no




## My Facebook Friends

Get other Cinco users than me who are my Facebook friends and are not my Cinco friends

### Request

Required authentication. 

~~~HTTP
GET /me/facebook-friends HTTP/1.1
~~~

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "total_count": 10,
  "result": [
    {
      "user_id": 17,
      "first_name": "Jan",
      "last_name": "Zimandl",
      "photo_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xpa1/v/t1.0-1/p200x200/10478732_10202373702691704_1664910723578270453_n.jpg?oh=7245129fb32f031d584201550dbae7ce&oe=561D9A0F&__gda__=1444685726_5ec7160787a0cc26ff657bc1ae153fa1",
      "location_name": "Prague, Czech Republic",
      "is_tastemaker": true,
      "is_friend": false
    }, 
    ...
  ]
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
user_id | no
first_name | no     
last_name | no 
photo_url | yes
location_name | yes
is_tastemaker | no
is_friend | no





## My Twitter Friends

Get other Cinco users than me who are my Twitter friends and are not my Cinco friends

### Request

Enables pagination. Required authentication. 

~~~HTTP
GET /me/twitter-friends HTTP/1.1
~~~

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "total_count": 10,
  "result": [
    {
      "user_id": 17,
      "first_name": "Jan",
      "last_name": "Zimandl",
      "photo_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xpa1/v/t1.0-1/p200x200/10478732_10202373702691704_1664910723578270453_n.jpg?oh=7245129fb32f031d584201550dbae7ce&oe=561D9A0F&__gda__=1444685726_5ec7160787a0cc26ff657bc1ae153fa1",
      "location_name": "Prague, Czech Republic",
      "is_tastemaker": true,
      "is_friend": false
    }, 
    ...
  ]
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
user_id | no
first_name | no     
last_name | no 
photo_url | yes
location_name | yes
is_tastemaker | no
is_friend | no








## My Top5s

Required authentication.

### Request

~~~HTTP
GET /me/top5s HTTP/1.1
~~~

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": [
    {
      "category_id": 1,
      "last_activity_date": "2015-06-10T10:23:52Z",
      "places": [
        {
          "place_id": 1,
          "title": "Canter's Deli",
          "lat": 14.1234,
          "lon": 50.213,
          "news": true
        },
        {
          "place_id": 2,
          "title": "Joe's Pizza",
          "lat": 14.1234,
          "lon": 50.213,
          "news": false
        }
      ]
    },
    ...
  ]
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
category_id | no
last_activity_date | no       
places | no       | list of places
_place_id | no       | 
_title | no       | place title
_lat, _lon | no       | location
_news | yes      | news for place





## Add Twitter Account

### Request

Required authentication. 

~~~HTTP
POST /me/twitter HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
    "twitter_token": "tok",
    "twitter_token_secret": "token secret"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
twitter_token |  | no | 
twitter_token_secret |  | no | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~


## Update Twitter Account

### Request

Required authentication. 

~~~HTTP
PUT /me/twitter HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
    "twitter_id": "283425235",
    "twitter_name": "name",
    "twitter_token": "tok",
    "twitter_token_secret": "token secret"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
twitter_id |  | no | 
twitter_name |  | no | 
twitter_token |  | no | 
twitter_token_secret |  | no | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~



## Delete Twitter Account

### Request

Required authentication. 

~~~HTTP
DELETE /me/twitter HTTP/1.1
~~~

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~






## Add Facebook Account

### Request

Required authentication. 

~~~HTTP
POST /me/facebook HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
    "facebook_token": "tok"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
facebook_token |  | no | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~


## Update Facebook Account

### Request

Required authentication. 

~~~HTTP
PUT /me/facebook HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
    "facebook_id": "283425235",
    "facebook_name": "name",
    "facebook_token": "tok"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
facebook_id |  | no | 
facebook_name |  | no | 
facebook_token |  | no | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~



## Delete Facebook Account

### Request

Required authentication. 

~~~HTTP
DELETE /me/facebook HTTP/1.1
~~~

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~




## Update Locality

### Request

Required authentication. 

~~~HTTP
PUT /me/locality HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
    "postal_code": "90210",
    "locality": "Beverly Hills",
    "province": "Los Angeles",
    "state": "California",
    "state_code": "CA"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
postal_code |  | no | zip code
locality |  | no | city name
province |  | no | county or province name
state |  | no | state name
state_code |  | no | 2 letter US state code

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~





## Upload Profile Picture

### Request

Required authentication. 

~~~HTTP
POST /me/picture HTTP/1.1
~~~

Multipart image POST parameter


Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
image |  | no | multipart file

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~

