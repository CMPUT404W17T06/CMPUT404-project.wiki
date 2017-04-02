This endpoint can be used for creating a friend request.

### Table of Contents
* [Accessing](#accessing)
* [POST](#post)

# Accessing
This endpoint can be accessed through:
```json
POST http://service/friendrequest/
```

# POST
Creates a friend request for a user and another (remote) user. Accepts a JSON
body detailing a new friend request.

### Return
Status code `200` with body:
```json
{
    "query": "friendrequest",
    "author.id": "http://service/author/abc0edbdf636417893b7d13ba8d90f10/",
    "friend.id": "http://service/author/3b2603ff28d3478ca54b0d44d6a67e31/",
    "success": true
}
```

##### Required Body Fields
* `query`
* `author`
   * `id`
   * `host`
   * `displayName`
* `friend`
   * `id`
   * `host`
   * `displayName`

##### Optional Body Fields
* `author`
  * `url`
  * `github`
* `friend`
  * `url`
  * `github`

### Errors
#### 400 Bad Request
The request was not valid for some reason, see example responses for cases. Note
the dotted notation to denote that offending fields are in enclosed objects.

##### Example Responses
###### Malformed JSON
```json
{
    "json": "{"
}
```

###### Bad `query` field
```json
{
    "query": "newFriendRequest"
}
```

###### Bad `id` field in `author`
```json
{
    "author.id": "http:service/author/a"
}
```

###### Bad `host` field in `author`
```json
{
    "author.host": "http:service/"
}
```

###### Bad `url` field in `author`
```json
{
    "author.url": "http:service/"
}
```

###### Bad `github` field in `author`
```json
{
    "author.github": "http:github/"
}
```

###### Bad `id` field in `friend`
```json
{
    "friend.id": "http:service/author/a"
}
```

###### Bad `host` field in `friend`
```json
{
    "friend.host": "http:service/"
}
```

###### Bad `url` field in `friend`
```json
{
    "friend.url": "http:service/"
}
```

###### Bad `github` field in `friend`
```json
{
    "friend.github": "http:github/"
}
```

#### 404 Not Found
The local author that this friend request should have been attached to did not
exist.

##### Example Respose
```json
{
    "author.id": "http://service/author/dbc0edbdf636417893b7d13ba8d90f10/"
}
```

#### 409 Conflict
A friend request with these parameters already exists or the requested user
is already friends, there was no reason to remake it.

##### Example Response
```json
{
    "query": "friendrequest",
    "author.id": "http://service/author/abc0edbdf636417893b7d13ba8d90f10/",
    "friend.id": "http://service/author/3b2603ff28d3478ca54b0d44d6a67e31/"
}

```

#### 422 Unproccessable Entity
The server could not complete the request due to missing fields. Note the dotted
notation to denote that fields are missing from enclosed objects.

##### Example Response
```json
{
    "required": [
        "author.id",
        "friend.displayName"
    ]
}
```
