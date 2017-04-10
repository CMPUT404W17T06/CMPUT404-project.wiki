This endpoint can be used to retrieve multiple posts at once, using pagination.

### Table of Contents
* [Accessing](#accessing)
* [GET](#get)

# Accessing
This endpoint can be accessed through:
```json
GET http://service/posts/
GET http://service/author/posts
```

###### Notes
* Currently, both endpoints serve the _same thing_. In the near future
  `http://service/posts` will serve _only PUBLIC posts_ while
  `http://service/author/posts` will serve _all posts except SERVERONLY_.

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
    "previous": "http://service/posts/?size=50&page=1",
    "next": "http://service/posts/?size=50&page=3",
    "posts": [
        {
            "author": {
                "displayName": "braedy",
                "github": "https://github.com/kuzi117/",
                "host": "http://service/",
                "id": "http://service/author/abc0edbdf636417893b7d13ba8d90f10/",
                "url": "http://service/author/abc0edbdf636417893b7d13ba8d90f10/"
            },
            "categories": [],
            "comments": [],
            "content": "this is a post from a user!",
            "contentType": "text/plain",
            "count": 0,
            "description": "",
            "id": "http://service/posts/db78522d2b904e64afc63adda531ceca/",
            "origin": "http://service/posts/db78522d2b904e64afc63adda531ceca/",
            "published": "2017-03-22T16:02:44.440295Z",
            "size": 0,
            "source": "http://service/posts/db78522d2b904e64afc63adda531ceca/",
            "title": "postTitle",
            "unlisted": true,
            "visibility": "PRIVATE",
            "visibleTo": [
                "http://service/author/abc0edbdf636417893b7d13ba8d90f10/"
            ]
        },
        {
          "..."
        }
    ]
}
```

###### Notes
* `post.id` is not a UUID as in the spec but is the URI of the post in the
  spirt of the rest of the spec and HATEOAS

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
