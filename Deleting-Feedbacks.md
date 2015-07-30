## Content

* [Add Feedback](#add-feedback) - *POST /deleting-feedbacks*


#### Deleting Feedbacks Reasons
* `UnhappyWithQuality` - Someone created a list for category
* `UnhappyWithService` - Someone removed a place from list in category
* `FoundBetter` - Someone updated a list for category


## Add Feedback

### Request
Required authentication.

~~~HTTP
POST /deleting-feedbacks HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
  "place_id": 1,
  "top5_id": 1,
  "reason": "UnhappyWithQuality",
  "note": "The place became awful"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
place_id |  | no | 
top5_id |  | no | 
reason |  | no | [Deleting Feedbacks Reasons](#deleting-feedbacks-reasons)
note |  | yes | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~




