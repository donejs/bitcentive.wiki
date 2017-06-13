
## GET /api/contribution_months

__Params:__

- __date__ `{date: 124234211310000}` `{date: {$gt: 124234211310000}}`
- __$limit__ `{$limit: 10}`
- __$skip__ `{$skip: 1}`
- __$sort__ `{$sort: {date: -1}}`
- __$select__ `{$select: ["date","_id"]}`


__Response:__

```js
{
  data: [{
    _id: "abc",
    date: 124234211310000,
    monthlyClientProjects: [{
      clientProjectId: "123131321",
      monthlyClientProjectsOSProjects: [
        "23i1yoi31h31hn2"
      ]
    }],
    monthlyOSProjects: [{
      osProjectId: "123123sdfasdf",
      significance: 80,
      commissioned: true
    }],
    monthlyContributors: [{
        contributor: "xcvbxcvbxdfasdf"
    }],
    monthlyContributions: [{
      osProjectId: "123123sdfasdf",
      points: 13,
      contributor: "xcvbxcvbxdfasdf",
      contribution: "I did https://github.com/canjs/canjs/issues/2437"
    }]
  }],
  total: 12,
  skip: 0,
  limit: 10
}
```


## POST /api/contribution_months


```js
  {
    date: 124234211310000,
    monthlyClientProjects: [{
      clientProjectId: "123131321",
      monthlyClientProjectsOSProjects: [
        "23i1yoi31h31hn2"
      ]
    }],
    monthlyOSProjects: [{
      osProjectId: "123123sdfasdf",
      significance: 80,
      commissioned: true
    }],
    monthlyContributions: [{
      osProjectId: "123123sdfasdf",
      points: 13,
      contributor: "xcvbxcvbxdfasdf",
      contribution: "I did https://github.com/canjs/canjs/issues/2437"
    }]
  }
```

## PUT /api/contribution_months/{_id}


```js
  {
    date: 124234211310000,
    monthlyClientProjects: [{
      clientProjectId: "123131321",
      monthlyClientProjectsOSProjects: [
        "23i1yoi31h31hn2"
      ]
    }],
    monthlyOSProjects: [{
      osProjectId: "123123sdfasdf",
      significance: 80,
      commissioned: true
    }],
    monthlyContributions: [{
      osProjectId: "123123sdfasdf",
      points: 13,
      contributor: "xcvbxcvbxdfasdf",
      contribution: "I did https://github.com/canjs/canjs/issues/2437"
    }]
  }
```