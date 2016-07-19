
## GET /api/client_projects

__Params:__

- __date__ `{date: 124234211310000}` `{date: {$gt: 124234211310000}}`
- __$limit__ `{$limit: 10}`
- __$skip__ `{$skip: 1}`
- __$sort__ `{$sort: {date: -1}}`
- __$select__ `{$select: ["date","_id"]}`


__Response:__

```js
{
  "total": 1,
  "limit": 25,
  "skip": 0,
  "data": [
    {
      "_id": "578d88fbca80bdcd4965e578",
      "name": "Some Company",
      "__v": 0,
      "updatedAt": "2016-07-19T01:57:15.831Z",
      "createdAt": "2016-07-19T01:57:15.830Z"
    }
  ]
}
```

## POST /api/os_projects

```js
{
  "__v": 0,
  "name": "Some Company",
  "_id": "578d88fbca80bdcd4965e578"
}
```

## PUT /api/os_projects/{_id}

```js
{
  "__v": 0,
  "name": "Some Company",
  "_id": "578d88fbca80bdcd4965e578"
}
```