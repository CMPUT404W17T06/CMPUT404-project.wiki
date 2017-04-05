This endpoint can be used to get and create comments on individual posts.

### Table of Contents
* [Accessing](#accessing)
* [GET](#get)
* [POST](#post)

# Accessing
This endpoint can be accessed through:
```json
GET http://service/posts/<uuid>/comments
POST http://service/posts/<uuid>/comments
```

# GET
Retrieves pages of comments from a specific post.

##### URL Parameters
* `size` is how many posts per page
* `page` is which page

###### Notes
* Maximum `size` is `100`, any request with a greater size will be changed to
  use `size=100`

### Return
Status code `200` with body:
```json
{
    "count": 1000,
    "next": "http://service/posts/db78522d2b904e64afc63adda531ceca/comments/?size=50&page=2",
    "previous": "http://service/posts/db78522d2b904e64afc63adda531ceca/comments/?size=50&page=0",
    "query": "comments",
    "size": 50,
    "comments": [
        {
            "author": {
                "displayName": "braedy",
                "host": "http://service/",
                "id": "http://service/author/abc0edbdf636417893b7d13ba8d90f10/"
            },
            "comment": "A comment",
            "contentType": "text/markdown",
            "id": "6ecca58b-e01d-4a6b-835c-014ef7c51e60",
            "published": "2017-03-24T17:46:23.131497Z"
        },
        {
          "..."
        }
    ]
}

```



### Errors
#### 400 Bad Request
The request was not valid for some reason, see example responses for cases.

##### Example Responses
###### Bad size
```json
{
    "size": "fifty"
}
```

###### Bad page numbers
```json
{
    "page": "six"
}
```

### Pseduo Errors
These aren't really errors, but it's possible you aren't getting what you were
expecting.

#### Requesting Out of Bounds
You requested a page that didn't exist at your chosen size.

##### Past the End
```json
{
    "count": 100,
    "last": "http://service/posts/?size=50&page=1",
    "posts": [],
    "query": "posts",
    "size": 0
}
```

##### Before the Beginning
```json
{
    "count": 100,
    "first": "http://service/posts/?size=50&page=0",
    "posts": [],
    "query": "posts",
    "size": 0
}
```

# POST
Creates a new comment. Accepts a JSON body detailing a new comment.

##### Required Body Fields
* `query`
* `post`
* `comment`
 * `comment`
 * `contentType`
 * `published`
 * `id`
 * `author`
   * `id`
   * `host`
   * `displayName`

##### Optional Body Fields
* `comment`
  * `author`
    * `url`
    * `github`

### Return on Success
Status code: `200` with body:
```json
{
    "message": "Comment Added",
    "query": "addComment",
    "success": true
}
```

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

###### Bad resource id
```json
{
    "comment.id": "1"
}
```

###### Bad `query` field
```json
{
    "query": "newComment"
}
```

###### Bad `post` field
```json
{
    "post": "localhost"
}
```

###### Bad `contentType` field in `comment`
```json
{
    "comment.contentType": "text/pain"
}
```

###### Bad `published` field in `comment`
```json
{
    "comment.published": "tuesday"
}
```

###### Bad `id` field in `author` in `comment`
```json
{
    "comment.author.id": "http:service"
}
```

###### Bad `github` field in `author` in `comment`
```json
{
    "comment.author.github": "http:github"
}
```

###### Bad `url` field in `author` in `comment`
```json
{
    "comment.author.url": "http:service"
}
```

###### Bad `host` field in `author` in `comment`
```json
{
    "comment.author.host": "http:service"
}
```

###### Mismatched `post` field and POST destination
```json
{
    "post.id": "http://service/posts/4bfc0e99070448a8822d72a5fb8938e3/",
    "query.post": "http://service/posts/bd9fcc98abab4bec867b9a2b3e2128ad/"
}
```

#### 404 Not Found
The post that this comment should be attached to does not exist.

##### Example Respose
```json
{
    "post.id": "http://service/posts/db78522d2b904e64afc63adda531cece/"
}
```

#### 409 Conflict
A comment already exists with this id and is conflicting with the creation of this
new post.

##### Example Response
```json
{
    "comment.id": "fbb4665691df48a18d8289cd3c5c1fe3"
}
```

#### 422 Unproccessable Entity
The server could not complete the request due to missing fields. Note the dotted
notation to denote that fields are missing from enclosed objects.

##### Example Response
```json
{
    "required": [
        "query",
        "comment.author.id",
        "comment.contentType"
    ]
}
```
