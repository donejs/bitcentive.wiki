
## GET /api/users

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
      "_id": "578e3e319ce10e7e5b9916e2",
      "email": "foo@foo.com",
      "__v": 0
    }
  ]
}
```
## POST /api/users

```js
{
  "__v": 0,
  "email": "foo@foo.com",
  "_id": "578e3e319ce10e7e5b9916e2"
}
```

## PUT /api/users/{_id}

```js
{
  "__v": 0,
  "email": "foo@foo.com",
  "_id": "578e3e319ce10e7e5b9916e2"
}
```