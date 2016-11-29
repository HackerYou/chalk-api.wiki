##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Every authenticated route requires a `x-access-token` header with your token sent.

####Available Fields
```
{
   type: 'string',
   category: 'string',
   difficulty: 'string',
   body: 'string',
   multiAnswer: 'string',
   multiChoice: [{
	label: 'string',
	value: 'string'
   }],
   unitTest: 'string',
   codeBody: 'string'
   title: String,
   created_at: Number,
   created_by: String,
   updated_at: Number,
   updated_by: String
}
```

###`/v2/question`
<strong>GET</strong> _Return all questions_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

***Response***

```
{
  "questions": [
    {
      //...
    },
    {
      //...
    },
    {
      //...
    }
  ]
}
```
