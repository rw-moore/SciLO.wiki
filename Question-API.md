
<details><summary>QUESTION JSON SCHEMA EXAMPLE</summary>
<p>

```json
{
    "author": null,
    "id": 41,
    "create_date": "2019-06-04T06:04:08.245875Z",
    "title": "Mock Question 2",
    "variables": [
      {
        "name": "v1",
        "type": {
          "name": "fix-single",
          "value": "fixed string"
        }
      },
      {
        "name": "v11",
        "type": {
          "name": "fix-single",
          "value": "fixed string2"
        }
      },
      {
        "name": "v3",
        "type": {
          "name": "fix-list",
          "values": [
            "1",
            "2",
            "3",
            4
          ]
        }
      }
    ],
    "text": "Some interesting multiple choice questions.",
    "last_modify_date": "2019-06-04T06:04:08.245885Z",
    "quizzes": [],
    "responses": [
      {
        "grade_policy": {
          "max_tries": 3,
          "policy": "average",
          "penalty_per_try": 0,
          "penalty_type": "int"
        },
        "id": 82,
        "mark": 100,
        "question": 41,
        "text": "Select 'Red'",
        "answers": [
          {
            "grade": 0,
            "text": "Blue",
            "comment": null
          },
          {
            "grade": 100,
            "text": "Red",
            "comment": null
          },
          {
            "grade": 50,
            "text": "red",
            "comment": null
          }
        ],
        "algorithm": {
          "name": "string",
          "ignore_case": false
        },
        "type": {
          "name": "string"
        },
        "index": 0
      },
      {
        "grade_policy": {
          "max_tries": 3,
          "policy": "average",
          "penalty_per_try": 0,
          "penalty_type": "int"
        },
        "id": 83,
        "mark": 100,
        "question": 41,
        "text": "Select red color",
        "answers": [
          {
            "grade": -50,
            "text": "Blue",
            "comment": null
          },
          {
            "grade": 50,
            "text": "Red",
            "comment": null
          },
          {
            "grade": 50,
            "text": "red",
            "comment": null
          }
        ],
        "algorithm": {
          "name": "string",
          "ignore_case": false
        },
        "type": {
          "name": "multiple",
          "single": false,
          "dropdown": false
        },
        "index": 1
      },
      {
        "grade_policy": {
          "max_tries": 3,
          "policy": "average",
          "penalty_per_try": 0,
          "penalty_type": "int"
        },
        "id": 84,
        "mark": 100,
        "question": 41,
        "text": "Select red color",
        "answers": [
          {
            "grade": -50,
            "text": "Blue",
            "comment": null
          },
          {
            "grade": 50,
            "text": "Red",
            "comment": null
          },
          {
            "grade": 50,
            "text": "red",
            "comment": null
          }
        ],
        "algorithm": {
          "name": "string",
          "ignore_case": false
        },
        "type": {
          "name": "multiple",
          "single": false,
          "dropdown": true
        },
        "index": 2
      }
    ],
    "tags": [
      {
        "id": 1,
        "name": "fun"
      },
      {
        "id": 2,
        "name": "color"
      }
    ]
  }
```

</p>
</details>


<details><summary>GET api/questions</summary>
<p>

**get all questions**

</p>

</details>

<details><summary>POST api/questions</summary>

<p>

**create a question**

```json
{
  "title": "Mock Question 2",
  "text": "Some interesting multiple choice questions.",
  "tags": [
    {
      "name": "fun"
    },
    {
      "name": "color"
    }
  ],
  "responses": [
    {
      "type": {
        "name": "multiple",
        "single": true,
        "dropdown": false
      },
      "text": "Select 'Red'",
      "answers": [
        {
          "text": "Blue",
          "grade": 0
        },
        {
          "text": "Red",
          "grade": 100
        },
        {
          "text": "red",
          "grade": 50
        }
      ]
    },
    {
      "type": {
        "name": "multiple",
        "single": false,
        "dropdown": false
      },
      "text": "Select red color",
      "answers": [
        {
          "text": "Blue",
          "grade": -50
        },
        {
          "text": "Red",
          "grade": 50
        },
        {
          "text": "red",
          "grade": 50
        }
      ]
    },
    {
      "type": {
        "name": "multiple",
        "single": false,
        "dropdown": true
      },
      "text": "Select red color",
      "answers": [
        {
          "text": "Blue",
          "grade": -50
        },
        {
          "text": "Red",
          "grade": 50
        },
        {
          "text": "red",
          "grade": 50
        }
      ]
    }
  ]
}
```

</p>
</details>



<details><summary>GET /api/questions/{id}</summary>
<p>

**get a questions by id**

</p>
</details>


<details><summary>PATCH /api/questions/{id}</summary>
<p>

**update a question by id**

`request.body` is same as `POST /api/questions`

**NOTE:** allow a complete or partial replacement of a question 👍

### HINT

You can always update the whole question by`PATCH`.
Since `PATCH` is a partially updating method,  If you want to set some field as null, you always need to provide null value.
For example, you want to reset `question.responses` as `[ ]`
you need to 
```
{
...
"responses" : [ ]
...
}
```

**NOTE:** you can partially update question.
For example, you can
```
{
"title": "Mock Question 2 new",
}

```
 to change the `title` only.

**BUT** for the nested field like `TAG`, `RESPONSE`
You can partially update the whole `RESPONSE` field but not a specific sub-field in `RESPONSE`
For example, currently `question.tags` has two `TAG`, one is `fun` another is `color`.
You can 
```
  "tags": [
    {
      "name": "fun new"
    },
    {
      "name": "color"
    }
  ],
```

to partial update whole `question.tags` only. 👍 

But you can't partially update the tag `fun`  to `fun new`, even you give the `id` (`id` will be ignored)
```
  "tags": [
    {
     "id": 1,
      "name": "fun new"
    }
  ],
```
This will make `question.tags` only contains one `tag` 👎 

</p>
</details>


<details><summary>DELETE /api/questions/{id}</summary>
<p>

**delete a question by id**

</p>
</details>




<details><summary>TEMPLATE</summary>
<p>

**METHOD URI**

```
```

</p>
</details>