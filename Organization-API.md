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
    "id": "sinmetal",
    "name": "sinmetal支部",
    "url": "http://sinmetal.org",
    "createdAt": "2015-03-10T11:34:10.297819305Z",
    "updatedAt": "2015-03-10T11:34:10.297819305Z"
}
```

## GET

* Url : /api/1/organization/:id
  * :id : Organization.Id | example : sinmetal
* response code 200

```
{
    "id": "sinmetal",
    "name": "sinmetal支部",
    "url": "http://sinmetal.org",
    "createdAt": "2015-03-10T11:34:10.297819305Z",
    "updatedAt": "2015-03-10T11:34:10.297819305Z"
}
```

## GET LIST

* Url : /api/1/organization
* response code 200

```
[
    {
        "id": "sinmetal",
        "name": "sinmetal支部",
        "url": "http://sinmetal.org",
        "createdAt": "2015-03-10T11:33:52.658702Z",
        "updatedAt": "2015-03-10T11:33:52.658702Z"
    }
]
```