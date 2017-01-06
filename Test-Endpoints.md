##Authentication
All routes require you to be authorized. Make a `GET` request to `/v1/user/authenticate` to get your token. Every authenticated route requires a `x-access-token` header with your token sent.

####Available Fields
```
{
  questions: [QuestionIds],
  course: CourseId
  title: String,
  created_at: Number,
  created_by: String,
  updated_at: Number,
  updated_by: String
}
```


###`/v2/tests`
<strong>GET</strong> _Return all tests_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

***Response***

```
{
  "tests": [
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

***

###`/v2/tests/:id`
<strong>GET</strong> _Return test by id_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ----- | ----------
`id` : string   | `564a449a2e55ee5430afb12d` |ID for test that you want to get.

***Response***

```
{
  "test": {
    "title": "HTML/CSS Test",
  }
}
```

***


###`/v2/tests`
<strong>POST</strong> _Create a test_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

Query | Value | Description
------ | ----- | ----------
`courseId` : string   | `564a449a2e55ee5430afb12d` | ID this course is being added to.

_The `courseId` is used to assign the test to a the course it should live on_

***Request***

```
{
  "courseId": "564a449a2e55ee5430afb12d",
  "data" : {
    "title": "A new test!"
  }
}
```

***Response***

```
{
  "test": {
    "title" : "A new test!",
    //..
  }
}
```


***


###`/v2/tests/:id/user`
<strong>PUT</strong> _Add a user to a test_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ----- | ----------
`id` : string   | `564a449a2e55ee5430afb12d` | ID for test that you want to update.

***Request***

```
{
  "userId" : "564a449a2e5527a8ff12"
} 
```

***Response***

```
{
  "test": {
    "title": "HTML/CSS Test Updated Title",
    //...
  }
}
```


***


###`/v2/tests/:id`
<strong>PUT</strong> _Update specific test_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ----- | ----------
`id` : string   | `564a449a2e55ee5430afb12d` |ID for test that you want to update.

***Request***

```
{
  "title": "HTML/CSS Test Updated Title",
  //...
}
```

***Response***

```
{
  "test": {
    "title": "HTML/CSS Test Updated Title",
    //...
  }
}
```

***

###`/v2/tests/:id/question`
<strong>PUT</strong> _Add a new question to a test_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ----- | ----------
`id` : string   | `58488c6410658216a3d7ff77` |ID for test that you want to update.

***Request***

```
{
  "questionId": "564a449a2e55ee5430afb12d",
}
```

***Response***

```
{ test:
  { 
    _id: '58488c6410658216a3d7ff77',
    title: 'Test added to a course Updated',
    created_at: 1481149540735,
    created_by: '58458e32044f593aff3071bc',
    __v: 0,
    course: '583d9f009a28f634e40e1d46',
    questions: [{
      title: "Sample Question"
    }] 
  } 
}
```

***

###`/v2/tests/:id/evaluate`
<strong>POST</strong> _Mark the provided test_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ----- | ----------
`id` : string   | `58488c6410658216a3d7ff77` |ID for test that you want to evaluate.

***Request***

```
{
    userId: "58488cfa2340658213r21ff",
    answers: [
      {
        questionId: "58488cfafasdf78917r21aa",
        answer: "flexbox"
      },
      {
        questionId: "584853514f809213r21bb",
        answer: 'function add(a,b){return a + b;}'
      }
    ]
  }
```

***Response***
  
```
{ user:
  { 
    test_results: [
      {
        "answers":[
          {
            "correct":true,
            "actual":"2",
            "expected":"2",
            "type":"Multiple Choice",
            "id":"585181c1b527849020d5c2f5"
          },
          {
            "correct": {
              "testResults":[
                {
                  "assertionResults":[
                    {
                      "failureMessages":[],
                      "title":"should add 1 and 2 and return 3",
                      "status":"passed"
                    }
                  ],
                  "endTime":1481824852348,
                  "startTime":1481824852281,
                  "status":"passed",
                  "summary":"",
                  "name":"/Users/ryanchristiani/Sites/HackerYou/chalk-api/testCenter/test_1481824851400.js",
                  "message":""
                }
              ],
              "success":true,
              "startTime":1481824851817,
              "numTotalTests":1,
              "numTotalTestSuites":1,
              "numRuntimeErrorTestSuites":0,
              "numPendingTests":0,
              "numPassedTests":1,
              "numFailedTests":0
            },
            "actual":"function add(a,b){return a + b;}",
            "type":"Code",
            "id":"5852da53e36b9e276e8ce33c"
          }
        ],
        "id":"5852da53e36b9e276e8ce33b"
      }
    ],
    _id: '5852d9fe447044168f261f96',
    firstName: 'Ryan',
    lastName: 'Christiani',
    email: 'ryan@chalktesttests.js.com',
    admin: true,
    first_sign_up: true,
    instructor: true,
    __v: 1,
    tests: [ '5852d9fee36b9e276e8ce32b' ],
    courses: []
  } 
}
```


***

###`/v2/tests/:id/question`
<strong>DELETE</strong> _Remove a question from a test_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ----- | ----------
`id` : string   | `58488c6410658216a3d7ff77` |ID for test that you want to remove.

***Request***

```
{
  "questionId": "564a449a2e55ee5430afb12d",
}
```

***Response***

```
{ test:
  { 
    _id: '58488c6410658216a3d7ff77',
    title: 'Test added to a course Updated',
    created_at: 1481149540735,
    created_by: '58458e32044f593aff3071bc',
    __v: 0,
    course: '583d9f009a28f634e40e1d46',
    questions: [] 
  } 
}
```


***

###`/v2/tests/:id`
<strong>DELETE</strong> _Remove a test by id_

Headers | Value | Description
------ | ---- | ------
`x-access-token` : string | `token` | Token received from authentication.

Params | Value | Description
------ | ----- | ----------
`id` : string   | `58488c6410658216a3d7ff77` |ID for test that you want to update.

***Response***

```
{ 
  success: true
}
```

***