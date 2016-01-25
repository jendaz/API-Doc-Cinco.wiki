## Content

* [Get All Categories](#get-all-categories) - *GET /categories*



## Get All Categories

### Request

~~~HTTP
GET /categories HTTP/1.1
~~~

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "date": "2015-12-31T12:00:00Z",
  "result": [
    {
      "category_id": 1000,
      "title": "Must Try",
      "special": true,
      "image": "cat-img-must-try.jpg"
    },
    {
      "category_id": 1,
      "title": "Bars",
      "image": "cat-img-bars.jpg",
      "factual_categories": [
        312
      ],
      "factual_cuisines": [
        "Gastropub"
      ],
      "factual_params": null
    },
    {
      "category_id": 12,
      "title": "Gluten Free",
      "image": "http://www.cincoapp.com/images/cat-img-gluten-free.jpg",
      "factual_categories": null,
      "factual_cuisines": null,
      "factual_params": {
        "options_glutenfree": true
      }
    },
 
    ...
  ]
}
~~~

Parameter    | Optional  | More info
------------ | --------- | ---------
date         | no        | last update
id           | no
title        | no  
special      | yes       | special category flag
image        | no        | local image name or image url
factual_categories | yes | array of factual category int ids
factual_cuisines   | yes | array of factual cuisines strings
factual_params     | yes | boolean key value pairs of factual flags

