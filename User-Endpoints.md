###`/v1/user/authenticate`
<strong>GET</strong> _Authenticate user and return token_

Query | Value | Description
------ | ---- | ------
`email` : string | `example@example.com` | Email you signed up with
`password` : string | `password` | Password for your account.

**Response**
```
//Success
{
  "success": true,
  "message": "Authentication successful",
  "token": "eyJ0eXAiOiJKV1Q4241456OiJ....."
}
```

```
//Failed - Incorrect password
{
  "success": false,
  "message": "Authentication failed",
  "token": ""
}
```

```
//Error
{
  "success": false,
  "message": "User does not exist"
}
```

##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Ever authenticated route requires a `x-access-token` header with your token sent.

###`/v1/user`
<strong>POST</strong> _Create user_

***Request***

```
{
    email: 'test@test.com'
}
```

Also supports a common separated list or emails

```
{
    email: 'test@test.com,example@test.com,email@test.com`
}
```

***Response***
```
{
    message: 'success',
    usersAdded: 3 
}
```
###`/v1/user`
<strong>GET</strong> _Get all users_

###`/v1/user/:id`
<strong>GET</strong> _Get user by id_

Params | Value | Description
------ | ---- | ------
`id` : string | `35467c65fg87ds235464g87h6` | User id for user.

