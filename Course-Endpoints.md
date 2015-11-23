##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Ever authenticated route requires a `x-access-token` header with your token sent.

###`/v1/course/template`
<strong>GET</strong> _Return all course templates_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

###`/v1/course/template`
<strong>POST</strong> _Create course template_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

###`/v1/course/template/:templateId`
<strong>GET</strong> _Get specific course template_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.

###`/v1/course`
<strong>GET</strong> _Return all courses_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

###`/v1/course`
<strong>POST</strong> _Create course_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

###`/v1/course/:courseId`
<strong>GET</strong> _Get specific course_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

###`/v1/course/:courseId`
<strong>PUT</strong> _Update specific course_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.


###`/v1/course/:courseId`
<strong>DELETE</strong> _Delete specific course_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

###`/v1/course/:courseId/lesson/:lessonId`
<strong>PUT</strong> _Add lesson to course_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

DELETE `/v1/course/:courseId/lesson/:lessonId`

###`/v1/course/:courseId/lesson/:lessonId`
<strong>DELETE</strong> _Remove lesson from course_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.