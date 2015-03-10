# Event

## POST

* Url : /api/1/event
* payload example

```
{
    "organizationKey": "agxkZXZ-dW5pdHRlc3RyIAsSDE9yZ2FuaXphdGlvbiIOb3JnYW5pemF0aW9uSWQM",
    "title": "hogeTitle",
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
    "url": "http://example.com",
    "startAt": "2015-03-09T19:47:16.801665955+09:00",
    "createdAt": "2015-03-10T10:43:01.922413393Z",
    "updatedAt": "2015-03-10T10:43:01.922413393Z"
}
```