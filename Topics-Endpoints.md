##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Ever authenticated route requires a `x-access-token` header with your token sent.

###`/v1/topic`
<strong>GET</strong> _Get all topics_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

###`/v1/topic`
<strong>POST</strong> _Create topic_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.


###`/v1/topic/:topicId`
<strong>GET</strong> _Get specific topic_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.


###`/v1/topic/:topicId`
<strong>PUT</strong> _Update specific topic_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.


###`/v1/topic/:topicId`
<strong>DELETE</strong> _Delete specific topic_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.
