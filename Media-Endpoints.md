##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Every authenticated route requires a `x-access-token` header with your token sent.

####Available fields

```
{
    _id: String,
    name: String,
    path: String,
    created_at: Number,
}
```

###`/v1/media`
<strong>GET</strong> _Get all media_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

***Response***
```
{
	media: [ 
		{ 
			_id: '565918952bd03ab319518ce5',
			path: 'https://hychalknotes.s3.amazonaws.com/nodeschool.jpg',
			name: 'nodeschool.jpg',
			created_at: 1448679573552 
		},
		{ 
			_id: '56591d45bb8885c51abe3f39',
			path: 'https://hychalknotes.s3.amazonaws.com/unnamed.png',
			name: 'unnamed.png',
			created_at: 1448680773305 
		}
	]
}
```

***

###`/v1/media`
<strong>POST</strong> _Upload media_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

***Request***
```
```

***Response***
```
{
	media:  { 
		    _id: '565918952bd03ab319518ce5',
		    path: 'https://hychalknotes.s3.amazonaws.com/nodeschool.jpg',
		    name: 'nodeschool.jpg',
		    created_at: 1448679573552 
		}
	]
}
```

***


