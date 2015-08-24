Setting up a new Float object gives you access to their API via a few endpoints:

<table><tr><th>Endpoint</th><th>Description</th></tr>
<tr><td>People</td><td>The people in your Float organization</td></tr>
<tr><td>Projects</td><td>The projects set up in your Float organization</td></tr>
<tr><td>Clients</td><td>The clients your Float projects are for</td></tr>
<tr><td>Tasks</td><td>The individual tasks. These bind a People with a Project, along with start date, end date and number of hours.</td></tr>
<tr><td>Holidays</td><td>The holidays set up for your Float organization</td></tr>
<tr><td>Milestones</td><td>The milestones set up for your Float organization</td></tr>
</table>

A few methods are available for each endpoint:

<table><tr><th>Method</th><th>HTTP Method</th><th>Parameters</th><th>Returns</th></tr>
<tr><td>list</td><td>GET</td><td>none required. if one or more are provided, list may be filtered.</td><td>a list of items.</td></tr>
<tr><td>get</td><td>GET</td><td>id</td><td>An item</td></tr>
<tr><td>create</td><td>POST</td><td>one or more parameters, depending on the endpoint.</td><td>the new item.</td></tr>
<tr><td>update</td><td>PUT</td><td>id</td><td>the updated item</td></tr>
<tr><td>delete</td><td>DELETE</td><td>id</td><td>a status object showing action, status and the id of the deleted item</td></tr>
</table>

Parameters passed to an endpoint's method will be encoded into the url a la GET parameters. The following list shows some examples of parameters you may wish to send, and for what purpose:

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

# Example usage

`float.People.list({}, function(err, list) { ... });` will result in `GET https://api.floatschedule.com/api/v1/people`

and

    float.People.create({name: "Spencer Williams",
                         job_title: "Developer",
                         email: "s@spencerenglish.com",
                         department_id: 2,
                         skills: "Node,JavaScript"},
                        function(err, list) { ... });`
will result in

    PUT https://api.floatschedule.com/api/v1/people/?name=Spencer%20Williams&job_title=Developer&email=s%40spencerenglish.com&department_id=2&skills=Node,JavaScript