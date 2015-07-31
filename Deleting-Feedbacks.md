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
  "reasons": "UnhappyWithQuality,UnhappyWithService",
  "note": "The place became awful"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
place_id |  | no | 
top5_id |  | no | 
reasons |  | no | [Deleting Feedbacks Reasons](#deleting-feedbacks-reasons) separated by commas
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




