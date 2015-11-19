##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Ever authenticated route requires a `x-access-token` header with your token sent.

###`/v1/exercise`
<strong>GET</strong> _Return all exercises_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

###`/v1/exercise`
<strong>POST</strong> _Create exercise_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

###`/v1/exercise/:exerciseId`
<strong>GET</strong> _Get specific exercise_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

###`/v1/exercise/:exerciseId`
<strong>PUT</strong> _Update specific exercise_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

###`/v1/exercise/:exerciseId`
<strong>DELETE</strong> _Update specific exercise_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.
