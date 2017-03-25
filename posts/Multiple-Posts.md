This endpoint can be used to retrieve multiple posts at once, using pagination.

### Table of Contents
* [Accessing](#accessing)
* [GET](#get)

# Accessing
This endpoint can be accessed through:
```json
GET http://service/posts/
```

# GET
Retrieves a list of posts currently hosted on this node.

##### URL Parameters
* `size` is how many posts per page
* `page` is which page

###### Notes
* Posts with `visibility` set to `SERVERONLY` will not be returned.
* Maximum `size` is `100`, any request with a greater size will be changed to
  use `size=100`

### Return
Status code `200` with body:
```json
{
    "query": "posts",
    "size": 50,
    "count": 1000,
    "previous": "http://localhost:8000/posts/?size=50&page=1",
    "next": "http://localhost:8000/posts/?size=50&page=3",
    "posts": [
        {
            "author": {
                "displayName": "braedy",
                "github": "https://github.com/kuzi117/",
                "host": "http://localhost:8000/",
                "id": "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/",
                "url": "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/"
            },
            "categories": [],
            "comments": [],
            "content": "this is a post from a POST",
            "contentType": "text/plain",
            "count": 0,
            "description": "",
            "id": "http://localhost:8000/posts/db78522d2b904e64afc63adda531ceca/",
            "origin": "http://localhost:8000/posts/db78522d2b904e64afc63adda531ceca/",
            "published": "2017-03-22T16:02:44.440295Z",
            "size": 0,
            "source": "http://localhost:8000/posts/db78522d2b904e64afc63adda531ceca/",
            "title": "postTitle",
            "unlisted": true,
            "visibility": "PRIVATE",
            "visibleTo": [
                "http://localhost:8000/author/abc0edbdf636417893b7d13ba8d90f10/"
            ]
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
    "last": "http://localhost:8000/posts/?size=50&page=1",
    "posts": [],
    "query": "posts",
    "size": 0
}
```

##### Before the Beginning
```json
{
    "count": 100,
    "first": "http://localhost:8000/posts/?size=50&page=0",
    "posts": [],
    "query": "posts",
    "size": 0
}
```
