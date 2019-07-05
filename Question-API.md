
<details><summary>QUESTION JSON SCHEMA EXAMPLE</summary>
<p>

```json
{
    "author": null,
    "id": 2,
    "quizzes": [],
    "title": "Mock Question 2",
    "variables": [],
    "last_modify_date": "2019-07-05T22:11:07.149006Z",
    "responses": [
      {
        "grade_policy": {
          "max_tries": 3,
          "free_tries": 1,
          "penalty_per_try": 10,
          "policy": "max"
        },
        "id": 6,
        "mark": 100,
        "question": 2,
        "text": "Select 'Red'",
        "answers": [
          {
            "grade": 50,
            "text": "red",
            "comment": null
          },
          {
            "grade": 100,
            "text": "Red",
            "comment": null
          },
          {
            "grade": 0,
            "text": "Blue",
            "comment": null
          }
        ],
        "algorithm": {
          "name": "string",
          "ignore_case": false
        },
        "type": {
          "name": "multiple",
          "single": true,
          "dropdown": false
        },
        "index": 0
      },
      {
        "grade_policy": {
          "max_tries": 3,
          "free_tries": 0,
          "penalty_per_try": 0,
          "policy": "average"
        },
        "id": 7,
        "mark": 100,
        "question": 2,
        "text": "Select 'Red'",
        "answers": [
          {
            "grade": 50,
            "text": "red",
            "comment": null
          },
          {
            "grade": 100,
            "text": "Red",
            "comment": null
          },
          {
            "grade": 0,
            "text": "Blue",
            "comment": null
          }
        ],
        "algorithm": {
          "name": "string",
          "ignore_case": false
        },
        "type": {
          "name": "multiple",
          "single": true,
          "dropdown": false
        },
        "index": 1
      },
      {
        "grade_policy": {
          "max_tries": 3,
          "free_tries": 0,
          "penalty_per_try": 0,
          "policy": "average"
        },
        "id": 8,
        "mark": 100,
        "question": 2,
        "text": "Select 'Red'",
        "answers": [
          {
            "grade": 50,
            "text": "red",
            "comment": null
          },
          {
            "grade": 100,
            "text": "Red",
            "comment": null
          },
          {
            "grade": 0,
            "text": "Blue",
            "comment": null
          }
        ],
        "algorithm": {
          "name": "string",
          "ignore_case": false
        },
        "type": {
          "name": "multiple",
          "single": true,
          "dropdown": false
        },
        "index": 2
      },
      {
        "grade_policy": {
          "max_tries": 3,
          "free_tries": 0,
          "penalty_per_try": 0,
          "policy": "average"
        },
        "id": 9,
        "mark": 100,
        "question": 2,
        "text": "Select red color",
        "answers": [
          {
            "grade": 50,
            "text": "red",
            "comment": null
          },
          {
            "grade": 50,
            "text": "Red",
            "comment": null
          },
          {
            "grade": -50,
            "text": "Blue",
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
        "index": 3
      },
      {
        "grade_policy": {
          "max_tries": 3,
          "free_tries": 0,
          "penalty_per_try": 0,
          "policy": "average"
        },
        "id": 10,
        "mark": 100,
        "question": 2,
        "text": "Select red color",
        "answers": [
          {
            "grade": 50,
            "text": "red",
            "comment": null
          },
          {
            "grade": 50,
            "text": "Red",
            "comment": null
          },
          {
            "grade": -50,
            "text": "Blue",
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
        "index": 4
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