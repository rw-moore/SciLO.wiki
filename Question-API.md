

# CREATE A QUESTION

### As a user, I want to create a question with new responses and answers

Following code is to create a `Question` with only one `Response` (what is the answer of 1+2). This `Response` has two potential `Answer`, a right answer with content `3` and a wrong answer with content `12`.
The `grade_policy` is a dict with four keys `penalty_per_try`, `penalty_type`, `max_tries`, `policy`. `Response` have `algorithm` and `rtype` two fields. `algorithm` describes how to grade this response answer, and `rtype` describes the type of response.

```
{  
   "title":"ez2",
   "background":"some sample math questions",
   "weight":100,
   "tags": [
     {
       "name": "ez"
     },
     {
       "name": "math"
     }
   ]
   "responses":[  
      {  
         "rtype":{  
            "max_length":10,
            "__response_type__":"string"
         },
         "algorithm":{  
            "ignore_case":true,
            "__alg_type__":"string"
         },
         "name":"r3",
         "content":"new what is the answer of 1+2",
         "question":2,
         "answers":[  
            {  
               "content":"3",
               "correction":true,
               "accuracy":1.0,
               "comment":"correct"
            },
            {  
               "content":"12",
               "correction":false,
               "accuracy":0.0,
               "comment":" 1+2 is 2 "
            }
         ],
         "grade_policy":{  
            "penalty_per_try":0,
            "penalty_type":"int",
            "max_tries":3,
            "policy":"max"
         }
      }
   ]
}
```

Response with status code 201:
```
{
  "status": "success",
  "question": {
    "id": 2,
    "title": "ez2",
    "background": "some sample math questions",
    "weight": 100,
    "create_date": "2019-05-16T03:21:33.793625Z",
    "last_modify_date": "2019-05-16T03:21:33.793636Z",
    "author": {
      "institute": "",
      "last_login": null,
      "username": "",
      "first_name": "",
      "last_name": "",
      "email": "",
      "date_joined": null,
      "password": ""
    },
    "category": null,
    "quizzes": [],
    "responses": [
      {
        "id": 1,
        "answers": [
          {
            "content": "12",
            "correction": false,
            "accuracy": 0.0,
            "comment": "1+2 is 2"
          },
          {
            "content": "3",
            "correction": true,
            "accuracy": 1.0,
            "comment": "correct"
          }
        ],
        "name": "r3",
        "content": "new what is the answer of 1+2",
        "weight": 100,
        "algorithm": {
          "ignore_case": true,
          "__alg_type__": "string"
        },
        "grade_policy": {
          "penalty_per_try": 0,
          "penalty_type": "int",
          "max_tries": 3,
          "policy": "max"
        },
        "rtype": {
          "max_length": 10,
          "__response_type__": "string"
        },
        "question": 2
      }
    ]
  }
}
```