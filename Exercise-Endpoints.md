##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Every authenticated route requires a `x-access-token` header with your token sent.

###`/v1/exercise`
<strong>GET</strong> _Return all exercises_

Headers | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

***Response***
```
{
	"exercise": [
	    {
			"_id": "565380b92185c27c0220a48a",
			"title": "jQuery .each()",
			"created_at": 1448313017925,
			"updated_at": 1448313017963,
			"revisions": [],
			"topics": [],
			"media": []
	    },
	    {
			"_id": "56538143c5c8307c02de302a",
			"title": "Ajax",
			"created_at": 1448313155642,
			"updated_at": 1448313155671,
			"revisions": [],
			"topics": [],
			"media": []
	    }
	]
}
```

***

###`/v1/exercise`
<strong>POST</strong> _Create exercise_

Headers | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

***Request***
```
{
	"title" : "First React Component"
}
```

***Response***
```
{
	"exercise": {
		"__v": 0,
		"title": "First React Component",
	    "created_at": 1448399822674,
	    "_id": "5654d3ce8128e72a364b8695",
	    "revisions": [],
	    "topics": []
  	}
}
```
***

###`/v1/exercise/:id`
<strong>GET</strong> _Get specific exercise_

Headers | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ---- | ------
`id` : string | `token` | ID from exercise.

***Response***
```
{
	"exercise": {
		"_id": "5654d3ce8128e72a364b8695",
		"title": "First React Component",
		"created_at": 1448399822674,
		"revisions": [],
		"topics": []
	}
}
```

***

###`/v1/exercise/:exerciseId`
<strong>PUT</strong> _Update specific exercise_

Headers | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ---- | ------
`id` : string | `token` | ID from exercise.

***Request***
```
{
	"_id": "5654d3ce8128e72a364b8695",
	"title": "First React Component",
	"body": "Exercise information goes here."
	"created_at": 1448399822674,
	"revisions": [],
	"topics": []
}
```

***Response***
```
{
	"exercise": {
		"_id": "5654d3ce8128e72a364b8695",
		"title": "First React Component",
		"created_at": 1448399822674,
		"__v": 0,
		"updated_at": 1448399999619,
		"body": "Exercise information goes here.",
		"revisions": [
			{
				"_id": "5654d3ce8128e72a364b8695",
				"title": "First React Component",
				"created_at": 1448399822674,
				"__v": 0,
				"revisions": [],
				"topics": []
			}
		],
		"topics": []
	}
}
```

***

###`/v1/exercise/:exerciseId`
<strong>DELETE</strong> _Delete specific exercise_

Headers | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ---- | ------
`id` : string | `token` | ID from exercise.

***Response***
```
{
	"exercise": []
}
```
