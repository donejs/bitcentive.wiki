
## GET /api/os_projects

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
  "limit": 5,
  "skip": 0,
  "data": [
    {
      "_id": "578d8860ca80bdcd4965e577",
      "name": "DoneJS",
      "__v": 0
    }
  ]
}
```
## POST /api/os_projects

```js
{
  "__v": 0,
  "name": "DoneJS",
  "_id": "578d8860ca80bdcd4965e577",
}
```

## PUT /api/os_projects/{_id}

```js
{
  "__v": 0,
  "name": "DoneJS",
  "_id": "578d8860ca80bdcd4965e577",
}
```