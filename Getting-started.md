##Deployment
If you are taking this API and deploying it there area few things you will need.

####`config.js`
In the project folder create a `config.js` file that exports a config object.

```
module.exports = {
	secret: String,
	aws_bucket: String,
	aws_access_key_id: String,
	aws_secret_access_key: String
};
```

AWS is used to upload exercise files and images, these can later be managed from the media endpoints. 


##Authentication
All routes (except `/v1/user/authenticate`) require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Every authenticated route requires a `x-access-token` header with your token sent.

There are three levels of users. 

* Admin
* Instructor
* Student

####Admin
Has access to all routes.

####Instructor
Has access to routes related to the courses they are in.

####Student
Only has access to view the courses they are in.