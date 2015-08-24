The following sections each outline the various methods one can use on each of the endpoints. In addition to the parameters detailed in each section, every call may contain various parameters. If these are included in the data object, they will be encoded into the url a la GET parameters. The following list shows some examples of parameters you may wish to send, and for what purpose:

<table><tr><th>Parameter</th><th>Values</th><th>Notes</th></tr>
<tr><td>active</td><td>0, 1</td><td>Used in fetching People</td></tr>
<tr><td>name</td><td>(string)</td><td>Used in creating/updating People</td></tr>
<tr><td>job_title</td><td>(string)</td><td>Used in creating/updating People</td></tr>
<tr><td>email</td><td>(string)</td><td>Used in creating/updating People</td></tr>
<tr><td>department_id</td><td>(integer)</td><td>Used in creating/updating People</td></tr>
<tr><td>skills</td><td>(comma-separated strings)</td><td>Used in creating/updating People</td></tr>
<tr><td>people_id</td><td>(integer)</td><td>Used in filtering/creating Tasks</td></tr>
<tr><td>start_day</td><td>(YYYY-MM-DD)</td><td>Used to filter Tasks</td></tr>
<tr><td>weeks</td><td>(integer)</td><td>Used to filter Tasks</td></tr>
<tr><td>project_id</td><td>(integer)</td><td>Used in creating Tasks</td></tr>
<tr><td>start_date</td><td>(YYYY-MM-DD)</td><td>Used in creating Tasks</td></tr>
<tr><td>end_date</td><td>(YYYY-MM-DD)</td><td>Used in creating Tasks/Holidays/Milestones</td></tr>
<tr><td>hours_pd</td><td>(integer)</td><td>Used in creating Tasks</td></tr>
<tr><td>project_name</td><td>(string)</td><td>Used in creating Projects</td></tr>
<tr><td>description</td><td>(string)</td><td>Used in creating Projects</td></tr>
<tr><td>color</td><td>(8-bit hex string)</td><td>Used in creating Projects</td></tr>
<tr><td>client_id</td><td>(integer)</td><td>Used in creating Projects</td></tr>
<tr><td>tags</td><td>(comma-separated strings)</td><td>Used in creating Projects</td></tr>
<tr><td>holiday_name</td><td>(string)</td><td>Used in creating Holidays</td></tr>
<tr><td>date</td><td>(YYYY-MM-DD)</td><td>Used in creating Holidays/Milestones</td></tr>
<tr><td>milestone_name</td><td>(string)</td><td>Used in creating Milestones</td></tr>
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

In general, `list` and `get` use GET, `create` uses POST, `update` uses PUT and `delete` uses DELETE.

# Projects

<table><tr><td>Method</td><td>Parameters</th><td>Returns</td></tr>
<tr><td>list</td><td>none required</td><td>A list of Projects</td></tr>
<tr><td>get</td><td>id</td><td>A Project</td></tr>
<tr><td>create</td><td>project_name</td><td>the new Project</td></tr>
<tr><td>update</td><td>id</td><td>the updated Project</td></tr>
<tr><td>delete</td><td>id</td><td>a status object showing action, status and the id of the deleted Project</td></tr>
</table>

# People

<table><tr><th>Method</th><th>Parameters</th><th>Returns</th></tr>
<tr><td>list</td><td>none required</td><td>A list of people</td></tr>
<tr><td>get</td><td>id</td><td>A person</td></tr>
<tr><td>create</td><td>name</td><td>the new Person</td></tr>
<tr><td>update</td><td>id</td><td>the updated Person</td></tr>
<tr><td>delete</td><td>id</td><td>a status object showing action, status and the id of the deleted Person</td></tr>
</table>

# Tasks

<table><tr><th>Method</th><th>Parameters</th><th>Returns</th></tr>
<tr><td>list</td><td>none required, <code>people_id</code> optional</td><td>A list of Tasks, sorted on the top-level by <code>people_id</code>. If <code>people_id</code> is passed in Parameters, only tasks for that person will be returned.</td></tr>
<tr><td>get</td><td>id</td><td>One Task</td></tr>
<tr><td>create</td><td>people_id, project_id, start_date, end_date, hours_pd</td><td>id of new Task</td></tr>
<tr><td>update</td><td>id</td><td>the updated Task</td></tr>
<tr><td>delete</td><td>id</td><td></td></tr>
</table>

# Holidays

<table><tr><td>Method</td><td>Parameters</th><td>Returns</td></tr>
<tr><td>list</td><td>none required</td><td>A list of Holidays</td></tr>
<tr><td>get</td><td>id</td><td>A Holiday</td></tr>
<tr><td>create</td><td>holiday_name</td><td>the new Holiday</td></tr>
<tr><td>update</td><td>id</td><td>the updated Holiday</td></tr>
<tr><td>delete</td><td>id</td><td>a status object showing action, status and the id of the deleted Holiday</td></tr>
</table>

# Milestones

<table><tr><td>Method</td><td>Parameters</th><td>Returns</td></tr>
<tr><td>list</td><td>none required</td><td>A list of Projects</td></tr>
<tr><td>get</td><td>id</td><td>A Project</td></tr>
<tr><td>create</td><td>name</td><td>the new Milestone</td></tr>
<tr><td>update</td><td>id</td><td>the updated Milestone</td></tr>
<tr><td>delete</td><td>id</td><td>a status object showing action, status and the id of the deleted Milestone</td></tr>
</table>