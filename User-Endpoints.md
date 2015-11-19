##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Ever authenticated route requires a `x-access-token` header with your token sent.

###`/v1/user`
<strong>POST</strong> _Create user_

Query | Value | Description
------ | ---- | ------
`email` : string | `example@example.com` | Email to send user invite to

###`/v1/user`
<strong>GET</strong> _Get all users_

###`/v1/user/:id`
<strong>GET</strong> _Get user by id_

Params | Value | Description
------ | ---- | ------
`id` : string | `35467c65fg87ds235464g87h6` | User id for user.



