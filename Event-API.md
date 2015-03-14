# Event

## POST

* Url : /api/1/event
* payload example

```
{
    "organizationKey": "agxkZXZ-dW5pdHRlc3RyIAsSDE9yZ2FuaXphdGlvbiIOb3JnYW5pemF0aW9uSWQM",
    "title": "hogeTitle",
    "description": "hogeDescription",
    "url": "http://example.com",
    "startAt": "2015-03-10T10:44:45.935451738Z"
}
```

* response code 201

```
{
    "id": "b6b38f19-9ab9-4c90-be39-ee9612e19371",
    "organizationKey": "agxkZXZ-dW5pdHRlc3RyIAsSDE9yZ2FuaXphdGlvbiIOb3JnYW5pemF0aW9uSWQM",
    "title": "hogeTitle",
    "description": "hogeDescription",
    "url": "http://example.com",
    "startAt": "2015-03-09T19:47:16.801665955+09:00",
    "createdAt": "2015-03-10T10:43:01.922413393Z",
    "updatedAt": "2015-03-10T10:43:01.922413393Z"
}
```

## GET LIST

* Url : /api/1/event

* response code 200

```
[
    {
        "id": "a32b4883-3738-40e2-a7ae-b8a5de32c921",
        "organizationKey": "agxkZXZ-dW5pdHRlc3RyIAsSDE9yZ2FuaXphdGlvbiIOb3JnYW5pemF0aW9uSWQM",
        "title": "hogeTitle",
        "description": "hogeDescription",
        "url": "http://example.com",
        "startAt": "2015-03-10T10:44:45.935451Z",
        "createdAt": "2015-03-10T10:46:17.457315Z",
        "updatedAt": "2015-03-10T10:46:17.457315Z"
    },
    {
        "id": "b6b38f19-9ab9-4c90-be39-ee9612e19371",
        "organizationKey": "agxkZXZ-dW5pdHRlc3RyIAsSDE9yZ2FuaXphdGlvbiIOb3JnYW5pemF0aW9uSWQM",
        "title": "hogeTitle",
        "description": "hogeDescription",
        "url": "http://example.com",
        "startAt": "2015-03-09T10:47:16.801665Z",
        "createdAt": "2015-03-10T10:43:01.922413Z",
        "updatedAt": "2015-03-10T10:43:01.922413Z"
    }
]
```