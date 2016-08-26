## client-project

```
{
	"_id": "57bc79ccb6a4d67111f62705",
	"name": "Lowe's"
}
```

## os-project

```
{
	"_id": "57bc79e3b6a4d67111f6270b",
	"name": "Feathers"
}
```

## contributor

```
{
	"_id": "57be04cbde5451d4b88e4cf1",
	"active": true,
	"email": "kyle@bitovi.com",
	"name": "Kyle Gifford"
}
```


## contribution_month

```js
{
	"_id": "57bf7c1766e7c58408c27971",
	"monthlyContributions": [{
		"points": 10,
		"description": "Fixed an issue with DELETE sending payload",
		"osProjectRef": "57bc79e3b6a4d67111f6270b",
		"contributorRef": "57be04cbde5451d4b88e4cf1",
		"_id": "57c056bf244e90090e7e5420"
	}],
	"monthlyClientProjects": [{
		"_id": "57c0568a244e90090e7e541a",
		"hours": 100,
		"clientProjectRef": "57bc79ccb6a4d67111f62705",
		"monthlyClientProjectsOSProjects": [{
			"_id": "57c05697244e90090e7e541c",
			"osProjectRef": "57bc79deb6a4d67111f62709"
		}, {
			"_id": "57c05698244e90090e7e541d",
			"osProjectRef": "57bc7a17b6a4d67111f6270d"
		}]
	}, {
		"_id": "57c05690244e90090e7e541b",
		"hours": 50,
		"clientProjectRef": "57bc79d4b6a4d67111f62707",
		"monthlyClientProjectsOSProjects": [{
			"_id": "57c0569b244e90090e7e541e",
			"osProjectRef": "57bc79deb6a4d67111f62709"
		}, {
			"_id": "57c056ab244e90090e7e541f",
			"osProjectRef": "57bc79e3b6a4d67111f6270b"
		}]
	}],
	"monthlyOSProjects": [{
		"_id": "57bf7c2366e7c58408c27972",
		"osProjectRef": "57bc79deb6a4d67111f62709",
		"significance": 80,
		"commissioned": true
	}, {
		"_id": "57bf7c2c66e7c58408c27973",
		"osProjectRef": "57bc79e3b6a4d67111f6270b",
		"significance": 20,
		"commissioned": true
	}, {
		"_id": "57bf7c3066e7c58408c27974",
		"osProjectRef": "57bc7a17b6a4d67111f6270d",
		"significance": 0,
		"commissioned": false
	}],
	"date": "2016-08-01T05:00:00.000Z"
}
```

## auth
```js
{
	"token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJfaWQiOiI1N2MwNTU1YjI0NGU5MDA5MGU3ZTU0MTciLCJpYXQiOjE0NzIyMjM1ODEsImV4cCI6MTQ3MjMwOTk4MSwiaXNzIjoiZmVhdGhlcnMifQ.Zb5VDkovlfcwlG23JNH0AgJ27vlUs6iAOtx0Gb-MHE0",
	"data": {
		"_id": "57c0555b244e90090e7e5417",
		"email": "kyle@bitovi.com"
	}
}
```