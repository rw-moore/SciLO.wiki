<details><summary>QUIZ STRUCTURE</summary>
<p>

`id` : `int`

`title`: `str`

`description`: `text`

`weight`: `int`

`last_modify_date`: `date|str`

`bonus`: `int`

`start_end_time`: `[date|str|null, date|str|null]`

`author` `User`

`questions`: `Question[]`

`options`: `dict`

`show_solution_date`: `date|str`

</p>
</details>


available APIs for quiz:
1. GET/POST/PATCH api/quiz
2. PUT/PATCH/DELETE api/quiz/{id}
3. GET api/quiz/{id}/questions
