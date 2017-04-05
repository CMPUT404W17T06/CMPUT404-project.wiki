These endpoints can be used to ask if an author is friends with another author.

### Table of Contents
* [Accessing](#accessing)
* [GET](#get)
* [POST](#post)

# Accessing
This endpoint can be accessed through:
```json
GET http://service/author/<uuid>/friends/otherservice/author/<uuid>/
POST http://service/author/<uuid>/friends/
```

# GET
Asks if an author is friends with a single other author.

###### Notes
* The first part of the URL (i.e. `http://service/author/<uuid>/`) must be the
  author id URL for a local author.
* The second part of the URL (i.e. `otherservice/author/<uuid>/`) prepended with
  either `http://` or `https://` must be a valid author URL locally or remotely.

### Return
Status code `200` with body:
```json
{
    "query": "friends",
    "authors": [
        "http://service/author/abc0edbdf636417893b7d13ba8d90f10/",
        "http://otherservice/author/3b2603ff28d3478ca54b0d44d6a67e31/"
    ],
    "friends": false
}
```

### Errors
#### 400 Bad Request
###### Bad resource id
```json
{
    "author_id": "http://service/author/a"
}
```

#### 404 Not Found
The local author that this friend request should have been attached to did not
exist.

# POST
Asks if multiple authors are friends with the author in question. Given a list
of author ids this endpoint returns a list of the given authors who are friends
with the chosen author.

### Return
Status code `200` with body:
```json
{
    "query": "friends",
    "author": "http://service/author/abc0edbdf636417893b7d13ba8d90f10/",
    "friends": [
        "http://service/author/5063dcf84fee4f4f8c5b67e6b520bff0/",
        "http://service/author/c03f8127e3be4d5898a46e821e0c7200/"
    ]
}
```

##### Required Body Fields
* `query`
* `author`
* `authors`

###### Notes
* `authors` is a list of author id URLs

### Errors
#### 400 Bad Request
The request was not valid for some reason, see example responses for cases.\

###### Malformed JSON
```json
{
    "json": "{"
}
```

###### Bad resource id
```json
{
    "author.id": "http://service/author/abc0edbdf636417893b7d13ba8d90f1/"
}
```

###### Bad `query` field
```json
{
    "query": "areWeFriends"
}
```

###### Bad `author` field
```json
{
    "author": "htt//service/author/abc0edbdf636417893b7d13ba8d90f1/"
}
```

###### Bad `authors` field
```json
{
    "authors": "http://service/author/abc0edbdf636417893b7d13ba8d90f1/"
}
```

###### Bad url in `authors` field
```json
{
    "authors": [
        "http://serivice/author/abc0edbdf636417893b7d13ba8d90f10/",
        "http//service/author/5063dcf84fee4f4f8c5b67e6b520bff0/"
    ]
}
```

###### Mismatched `author` and POST destintion
```json
{
    "author.id": "http://service/author/abc0edbdf636417893b7d13ba8d90f10/",
    "query.author": "http://service/author/bd9fcc98abab4bec867b9a2b3e2128ad/"
}
```

#### 404 Not Found
The local author that this friend request should have been attached to did not
exist.

#### 422 Unproccessable Entity
The server could not complete the request due to missing fields.
```json
{
    "required": [
        "query"
    ]
}
```
