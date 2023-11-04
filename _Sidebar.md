# API contract

## Get Feathers

### Request
- URI: `/feathers/{id}`
- HTTP Verb: `GET`
- Body: `None`

### Response:
#### HTTP Status:

`200 OK` if the user is authorized and the Feather was successfully retrieved

`403 UNAUTHORIZED` if the user is unauthenticated or unauthorized

`404 NOT FOUND` if the user is authenticated and authorized but the Feather cannot be found

#### Response Body Type: `JSON`

#### Example Response Body:
```json
{
  "id": 99,
  "account": {
    "id": "12312412114",
    "username": "xd",
    "avatar": "xd.png"
  }
  "created_at": "2023-11-04T18:23:19.788Z"
  "content": "Insightful comment."
}
```