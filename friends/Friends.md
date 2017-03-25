This endpoint can be used to deal with friends.

### Table of Contents
* [Accessing](#accessing)
* [GET](#get)

# Accessing
This endpoint can be accessed through:
```json
GET http://service/author/<uuid>/friends/
```

# GET
Retrieves a specific author's friends.

### Return
Status code `200` with body:
```json
{
    "query": "friends",
    "authors": [
      "http://service/author/f0601cbd383847b99bc02cac5400947b/",
      "http://service/author/abc0edbdf636417893b7d13ba8d90f10/",
      "http://service/author/7d449ca339fd44b0b7bd07893a18df7f/"
    ]
}
```

### Errors
#### 400 Bad Request
The request was not valid for some reason, see example responses for cases.

##### Example Responses
###### Bad Resource id
```json
{
    "author_id": "http://service/author/a"
}
```

#### 404 Not Found
##### Example Response
```json
{
    "author_id": "http://service/author/c03f8127e3be4d5898a46e821e0c7200/"
}
```
