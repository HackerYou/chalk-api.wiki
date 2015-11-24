##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Ever authenticated route requires a `x-access-token` header with your token sent.

###`/v1/topic`
<strong>GET</strong> _Get all topics_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

***Response***
```
{
	"topic": [
    	{
			"_id": "565380b92185c27c0220a488",
			"title": "Intro to HTML",
			"created_at": 1448313017881,
			"revisions": [],
			"lessons": [
				"5654974676099d4b1bf51641"
			],
			"exercises": []
		},
		{
			"_id": "56538143c5c8307c02de3028",
			"title": "Semantic Elements",
			"created_at": 1448313155600,
			"revisions": [],
			"lessons": [],
			"exercises": []
		},
		{
			"_id": "5653817dec65cc7c028075be",
			"title": "CSS Selectors",
			"created_at": 1448313213192,
			"revisions": [],
			"lessons": [],
			"exercises": []
		}
	]
}
```

###`/v1/topic`
<strong>POST</strong> _Create topic_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.


###`/v1/topic/:topicId`
<strong>GET</strong> _Get specific topic_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.


###`/v1/topic/:topicId`
<strong>PUT</strong> _Update specific topic_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.


###`/v1/topic/:topicId`
<strong>DELETE</strong> _Delete specific topic_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.
