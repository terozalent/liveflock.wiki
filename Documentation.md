# API contract

This is an API contract that defines:
* How should API consumers interact with the API
* What data do consumers need to send in various scenarios
* What data should the API return to consumers, and when
* What does the API communicate when it is used incorrectly (or something goes wrong)

If you intend to interact with our application via API, please familiarize yourself with the following contact. 

## Get Feather

**Request**
- URI: `/feathers/{id}`
- HTTP Verb: `GET`
- Body: `None`

**Response:**

HTTP Status:

`200 OK` if the user is authorized and the Feather was successfully retrieved

`401 UNAUTHORIZED` if the user is unauthenticated or unauthorized

`404 NOT FOUND` if the user is authenticated and authorized, but the Feather cannot be found

Response Body Type: `JSON`

Example Response Body (200 OK):
```json
{
  "id": 99,
  "account": {
    "id": "12312412114",
    "username": "xd",
    "avatar": "xd.png"
  },
  "created_at": "2023-11-04T18:23:19.788Z",
  "content": "Insightful comment."
}
```

Example Response Body (403 UNAUTHORIZED):
```json
{
  "error": "Unauthorized",
  "message": "Invalid or expired access token."
}
```

Example Response Body (404 NOT FOUND):
```json
{
  "error": "Request failed",
  "details": [
    "Feather with such id doesn't exist."
  ]
}
```

## Create Feather

**Request**
- URI: `/feathers`
- HTTP Verb: `POST`
- Body: 
```json
{
  "content": "Insightful comment."
}
```

**Response:**

HTTP Status:

`201 CREATED` if the user is authorized and the Feather was successfully created

`402 BAD REQUEST` if the user is authenticated and authorized, but the Feather cannot be created due to invalid request data or missing required fields

`403 UNAUTHORIZED` if the user is unauthenticated or unauthorized

Response Body Type: `JSON`

Example Response Body (201 CREATED):
```json
{
  "id": 99,
  "account": {
    "id": "12312412114",
    "username": "xd",
    "avatar": "xd.png"
  },
  "created_at": "2023-11-04T18:23:19.788Z",
  "content": "Insightful comment."
}
```

Example Response Body (403 UNAUTHORIZED):
```json
{
  "error": "Unauthorized",
  "message": "Invalid or expired access token."
}
```

Example Response Body (404 BAD REQUEST):
```json
{
  "error": "Content failed",
  "details": [
    "Title is required."
  ]
}
```

## Update Feather

**Request**
- URI: `/feathers/{id}`
- HTTP Verb: `PUT`
- Body: 
```json
{
  "content": "New insightful comment."
}
```

**Response:**

HTTP Status:

`200 OK` if the user is authorized and the Feather was successfully updated

`402 BAD REQUEST` if the user is authenticated and authorized, but the Feather cannot be updated due to invalid request data or missing required fields

`403 UNAUTHORIZED` if the user is unauthenticated or unauthorized

`404 NOT FOUND` if the user is authenticated and authorized, but the Feather cannot be found

Response Body Type: `JSON`

Example Response Body (200 OK):
```json
{
  "id": 99,
  "account": {
    "id": "12312412114",
    "username": "xd",
    "avatar": "xd.png"
  },
  "created_at": "2023-11-04T18:23:19.788Z",
  "content": "New insightful comment."
}
```

Example Response Body (402 BAD REQUEST):
```json
{
  "error": "Content failed",
  "details": [
    "Title is required."
  ]
}
```

Example Response Body (403 UNAUTHORIZED):
```json
{
  "error": "Unauthorized",
  "message": "Invalid or expired access token."
}
```

Example Response Body (404 NOT FOUND):
```json
{
  "error": "Request failed",
  "details": [
    "Feather with such id doesn't exist."
  ]
}
```

## Delete Feather

**Request**
- URI: `/feathers/{id}`
- HTTP Verb: `DELETE`
- Body: `None`

**Response:**

HTTP Status:

`200 OK` if the user is authorized and the Feather was successfully deleted

`403 UNAUTHORIZED` if the user is unauthenticated or unauthorized

`404 NOT FOUND` if the user is authenticated and authorized, but the Feather cannot be found

Response Body Type: `JSON`

Example Response Body (200 OK):
```json
{
  "id": 99,
  "account": {
    "id": "12312412114",
    "username": "xd",
    "avatar": "xd.png"
  },
  "created_at": "2023-11-04T18:23:19.788Z",
  "content": "New insightful comment."
}
```

Example Response Body (403 UNAUTHORIZED):
```json
{
  "error": "Unauthorized",
  "message": "Invalid or expired access token."
}
```

Example Response Body (404 NOT FOUND):
```json
{
  "error": "Request failed",
  "details": [
    "Feather with such id doesn't exist."
  ]
}
```