This endpoint can be used to interact with single, specific posts. This includes adding, retrieving, updating, and deleting individual posts.

### Table of Contents
* [Accessing](#accessing)
* [GET](#get)
* [POST](#post)
* [PUT](#put)
* [DELETE](#delete)

# Accessing
This endpoint can be accessed through:
```json
GET http://service/posts/<uuid>/
POST http://service/posts/<uuid>/
PUT http://service/posts/<uuid>/
DELETE http://service/posts/<uuid>/
```
`POST` and `PUT` require attached JSON bodies.

# GET
Retrieves a specific post.
### Return
Status code `200` with body:
```json
{
    "author": {
        "displayName": "braedy2",
        "github": "https://github.com/kuzi117",
        "host": "http://localhost:8000/",
        "id": "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/",
        "url": "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/"
    },
    "categories": [
        "category 1",
        "category 2"
    ],
    "comments": [
        {
            "author": {
                "displayName": "braedy2",
                "github": "https://github.com/kuzi117",
                "host": "http://localhost:8000/",
                "id": "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/",
                "url": "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/"
            },
            "comment": "comment 1",
            "contentType": "text/markdown",
            "id": "ae66c38a-3b36-47b2-9612-755d191debe4",
            "published": "2017-03-18T03:26:53.396844Z"
        }
    ],
    "content": "post content",
    "contentType": "text/markdown",
    "count": 1,
    "description": "description",
    "id": "http://localhost:8000/posts/c03f8127e3be4d5898a46e821e0c7200/",
    "origin": "http://localhost:8000/posts/c03f8127e3be4d5898a46e821e0c7200/",
    "published": "2017-03-18T03:24:06.710739Z",
    "size": 1,
    "source": "http://localhost:8000/posts/c03f8127e3be4d5898a46e821e0c7200/",
    "title": "title",
    "unlisted": false,
    "visibility": "PUBLIC"
}
```

### Errors
#### 400 Bad Request
The request was not valid for some reason, see example responses for cases.

##### Example Responses
###### Bad Resource id
```json
{
    "post.id": "http://localhost:8000/posts/a"
}
```

#### 404 Not Found
##### Example Response
```json
{
    "post.id": "http://localhost:8000/posts/c03f8127e3be4d5898a46e821e0c7200/"
}
```

# POST
Creates a new post. Accepts a JSON body detailing the new post.

##### Required Body Fields
 * `author`
 * `title`
 * `content`
 * `contentType`
 * `visibility`

##### Optional Body Fields
 * `published` (default `now`)
 * `unlisted` (default `False`)
 * `description` (default `empty`)
 * `categories` (default `[]`)
 * `visibleTo` (default `[]`)

###### Notes
 * `author` must be the id of an author that exists on this node
 * `contentType` must be one of `text/plain`, `text/markdown`, `image/*; base64`
   where `*` is a valid image type
   * if `contentType` is `image/*; base64` then `content` must be a base64 encoded
     bytestring.
 * `visibility` must be one of `PUBLIC`, `FOAF`, `FRIENDS`, `PRIVATE`,
   `SERVERONLY`
 * `published` must be a valid time string
 * `unlisted` must be one of `true`, `True`, `false`, `False`
 * `categories` must be a list of strings, each string is a category
 * `visibleTo` must be a list of URIs, each URI is and authorId (not necessarily
   local to this server)
   * if `visibleTo` is set `visiblity` must be `PRIVATE`

### Return on Success
Status code: `200` with body:
```json
{
    "created": "http://localhost:8000/posts/db78522d2b904e64afc63adda531cec8/"
}
```

### Errors
#### 400 Bad Request
The request was not valid for some reason, see example responses for cases.

##### Example Responses
###### Malformed JSON
```json
{
    "json": "{"
}
```

###### Bad resource id
```json
{
    "post.id": "http://localhost:8000/posts/a"
}
```

###### Bad `contentType` field
```json
{
    "contentType": "audio/mp3"
}
```

###### Bad `visibility` field
```json
{
    "visibility": "BUDDIES"
}
```

###### Bad `published` field
```json
{
    "published": "2005"
}
```

###### Bad `unlisted` field
```json
{
    "unlisted": "yes"
}
```

###### Bad `categories` field
```json
{
    "categories": "category 1, category 2"
}

```

###### Bad `visibileTo` field
```json
{
    "visibleTo": [
        "",
        "http://me"
    ]
}
```

###### `visibleTo` and `visibility` mismatch
```json
{
    "visibility": "PUBLIC",
    "visibleTo": [
        "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/"
    ]
}
```

#### 409 Conflict
A post already exists at this id and is conflicting with the creation of this
new post.

##### Example Response
```json
{
    "post.id": "http://localhost:8000/posts/c03f8127e3be4d5898a46e821e0c7200/"
}
```

#### 422 Unproccessable Entity
The server could not complete the request due to missing fields.

##### Example Response
```json
{
    "required": [
        "author",
        "title",
        "content",
        "contentType"
    ]
}
```

# PUT
Updates an existing post. Accepts a JSON body detailing updates to the post.

##### Optional Body Fields
Fields that are not included will remain unchanged.
 * `author`
 * `title`
 * `content`
 * `contentType`
 * `visibility`
 * `published`
 * `unlisted`
 * `description`
 * `categories`
 * `visibleTo`

###### Notes
 * `author` must be the id of an author that exists on this node
 * `contentType` must be one of `text/plain`, `text/markdown`, `image/*; base64`
   where `*` is a valid image type
   * if `contentType` is `image/*; base64` then `content` must be a base64 encoded
     bytestring.
 * `visibility` must be one of `PUBLIC`, `FOAF`, `FRIENDS`, `PRIVATE`,
   `SERVERONLY`
 * `published` must be a valid time string
 * `unlisted` must be one of `true`, `True`, `false`, `False`
 * `categories` must be a list of strings, each string is a category
   * if categories is set it will _overwrite_ the post's old `categories` list
 * `visibleTo` must be a list of URIs, each URI is and authorId (not necessarily
   local to this server)
   * if `visibleTo` is set `visiblity` must be `PRIVATE`
   * if `visibleTo` is set it will _overwrite_ the post's old `visibileTo` list

### Return on Success
Status code: `200` with body:
```json
{
    "updated": "http://localhost:8000/posts/db78522d2b904e64afc63adda531cec8/"
}
```

### Errors
#### 400 Bad Request
The request was not valid for some reason, see example responses for cases.

##### Example Responses
###### Malformed JSON
```json
{
    "json": "{"
}
```

###### Bad resource id
```json
{
    "post.id": "http://localhost:8000/posts/a"
}
```

###### Bad `contentType` field
```json
{
    "contentType": "audio/mp3"
}
```

###### Bad `visibility` field
```json
{
    "visibility": "BUDDIES"
}
```

###### Bad `published` field
```json
{
    "published": "2005"
}
```

###### Bad `unlisted` field
```json
{
    "unlisted": "yes"
}
```

###### Bad `categories` field
```json
{
    "categories": "category 1, category 2"
}

```

###### Bad `visibileTo` field
```json
{
    "visibleTo": [
        "",
        "http://me"
    ]
}
```

###### `visibleTo` and `visibility` mismatch
```json
{
    "visibility": "PUBLIC",
    "visibleTo": [
        "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/"
    ]
}
```

# DELETE
Delete a post.

### Return on Success
Status code `200` with body:
```json
{
    "deleted": "http://localhost:8000/posts/db78522d2b904e64afc63adda531cec8/"
}
```

### Errors
#### 400 Bad Request
The request was not valid for some reason, see example responses for cases.

##### Example Responses
###### Bad Resource id
```json
{
    "post.id": "http://localhost:8000/posts/a"
}
```

#### 404 Not Found
##### Example Response
```json
{
    "post.id": "http://localhost:8000/posts/c03f8127e3be4d5898a46e821e0c7200/"
}
```
