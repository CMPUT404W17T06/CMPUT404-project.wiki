This endpoint can be used to get single authors.

### Table of Contents
* [Accessing](#accessing)
* [GET](#get)

# Accessing
This endpoint can be accessed through:
```json
GET http://service/author/<uuid>/
```

# GET
Retrieves a specific author.

### Return
Status code `200` with body:
```json
{
    "displayName": "braedy",
    "github": "https://github.com/kuzi117/",
    "host": "http://localhost:8000/",
    "id": "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/",
    "url": "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/"
}
```

NOTE THAT FRIENDS AREN'T AVAILABLE YET (THEY ARE AVAILABLE BY DIRECT REQUEST,
NOT THROUGH THIS ENDPOINT)

### Errors
#### 400 Bad Request
The request was not valid for some reason, see example responses for cases.

##### Example Responses
###### Bad Resource id
```json
{
    "author_id": "http://localhost:8000/author/a"
}
```

#### 404 Not Found
##### Example Response
```json
{
    "author_id": "http://localhost:8000/author/c03f8127e3be4d5898a46e821e0c7200/"
}
```
