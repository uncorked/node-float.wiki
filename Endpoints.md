# People

<table><tr><th>Method</th><th>Parameters</th><th>Returns</th></tr>
<tr><td>list</td><td>none required</td><td>A list of people</td></tr>
<tr><td>get</td><td>`id`</td><td>A person</td></tr>
</table>

# Tasks

<table><tr><th>Method</th><th>Parameters</th><th>Returns</th></tr>
<tr><td>list</td><td>none required, `id` optional</td><td>A list of Tasks, sorted on the top-level by `people_id`. If `id` is passed in Parameters, only tasks for that person will be returned.</td></tr>
</table>