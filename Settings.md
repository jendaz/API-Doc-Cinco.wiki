## Content

* [My Settings](#my-settings) - *GET /settings*
* [Update Settings](#update-settings) - *PUT /settings*


## My Settings

### Request

Required authentication.

~~~HTTP
GET /settings HTTP/1.1
~~~

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success":true,
  "result": {
    "notify_friends_activity": true,
    "notify_top5_updates": true,
    "notify_marketing": true,
    "autoshare_twitter": true,
    "autoshare_facebook": true
  }
}
~~~

Parameter               | Optional | More info
----------------------- | -------- | ---------
notify_friends_activity | no 
notify_top5_updates     | no | not used yet
notify_marketing        | no | not used yet
autoshare_twitter       | no
autoshare_facebook      | no | not used




## Update Settings

It will update only not null parameters.

### Request

Required authentication.

~~~HTTP
PUT /settings HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
  "notify_friends_activity": true,
  "notify_top5_updates": true,
  "notify_marketing": false,
  "autoshare_twitter": null,
  "autoshare_facebook": null
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
notify_friends_activity |  | yes | 
notify_top5_updates |  | yes | not used yet
notify_marketing |  | yes | not used yet
autoshare_twitter |  | yes | 
autoshare_facebook |  | yes | not used yet

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~


