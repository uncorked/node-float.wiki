The following sections each outline the various methods one can use on each of the endpoints. In addition to the parameters detailed in each section, every call may contain the following parameters. If these are included in the data object, they will be encoded into the url a la GET parameters.

<table><tr><th>Parameter</th><th>Values</th><th>Notes</th></tr>
<tr><td>active</td><td>0, 1</td><td>Used in fetching People</td></tr>
<tr><td>name</td><td>(string)</td><td>Used in creating/updating People</td></tr>
<tr><td>job_title</td><td>(string)</td><td>Used in creating/updating People</td></tr>
<tr><td>email</td><td>(string)</td><td>Used in creating/updating People</td></tr>
<tr><td>department_id</td><td>(integer)</td><td>Used in creating/updating People</td></tr>
<tr><td>skills</td><td>(comma-separated strings)</td><td>Used in creating/updating People</td></tr>
<tr><td>people_id</td><td>(integer)</td><td>Used to filter Tasks</td></tr>
<tr><td>start_day</td><td>(YYYY-MM-DD)</td><td>Used to filter Tasks</td></tr>
<tr><td>weeks</td><td>(integer)</td><td>Used to filter Tasks</td></tr>
</table>

Example usage: `float.People.list({}, function(err, list) { ... });` will call `GET https://api.floatschedule.com/api/v1/people`

and

    float.People.create({name: "Spencer Williams",
                         job_title: "Developer",
                         email: "s@spencerenglish.com",
                         department_id: 2,
                         skills: "Node,JavaScript"},
                        function(err, list) { ... });`
will call

    PUT https://api.floatschedule.com/api/v1/people/?name=Spencer%20Williams&job_title=Developer&email=s%40spencerenglish.com&department_id=2&skills=Node,JavaScript


# People

<table><tr><th>Method</th><th>Parameters</th><th>Returns</th></tr>
<tr><td>list</td><td>none required</td><td>A list of people</td></tr>
<tr><td>get</td><td>id</td><td>A person</td></tr>
<tr><td>create</td><td>name, other things?</td><td>id of person</td></tr>
<tr><td>update</td><td>id</td><td></td></tr>
<tr><td>delete</td><td>id</td><td></td></tr>
</table>

# Tasks

<table><tr><th>Method</th><th>Parameters</th><th>Returns</th></tr>
<tr><td>list</td><td>none required, <code>id</code> optional</td><td>A list of Tasks, sorted on the top-level by <code>people_id</code>. If <code>id</code> is passed in Parameters, only tasks for that person will be returned.</td></tr>
</table>