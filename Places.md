## Content

* [Get Place by ID](#get-place-by-id) - *GET /places/1* - **DONE**
* [Get Place by Factual ID](#get-place-by-factual-id) - *GET /places?factual_id=* - **DONE**
* [Top5Hottest](#top5hottest) - *GET /places/top5hottest* - **DONE**
* [Search Predict](#search-predict) - *GET /places/search/predict?q=&lat=&lng=&category_ids=&locality=* - **DONE**
* [Search](#search) - *GET /places/search?q=&lat=&lng=&category_ids=&locality=* - **DONE**
* [Get Friends for Place](#get-friends-for-place) - *GET /places/4/friends* - DONE without paging
* [Add High5](#add-high5) - *POST /places/1/high5s* - **DONE**
* [Remove High5](#remove-high5) - *DELETE /places/1/high5s* - **DONE**



## Get Place by ID

Required authentication.

### Request

~~~HTTP
GET /places/1 HTTP/1.1
~~~

Parameter            | Optional | More info
-------------------- | -------- | ---------
place_id | no      

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": {
    "place_id": 3,
    "factual_id": "41fda753-bbab-4003-92de-e2c1b402dda0",
    "title": "Pizza Next Door",
    "address": "806 W 8th St\nLos Angeles, CA 90017",
    "lat": 34.047447,
    "lon": -118.260408,
    "locality": "Los Angeles",
    "phone": "(213) 622-6595",
    "email": null,
    "web": "http://www.pizzanextdoor.com",
    "opening_hours": [
      "Mon-Fri 10:00 AM-9:00 PM",
      "Sat 11:00 AM-9:00 PM"
    ],
    "opening_hours2": [
      {
        "day": "Mon-Fri",
        "time": "10:00AM - 9:00PM"
      },
      {
        "day": "Sat",
        "time": "11:00AM - 9:00PM"
      }
    ],
    "trending": 0,
    "top5_adding": 0,
    "top5_removing": 0,
    "todo_adding": 0,
    "todo_removing": 0,
    "high5s": 0,
    "tastemakers_lists": 0,
    "is_high5d": false,
    "in_todo": true,
    "factual_filters": "{\"category_ids\":[363],\"cuisine\":[\"Pizza\",\"American\",\"Kosher\",\"Cafe\",\"Italian\"],\"kids_goodfor\":true,\"meal_dinner\":true,\"meal_lunch\":true}"
  }
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
place_id | no
factual_id | no
title | no     
address | no       | string address
lat | no       | latitude
lon | no       | longitude
locality | no
phone | yes
email | yes
web | yes
opening_hours | yes | array of strings
opening_hours2 | yes | array of structured strings
_day | no
_time | no
trending | no | -1 = decline, 0 = steady, 1 = growth
top5_adding | no
top5_removing | no
todo_adding | no
todo_removing | no
high5s | no
tastemakers_lists | no | number of tastemakers who has this place in their top5
is_high5d | no
in_todo | no
factual_filters | string json factual filter




## Get Place by Factual ID

Required authentication.

### Request

~~~HTTP
GET /places?factual_id=41fda753-bbab-4003-92de-e2c1b402dda0 HTTP/1.1
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
factual_id |  | no | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": {
    "place_id": 3,
    "factual_id": "41fda753-bbab-4003-92de-e2c1b402dda0",
    "title": "Pizza Next Door",
    "address": "806 W 8th St\nLos Angeles, CA 90017",
    "lat": 34.047447,
    "lon": -118.260408,
    "locality": "Los Angeles",
    "phone": "(213) 622-6595",
    "email": null,
    "web": "http://www.pizzanextdoor.com",
    "opening_hours": [
      "Mon-Fri 10:00 AM-9:00 PM",
      "Sat 11:00 AM-9:00 PM"
    ],
    "opening_hours2": [
      {
        "day": "Mon-Fri",
        "time": "10:00AM - 9:00PM"
      },
      {
        "day": "Sat",
        "time": "11:00AM - 9:00PM"
      }
    ],
    "trending": 0,
    "top5_adding": 0,
    "top5_removing": 0,
    "todo_adding": 0,
    "todo_removing": 0,
    "high5s": 0,
    "tastemakers_lists": 0,
    "is_high5d": false,
    "in_todo": true,
    "factual_filters": "{\"category_ids\":[363],\"cuisine\":[\"Pizza\",\"American\",\"Kosher\",\"Cafe\",\"Italian\"],\"kids_goodfor\":true,\"meal_dinner\":true,\"meal_lunch\":true}"
  }
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
place_id | no
factual_id | no
title | no     
address | no       | string address
lat | no       | latitude
lon | no       | longitude
locality | no
phone | yes
email | yes
web | yes
opening_hours | yes | array of strings
opening_hours2 | yes | array of structured strings
_day | no
_time | no
trending | no | -1 = decline, 0 = steady, 1 = growth
top5_adding | no
top5_removing | no
todo_adding | no
todo_removing | no
high5s | no
tastemakers_lists | no | number of tastemakers who has this place in their top5
is_high5d | no
in_todo | no
factual_filters | string json factual filter







## Search

Required authentication. Enables pagination.

### Request

If gps is set, locality filter is ignored.

~~~HTTP
GET /places/search?q=pizza&lat=34.098117&lng=-118.32764&category_ids=1,2,3&locality=LA HTTP/1.1
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
q |  | yes      | search term - all places without term
lat, lon |  | yes      | location latitude and longitude - search is ordered by distance
category_ids |  | yes      | category filter - no filter without ids
locality | | yes | = city
province | | yes | = county or province
state_code | | yes | 2 letters US state code


### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "total_count": 75,
  "result": [
    {
      "factual_id": "09c85006-8236-4de5-867e-928fc51e7411",
      "title": "Pitfire Pizza",
      "address": "2018 Westwood Blvd\nLos Angeles, CA 90025",
      "lat": 34.046531,
      "lon": -118.433862,
      "locality": "Los Angeles"
    },
    {
      "factual_id": "3effec51-7fde-4f50-a253-0c6d6d66cd32",
      "title": "Pizza Italia",
      "address": "311 W 7th St\nLos Angeles, CA 90014",
      "lat": 34.045586,
      "lon": -118.253788,
      "locality": "Los Angeles",
      "place_id": 29,
      "high5s": 0,
      "tastemakers_lists": 2,
      "friends_lists": 1
    }, 
    ...
  ]
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
factual_id | no
title | no     
address | no       | string address
lat | no       | latitude
lon | no       | longitude
locality | no
place_id | yes      | internal db id
high5s | yes
tastemakers_lists | yes
friends_lists | yes







## Search Predict

Required authentication

### Request

If gps is set, locality filter is ignored.

~~~HTTP
GET /places/search?q=pizza&lat=34.098117&lng=-118.32764&category_ids=1,2,3&locality=LA HTTP/1.1
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
q |  | yes      | search term - all places without term
lat, lon |  | yes      | location latitude and longitude - search is ordered by distance
category_ids |  | yes      | category filter - no filter without ids
locality | | yes | = city
province | | yes | = county or province
state_code | | yes | 2 letters US state code


### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "total_count": 75,
  "result": [
    {
      "title": "Pizza Buona"
    }, 
    ...
  ]
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
place_id | yes      | internal db id
factual_id | no
title | no     
address | no       | string address
lat | no       | latitude
lon | no       | longitude
high5s | yes
tastemakers_lists | yes
friends_lists | yes







## Get Friends for Place

Required authentication. Enables pagination.

### Request

~~~HTTP
GET /places/4/friends HTTP/1.1
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
place_id |  | no | 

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
      "user_id": 21,
      "first_name": "Jay",
      "last_name": "Z",
      "photo_url": "http://upload.wikimedia.org/wikipedia/commons/9/9c/Jay-Z_@_Shawn_'Jay-Z'_Carter_Foundation_Carnival_(crop_2).jpg",
      "location_name": "LA",
      "is_tastemaker": true
    },
    ...
  ]
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
user_id | no | 
first_name | no | 
last_name | no | 
photo_url | yes | 
location_name | yes | 
is_tastemaker | no | 







## Add High5

Required authentication.

### Request

~~~HTTP
POST /places/1/high5s HTTP/1.1
~~~


Parameter  | Length        | Optional | More info
---------- | ------------- | -------- | ---------
place_id   |               | no


### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~



## Remove High5

Required authentication.

### Request

~~~HTTP
DELETE /places/1/high5s HTTP/1.1
~~~

Parameter  | Length        | Optional | More info
---------- | ------------- | -------- | ---------
place_id   |               | no


### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~

