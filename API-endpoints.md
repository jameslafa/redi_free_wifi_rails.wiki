# Redi free wifi API

Out API is a [Restful API](https://en.wikipedia.org/wiki/Representational_state_transfer).

## Configuration

**Route url**: [https://redi-free-wifi.herokuapp.com/](https://redi-free-wifi.herokuapp.com/)

The API expect JSON and return JSON. The following headers should be present in the requests:

````
Accept:application/json
Content-Type:application/json
````

## Authentication

The API is using [Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication).

The following header should be present in the requests

````
Authorization:Basic HASH_CONTAINING_ENCODED_USER_AND_PASSWORD
````

## Endpoints

### List venues

**Route**: `GET    /venues`

**Status**: 200 OK

**Response**:

````json
[{
	"id": 1,
	"name": "St. Oberholz",
	"description": "2-story bar-restaurant, in a 19th-century building, with a daily changing menu, snacks \u0026 bagels.",
	"category": "bar",
	"address": "Rosenthaler Str. 72A, 10437 Berlin",
	"latitude": 52.5294799,
	"longitude": 13.401931,
	"created_at": "2016-11-15T06:46:02.399Z",
	"updated_at": "2016-11-15T06:46:02.399Z",
	"url": "https://redi-free-wifi.herokuapp.com/venues/1.json"
}, {
	"id": 3,
	"name": "Kaschk",
	"description": "Craft Beer, Shuffleboard \u0026 Coffee. Very fast and free internet connection. Password displayed behind the bar",
	"category": "bar",
	"address": "Linienstraße 40, 10178 Berlin",
	"latitude": 52.5283261,
	"longitude": 13.4077942,
	"created_at": "2016-11-15T08:07:01.969Z",
	"updated_at": "2016-11-15T08:10:11.330Z",
	"url": "https://redi-free-wifi.herokuapp.com/venues/3.json"
}]
````

### Get venue's detail

**Route**: `GET    /venues/:id`

**Status**: 200 OK

**Response**:

````json
{
	"id": 1,
	"name": "St. Oberholz",
	"description": "2-story bar-restaurant, in a 19th-century building, with a daily changing menu, snacks \u0026 bagels.",
	"category": "bar",
	"address": "Rosenthaler Str. 72A, 10437 Berlin",
	"latitude": 52.5294799,
	"longitude": 13.401931,
	"created_at": "2016-11-15T06:46:02.399Z",
	"updated_at": "2016-11-15T06:46:02.399Z",
	"url": "https://redi-free-wifi.herokuapp.com/venues/1.json"
}
````

### Delete existing venue

**Route**: `DELETE    /venues/:id`

**Status**: 204 No Content

**Response**: no content


### Create a new venue

**Route**: `POST   /venues`

**Status**: 201 Created

**Body**:

````json
{
	"name": "Oslo Kaffebar",
	"description": "Nice Café close to Nordbahnhof.",
	"category": "bar",
	"address": "Eichendorffstraße 13, 10115 Berlin",
	"latitude": 52.5310214,
	"longitude": 13.3868665
}
````

**Response**:

````json
{
  "id": 6,
  "name": "Oslo Kaffebar",
  "description": "Nice Café close to Nordbahnhof.",
  "category": "bar",
  "address": "Eichendorffstraße 13, 10115 Berlin",
  "latitude": 52.5310214,
  "longitude": 13.3868665,
  "created_at": "2016-11-15T09:08:33.069Z",
  "updated_at": "2016-11-15T09:08:33.069Z",
  "url": "https://redi-free-wifi.herokuapp.com/venues/6.json"
}
````

### Update an existing venue

**Route**: `PATCH  /venues/:id`

**Status**: 201 Created

**Body**:

````json
{
	"description": "Nice Café close to Nordbahnhof. The wifi connection is great."
}
````

**Response**:

````json
{
  "id": 6,
  "name": "Oslo Kaffebar",
  "description": "Nice Café close to Nordbahnhof. The wifi connection is great.",
  "category": "bar",
  "address": "Eichendorffstraße 13, 10115 Berlin",
  "latitude": 52.5310214,
  "longitude": 13.3868665,
  "created_at": "2016-11-15T09:08:33.069Z",
  "updated_at": "2016-11-15T09:11:28.692Z",
  "url": "https://redi-free-wifi.herokuapp.com/venues/6.json"
}
````
