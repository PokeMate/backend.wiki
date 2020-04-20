# Endpoints

This section describes the available endpoints provided by the Pokemate API.

:closed_lock_with_key: Protected endpoints are marked with the lock symbol. Upon successful sign-up and log-in, a JWT token is used to access protected enpoints.

```bash
Authorization: Bearer <token>
```

## Overview

- [User](#User)
  - [Sign-up](#sign-up)
  - [Login](#login)
- [Pokemons](#pokemons)
  - [Pokedex](#pokedex)
  - [Pokemon Details](#pokemon-details)

- [Dates](#Dates)
  - [Create Date](#create-date)
  - [Previous Dates](#previous-dates)
  - [Date Details](#date-details)



## User

### Sign-up

`POST /signup`

Endpoint to sign up a user and request a JWT which is needed for authorized requests.

Required JSON data in body:

| Parameter  | Type     | Required | Description     |
| ---------- | -------- | -------- | --------------- |
| `email`    | `string` | `yes`    | user's email    |
| `password` | `int`    | `yes`    | hashed password |

Example request:

```bash
curl --location --request POST 'localhost:8080/signup' \
--header 'Content-Type: application/json' \
--data-raw '{
	"email": "Simon",
	"password":"$2y$12$LmYcVgfHzwDvHOFzGCOmu0jAs50zr1JwZG2bQWuH5zXaoRKsdFsS"
}'
```

Example response:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}
```

### Login

`POST /login`

Analog to signup endpoint

## Pokemons

### Pokedex

`GET /pokemons?name=<name>&limit=<limit>&generations=<gen1>,<gen2>&types=<grass>,<poison>,<fire>&owned=<owned>`

List of pokemons which can be filtered with the follwoing parameters.

| Parameter     | Type       | Required | Default Value | Description                                      |
| ------------- | ---------- | -------- | ------------- | ------------------------------------------------ |
| `name`        | `string`   | `no`     | `''`          | search string for pokemon name                   |
| `limit`       | `int`      | `no`     | `100`         | limit number of Pokemons                         |
| `generations` | `[string]` | `no`     | `[]`          | list or generations                              |
| `types`       | `[string]` | `no`     | `[]`          | list or pokemon types                            |
| `owned_by`    | `string`   | `no`     | `''`          | id of user to only show the pokemons a user owns |

### Pokemon Details

`GET /pokemons/<id>`

Details to an individual Pokemon given its Pokedex id.

| Parameter | Type  | Required | Description |
| --------- | ----- | -------- | ----------- |
| `id`      | `int` | `yes`    | Pokemon id  |

Example request:

```bash
curl --location --request GET 'localhost:8080/pokemon/1'
```

Example response:

```json
{
  "id": 1,
  "name": "bulbasaur",
  "img_url": "http://localhost:8080/api/v1/pokemon-form/1/",
  "generation": 1,
  "is_legendary": true,
  "weight": 58,
  "fetishes": [{
     "name":"Likes slimy Pokemons.",
     "icon":"😢"
  },{
     "name":"Likes lighter Pokemons.",
    "icon":"🤦🏼‍♂️"},
  }],
  "types": ["grass", "poison"],
  "attracted_types": ["grass", "fire"],
  "nogo_types": ["poison", "rock"],
  "fertility": 0.32,
  "attractivity": 0.47,
  "fitness": 0.87,
  "nogos": ["BMI > 35", "Arrogant legendary Pokemons."]
}
```

## Dates

### Create Date

`POST /dates` :closed_lock_with_key:

Send two pokemons on a date.

This is a protected enpoint. Make sure you use the JWT in the authorization header :

```bash
Authorization: Bearer <token>
```

Required JSON data in body:

| Parameter | Type  | Required | Description |
| --------- | ----- | -------- | ----------- |
| `id_0`    | `int` | `yes`    | pokemon id  |
| `id_1`    | `int` | `yes`    | pokemon id  |

Example request:

```bash
curl --location --request POST 'localhost:8080/pokemon' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c' \
--header 'Content-Type: application/json' \
--data-raw '{
	"id_0": 1,
	"id_1": 2
}'
```

Example response:

```json
{
  "date_id": 343
}
```

### Previous Dates

`GET /dates?finished=<finished>&successfull=<successfull>` :closed_lock_with_key:

Get the list of all your dates.

This is a protected enpoint. Make sure you use the JWT in the authorization header :

```bash
Authorization: Bearer <token>
```

| Parameter     | Type   | Required | Default Value | Description                  |
| ------------- | ------ | -------- | ------------- | ---------------------------- |
| `finished`    | `bool` | `no`     | `false`       | only return finished dates   |
| `successfull` | `bool` | `no`     | `100`         | only return successful dates |

### Date Details

`GET /date/<date_id>` :closed_lock_with_key:

Get the list of all your dates.

This is a protected enpoint. Make sure you use the JWT in the authorization header:

```bash
Authorization: Bearer <token>
```

| Parameter | Type  | Required | Description |
| --------- | ----- | -------- | ----------- |
| `date_id` | `int` | `yes`    | date id     |

Example response:

```json
{
  "date_id": 4,
  "successfull": false,
  "message": "It's a match!",
  "finished": true,
  "parent1_id": 43,
  "parent2_id": 122,
  "baby_id": 373,
  "date_start": 1585930153,
  "date_end": 1588930153,
  "rating_id": 2324
}
```

Note: 
- `date_start` and `date_end` are unix timestamps. 
- `message` is a random sentence from either a list of success or failure messages such as "Pikatchu was too intrusive. No match this time!"

## Rating

### Baby Rating

Rate the name, image and its fit of a new Pokemon.

`POST /rating/<id>`

| Parameter | Type  | Required | Description                                 |
| --------- | ----- | -------- | ------------------------------------------- |
| `name`    | `int` | `yes`    | given name rating                           |
| `image`   | `int` | `yes`    | given image rating                          |
| `rating`  | `int` | `yes`    | rating for how well the name fits the image |

`GET /rating/<id>`

Averages of all rating that this Pokemon has received.


Example Response:

```json
{
"id":1,
"name":0.4,
"image":0.5, 
"rating": 0.9
}
```

