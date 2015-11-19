##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Ever authenticated route requires a `x-access-token` header with your token sent.

###`/v1/lesson`
<strong>GET</strong> _Return all lessons_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.


###`/v1/lesson`
<strong>GET</strong> Create lesson_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.


###`/v1/lesson/:lessonId`
<strong>GET</strong> _Return specific course_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.



###`/v1/lesson/:lessonId`
<strong>PUT</strong> _Update specific course_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.


###`/v1/lesson/:lessonId`
<strong>DELETE</strong> _Delete specific course_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.


###`/v1/lesson/:lessonId/topic/:topicId`
<strong>PUT</strong> _Add topic to lesson_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

###`/v1/lesson/:lessonId/topic/:topicId`
<strong>DELETE</strong> _Remove topic to lesson_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

