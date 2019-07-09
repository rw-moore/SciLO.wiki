<details><summary>QUIZ STRUCTURE</summary>
<p>

`id` : `int`

`title`: `str`

`last_modify_date`: `date|str`

`bonus`: `int`

`start_end_time`: `[date|str|null, date|str|null]`

`author` `User`

`questions`: `Question[]`

`options`: `dict`

`show_solution_date`: `date|str`

`later_time`: `date`

</p>
</details>

<details><summary>CREATE A QUIZ </summary>
<p>

```json

{
  "title": "123",
  "start_end_time": [
    "2019-07-04 12:27:11",
    "2019-07-06 12:27:11"
  ],
  "grade-policy": {
    "late-time": "2019-07-25 12:27:16",
    "attempt-limit": 3,
    "free-attempts": 1,
    "method": "highest"
  },
  "questions": [
    {
      "id": "4",
      "mark": "50"
    },
    {
      "id": "3",
      "mark": "100"
    }
  ],
  "show_solution_date": "2019-07-10 12:27:11",
  "later_time": "2019-08-10 12:27:11"
}
```

</p>
</details>


available APIs for quiz:
1. GET/POST/PATCH api/quiz
2. PUT/PATCH/DELETE api/quiz/{id}
3. GET api/quiz/{id}/questions
