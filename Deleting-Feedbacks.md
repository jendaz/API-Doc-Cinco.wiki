## Content

* [Add Feedback](#add-feedback) - *POST /deleting-feedbacks* - **DONE**


#### Deleting Feedbacks Reasons
* `UnhappyWithQuality` - Unhappy With The Quality
* `UnhappyWithService` - Unhappy With The Service
* `FoundBetter` - Found Something Better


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




