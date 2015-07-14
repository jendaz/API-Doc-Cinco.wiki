## Content

* [Get Activities for Category](#get-activities-for-category) - *GET /activities?category_id=* - **DONE**
* [Add Activity](#add-activity) - *POST /activities* - **DONE**



## Get Activities for Category

### Request

Required authentication.

~~~HTTP
GET /activities?category_id=1 HTTP/1.1
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
category_id | | no | filter by category ID

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": [
    {
      "activity_id": 1,
      "date": "2015-06-20T12:00:00Z",
      "type": "PlaceAdded",
      "user": {
        "user_id": 1,
        "first_name": "John",
        "last_name": "Doe"
      },
      "category_id": 1,
      "place": {
        "place_id": 1,
        "title": "Pizza Hut"
      },
      "additional_value": null
    }, 
    ...
  ]
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
id                   | no
date                 | no     
type                 | no       [Activity Types](#activity-types)
user                 | no
category_id          | no
place                | yes      
additional_value     | yes      


#### Activity Types
* PlaceAdded - Someone created a list for category
* PlaceRemoved - Someone removed a place from list in category
* ListUpdated - Someone updated a list for category
<!---
* 1 - Someone created a list for that category
* 2 - Someone added a place to their list in this category
* 3 - Someone moved a place up in their list in this category 
* 4 - Someone moved a place down in their list in this category 
* 5 - Someone removed a place from their list in this category
-->

## Add Activity

### Request

Required authentication.

~~~HTTP
POST /activities HTTP/1.1
Content-Type: application/json
~~~

~~~JSON
{
  "type": "PlaceAdded",
  "category_id": 1,
  "place_id": 1,
  "additional_value": "something to add"
}
~~~

Parameter | Length | Optional | More info
--------- | -------| -------- | ---------
type |  | no
category_id |  | no
place_id |  | yes
additional_value |  | yes

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true
}
~~~



