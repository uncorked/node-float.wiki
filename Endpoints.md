The following sections each outline the various methods one can use on each of the endpoints. In addition to the parameters detailed in each section, every call may contain the following parameters. If these are included in the data object, they will be encoded into the url a la GET parameters.

<table><tr><th>Parameter</th><th>Values</th><th>Notes</th></tr>
<tr><td>active</td><td>0, 1</td><td>Used in People</td></tr>
<tr><td>people_id</td><td>(integer)</td><td>Used to filter Tasks</td></tr>
</table>

Example usage: `float.People.list({active: 0}, function(err, list) { ... });` will call `GET https://api.floatschedule.com/api/v1/people/?active=0`


# People

<table><tr><th>Method</th><th>Parameters</th><th>Returns</th></tr>
<tr><td>list</td><td>none required</td><td>A list of people</td></tr>
<tr><td>get</td><td><code>id</code></td><td>A person</td></tr>
</table>

# Tasks

<table><tr><th>Method</th><th>Parameters</th><th>Returns</th></tr>
<tr><td>list</td><td>none required, <code>id</code> optional</td><td>A list of Tasks, sorted on the top-level by <code>people_id</code>. If <code>id</code> is passed in Parameters, only tasks for that person will be returned.</td></tr>
</table>