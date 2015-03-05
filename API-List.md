# Organization

## POST

* Url : /api/1/organization
* payload example

```
{
    "id": "sinmetal",
    "name": "sinmetal支部",
    "url": "http://sinmetal.org"
}
```

* response code 201

```
{
    "Id": "sinmetal",
    "Name": "sinmetal支部",
    "Url": "http://sinmetal.org",
    "CreatedAt": "2015-03-02T14:46:36.462897076Z",
    "UpdatedAt": "2015-03-02T14:46:36.462897076Z"
}
```

## GET

* Url : /api/1/organization/:id
  * :id : Organization.Id | example : sinmetal
* response code 200

```
{
    "Id": "sinmetal",
    "Name": "sinmetal支部",
    "Url": "http://sinmetal.org",
    "CreatedAt": "2015-03-02T14:46:36.462897076Z",
    "UpdatedAt": "2015-03-02T14:46:36.462897076Z"
}
```

## GET LIST

* Url : /api/1/organization
* response code 200

```
[
    {
        "Id": "sinmetal",
        "Name": "sinmetal支部",
        "Url": "http://sinmetal.org",
        "CreatedAt": "2015-03-05T03:58:09.141481Z",
        "UpdatedAt": "2015-03-05T03:58:09.141481Z"
    }
]
```
