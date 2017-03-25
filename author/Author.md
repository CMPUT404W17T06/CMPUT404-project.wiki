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
    "displayName": "user",
    "github": "https://github.com/user/",
    "host": "http://service/",
    "id": "http://service/author/abc0edbdf636417893b7d13ba8d90f10/",
    "url": "http://service/author/abc0edbdf636417893b7d13ba8d90f10/",
    "friends": [
        {
            "displayName": "user2",
            "host": "http://service/",
            "id": "http://service/author/3b2603ff28d3478ca54b0d44d6a67e31/",
            "url": "http://service/author/3b2603ff28d3478ca54b0d44d6a67e31/"
        },
        {
          "..."
        }
    ],
}
```

###### Notes
* When gathering friends, if the node cannot authenticate with a remote server
  to get information about a user fields will be filled in as well as possible.
  This means `host`, `id`, and `url` will be set to a parsed version of the
  remote user's id, but username will be set to `UnkownRemoteUser` since it
  couldn't be determined from the id url.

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
