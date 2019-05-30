
<details><summary>QUESTION JSON SCHEMA EXAMPLE</summary>
<p>

```json
{
    "id": 3,
    "tags": [
      {
        "id": 1,
        "name": "fun"
      },
      {
        "id": 2,
        "name": "color"
      }
    ],
    "title": "Mock Question 2",
    "text": "Some interesting multiple choice questions.",
    "weight": 100,
    "create_date": "2019-05-30T02:34:27.660744Z",
    "last_modify_date": "2019-05-30T02:34:27.660754Z",
    "author": null,
    "quizzes": [],
    "responses": [
      {
        "id": 7,
        "answers": [
          {
            "text": "red",
            "grade": 50.0,
            "comment": null
          },
          {
            "text": "Red",
            "grade": 100.0,
            "comment": null
          },
          {
            "text": "Blue",
            "grade": 0.0,
            "comment": null
          }
        ],
        "index": 0,
        "text": "Select 'Red'",
        "weight": 100,
        "algorithm": {
          "ignore_case": false,
          "__alg_type__": "string"
        },
        "grade_policy": {
          "penalty_per_try": 0,
          "penalty_type": "int",
          "max_tries": 3,
          "policy": "average"
        },
        "question": 3,
        "type": {
          "single": true,
          "dropdown": false,
          "name": "string"
        }
      },
      {
        "id": 8,
        "answers": [
          {
            "text": "red",
            "grade": 50.0,
            "comment": null
          },
          {
            "text": "Red",
            "grade": 50.0,
            "comment": null
          },
          {
            "text": "Blue",
            "grade": -50.0,
            "comment": null
          }
        ],
        "index": 1,
        "text": "Select red color",
        "weight": 100,
        "algorithm": {
          "ignore_case": false,
          "__alg_type__": "string"
        },
        "grade_policy": {
          "penalty_per_try": 0,
          "penalty_type": "int",
          "max_tries": 3,
          "policy": "average"
        },
        "question": 3,
        "type": {
          "single": false,
          "dropdown": false,
          "name": "string"
        }
      },
      {
        "id": 9,
        "answers": [
          {
            "text": "red",
            "grade": 50.0,
            "comment": null
          },
          {
            "text": "Red",
            "grade": 50.0,
            "comment": null
          },
          {
            "text": "Blue",
            "grade": -50.0,
            "comment": null
          }
        ],
        "index": 2,
        "text": "Select red color",
        "weight": 100,
        "algorithm": {
          "ignore_case": false,
          "__alg_type__": "string"
        },
        "grade_policy": {
          "penalty_per_try": 0,
          "penalty_type": "int",
          "max_tries": 3,
          "policy": "average"
        },
        "question": 3,
        "type": {
          "single": false,
          "dropdown": true,
          "name": "string"
        }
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