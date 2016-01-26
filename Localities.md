## Content

* [Search Localities](#search-localities) - *GET /localities/search?q=*
* [Search Localities with Postal Code](#search-localities-with-postal-code) - *GET /localities/search?postal_code=*



## Search Localities

### Request

~~~HTTP
GET /localities/search?q=los HTTP/1.1
~~~

Parameter | Length | Optional | More info
--------- | ------ | -------- | ---------
q |  | no | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": {
    "states": [
      {
        "state": "New Hampshire",
        "state_code": "NH",
        "text": "New Hampshire"
      },
      ...
    ],
    "provinces": [
      {
        "province": "New Castle",
        "state": null,
        "state_code": "AP",
        "text": "New Castle, AP"
      },
      ...
    ],
    "localities": [
      {
        "locality": "New Albany",
        "province": "Bradford",
        "state": "Pennsylvania",
        "state_code": "PA",
        "text": "New Albany, Bradford, PA"
      },
      ...
    ]
  }
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
sates | no | results for states
provinces | no | results for counties / provinces
localities | no | results for cities
_locality | yes | = city
_province | yes | = county / province
_state | no | state name
_state_code | no | 2 letters state code
_text | no | string representation of locality



## Search Localities with Postal Code

### Request

~~~HTTP
GET /localities/search?postal_code=11230 HTTP/1.1
~~~

Parameter | Length | Optional | More info
--------- | ------ | -------- | ---------
postal_code |  | no | 

### Response

~~~HTTP
HTTP/1.1 200 OK
~~~

~~~JSON
{
  "success": true,
  "result": [
    {
      "postal_code": "11230",
      "locality": "Brooklyn",
      "province": "Kings",
      "state": "New York",
      "state_code": "NY",
      "text": "Brooklyn, Kings, NY"
    },
    ...
  ]
}
~~~

Parameter | Optional | More info
--------- | -------- | ---------
_postal_code | no | zip code
_locality | no | = city
_province | no | = county / province
_state | no | state name
_state_code | no | 2 letters state code
_text | no | string representation of locality



