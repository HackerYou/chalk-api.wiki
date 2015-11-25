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