## Content

* [Add Feedback](#add-feedback) - *POST /deletion-feedbacks*


#### Deleting Feedbacks Reasons
* `UnhappyWithFood` - Unhappy With Food
* `UnhappyWithService` - Bad Service
* `TooExpensive` - Too Expensive
* `HardToGetTable` - To Hard To Get A Table
* `HardToPark` - Parking Sucks
* `Other`

## Add Feedback

### Request
Required authentication.

~~~HTTP
POST /deletion-feedbacks HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
  "place_id": 1,
  "category_id": 1,
  "reasons": "UnhappyWithQuality,UnhappyWithService",
  "note": "The place became awful"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
place_id |  | no | 
category_id |  | no | 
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




