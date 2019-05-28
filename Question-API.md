
<details><summary>QUESTION JSON SCHEMA EXAMPLE</summary>
<p>

```json
{
  "status": "success",
  "question": {
    "id": 13,
    "tags": [
      {
        "id": 6,
        "name": "fun"
      },
      {
        "id": 7,
        "name": "color"
      }
    ],
    "title": "Mock Question 2",
    "text": "Some interesting multiple choice questions.",
    "weight": 100,
    "create_date": "2019-05-28T01:35:03.512695Z",
    "last_modify_date": "2019-05-28T01:35:03.512708Z",
    "author": null,
    "quizzes": [],
    "responses": [
      {
        "id": 26,
        "answers": [
          {
            "text": "Blue",
            "grade": 0.0,
            "comment": null
          },
          {
            "text": "Red",
            "grade": 100.0,
            "comment": null
          },
          {
            "text": "red",
            "grade": 50.0,
            "comment": null
          }
        ],
        "name": "r1",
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
        "question": 13,
        "type": {
          "max_length": null,
          "name": "string"
        }
      },
      {
        "id": 27,
        "answers": [
          {
            "text": "Blue",
            "grade": -50.0,
            "comment": null
          },
          {
            "text": "Red",
            "grade": 50.0,
            "comment": null
          },
          {
            "text": "red",
            "grade": 50.0,
            "comment": null
          }
        ],
        "name": "r2",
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
        "question": 13,
        "type": {
          "max_length": null,
          "name": "string"
        }
      },
      {
        "id": 28,
        "answers": [
          {
            "text": "Blue",
            "grade": -50.0,
            "comment": null
          },
          {
            "text": "Red",
            "grade": 50.0,
            "comment": null
          },
          {
            "text": "red",
            "grade": 50.0,
            "comment": null
          }
        ],
        "name": "r3",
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
        "question": 13,
        "type": {
          "max_length": null,
          "name": "string"
        }
      }
    ]
  }
}
```

</p>
</details>


<details><summary>CREATE A QUESTION</summary>
<p>

**POST /question/**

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
      "name": "r1",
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
      "name": "r2",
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
      "name": "r3",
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

<details><summary>TEMPLATE</summary>
<p>

**METHOD URI**

```
```

</p>
</details>