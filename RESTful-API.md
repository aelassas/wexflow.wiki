Wexflow Server is a standalone language-agnostic solution that can be integrated to an app that runs PHP, NodeJS, Ruby, Python, etc. via a RESTful API.

Basic access authentication is used for all API methods. Thus, Authorization header must be set in every API call.

Passwords must be encrypted in MD5 checksums.

Here is a sample Authorization header for the user admin:

```
Authorization Basic YWRtaW46ZWUwNWVhYWJhN2I3NmYxNmUyODVkOTgzZDYwNWM5YmY=
```

which corresponds to username:md5(password) base64 encoded:

```
Basic base64(admin:ee05eaaba7b76f16e285d983d605c9bf)
```

```
Basic base64(admin:md5(wexflow2018))
```

The default password of the user admin is wexflow2018. You can change it from the back end.

You can access Swagger UI from http://localhost:8000.

## Dashboard
**GET** http://localhost:8000/wexflow/statusCount
<br>
Returns status count.


**GET** http://localhost:8000/wexflow/entriesCountByDate?s={keyword}&from={date}&to={date}
<br>
Returns entries count by keyword and date filter.


**GET** http://localhost:8000/wexflow/searchEntriesByPageOrderBy?s={keyword}&from={date}&to={date}&page={page}&entriesCount={entriesCount}&heo={orderBy}
<br>
Searches for entries.


**GET** http://localhost:8000/wexflow/entryStatusDateMin
<br>
Returns entry min date.


**GET** http://localhost:8000/wexflow/entryStatusDateMax
<br>
Returns entry max date.


## Manager

**GET** http://localhost:8000/wexflow/search?s={keyword}
<br>
Search for workflows.


**GET** http://localhost:8000/wexflow/searchApprovalWorkflows?s={keyword}
<br>
Search for approval workflows.


**GET** http://localhost:8000/wexflow/workflow?w={id}
<br>
Returns a workflow from its id.


**POST** http://localhost:8000/wexflow/start?w={id}
<br>
Starts a workflow.


**POST** http://localhost:8000/wexflow/startWithVariables
<br>
Starts a workflow with variables.

Here is a sample payload:

```json
{
	"WorkflowId":131,
	"Variables":[
	  {
		 "Name":"restVar1",
		 "Value":"C:\\WexflowTesting\\file1.txt"
	  },
	  {
		 "Name":"restVar2",
		 "Value":"C:\\WexflowTesting\\file2.txt"
	  }
	]
}
```

Here is a sample workflow:

```xml
<Workflow xmlns="urn:wexflow-schema" id="138" name="Workflow_RestVariables" description="Workflow_RestVariables">
  <Settings>
    <Setting name="launchType" value="trigger" />
    <Setting name="enabled" value="true" />
  </Settings>
  <LocalVariables></LocalVariables>
  <Tasks>
    <Task id="1" name="FilesLoader" description="Loading files" enabled="true">
      <Setting name="file" value="$restVar1" />
      <Setting name="file" value="$restVar2" />
    </Task>
    <Task id="2" name="ListFiles" description="Listing files" enabled="true"></Task>
  </Tasks>
</Workflow>
```

**POST** http://localhost:8000/wexflow/stop?w={id}
<br>
Stops a workflow.


**POST** http://localhost:8000/wexflow/suspend?w={id}
<br>
Suspends a workflow.


**POST** http://localhost:8000/wexflow/resume?w={id}
<br>
Resumes a workflow.


**POST** http://localhost:8000/wexflow/approve?w={id}
<br>
Approves a workflow.


**POST** http://localhost:8000/wexflow/disapprove?w={id}
<br>
Disapproves a workflow.


## Designer
**GET** http://localhost:8000/wexflow/tasks/{id}
<br>
Returns workflow's tasks.


**GET** http://localhost:8000/wexflow/xml/{id}
<br>
Returns a workflow as XML.

**GET** http://localhost:8000/wexflow/json/{id}
<br>
Returns a workflow as JSON.

**GET** http://localhost:8000/wexflow/taskNames
<br>
Returns task names.


**GET** http://localhost:8000/wexflow/settings/{taskName}
<br>
Returns task settings.


**POST** http://localhost:8000/wexflow/taskToXml
<br>
Returns a task as XML.


**GET** http://localhost:8000/wexflow/isWorkflowIdValid/{id}
<br>
Checks if a workflow id is valid.


**GET** http://localhost:8000/wexflow/isCronExpressionValid?e={cronExpression}
<br>
Checks if a cron expression is valid.


**GET** http://localhost:8000/wexflow/isPeriodValid/{period}
<br>
Checks if a period is valid.


**POST** http://localhost:8000/wexflow/isXmlWorkflowValid
<br>
Checks if the XML of a workflow is valid.


**POST** http://localhost:8000/wexflow/saveXml
<br>
Saves a workflow from XML.


**POST** http://localhost:8000/wexflow/save
<br>
Saves a workflow from JSON.


**POST** http://localhost:8000/wexflow/delete?w={id}
<br>
Deletes a workflow.


**POST** http://localhost:8000/wexflow/deleteWorkflows
<br>
Deletes workflows.


**GET** http://localhost:8000/wexflow/graph/{id}
<br>
Returns the execution graph of the workflow.


## History
**GET** http://localhost:8000/wexflow/historyEntriesCountByDate?s={keyword}&from={date}&to={date}
<br>
Returns history entries count by keyword and date filter.


**GET** http://localhost:8000/wexflow/searchHistoryEntriesByPageOrderBy?s={keyword}&from={date}&to={date}&page={page}&entriesCount={entriesCount}&heo={orderBy}
<br>
Searches for history entries.


**GET** http://localhost:8000/wexflow/historyEntryStatusDateMin
<br>
Returns history entry min date.


**GET** http://localhost:8000/wexflow/historyEntryStatusDateMax
<br>
Returns history entry max date.


## Users
**GET** http://localhost:8000/wexflow/user?username={username}
<br>
Returns a user from his username.


**GET** http://localhost:8000/wexflow/searchUsers?keyword={keyword}&uo={orderBy}
<br>
Searches for users.


**POST** http://localhost:8000/wexflow/insertUser?username={username}&password={password}&up={userProfile}&email={email}
<br>
Inserts a user.


**POST** http://localhost:8000/wexflow/updateUser?userId={userId}&username={username}&password={password}&up={userProfile}&email={email}
<br>
Updates a user.


**POST** http://localhost:8000/wexflow/updateUsernameAndEmailAndUserProfile?userId={userId}&username={username}&password={password}&up={userProfile}&email={email}
<br>
Updates the username, the email and the user profile of a user.


**POST** http://localhost:8000/wexflow/deleteUser?username={username}&password={password}
<br>
Deletes a user.


**POST** http://localhost:8000/wexflow/resetPassword?username={username}
<br>
Resets a password.


## Profiles
**GET** http://localhost:8000/wexflow/searchAdmins?keyword={keyword}&uo={orderBy}
<br>
Searches for administrators.

**GET** http://localhost:8000/wexflow/userWorkflows?u={userId}
<br>
Returns user workflows.
<br>

**POST** http://localhost:8000/wexflow/saveUserWorkflows
<br>
Saves user workflow relations.
