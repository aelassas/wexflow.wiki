Wexflow Server is a standalone language-agnostic solution that can be integrated to an app that runs PHP, NodeJS, .NET, Ruby, Python, etc. via a RESTful API.

Basic access authentication is used for all API endpoints. Thus, Authorization header must be set in every API call.

Passwords must be hashed using the SHA256 algorithm. SHA256 is used for improved security.

Here is a sample Authorization header for the user `admin`:

```
Authorization Basic YWRtaW46MTdlNTc5OWRiODU4YzYyYmRhZTRhNmMwYmNkNzBiMGQzZTBlMDc2ODAyOTAyMmFhYWE1YmEzYTdhNmFjOTE1OA==
```

which corresponds to `username:sha256(password)` base64 encoded:

```
Basic base64(admin:17e5799db858c62bdae4a6c0bcd70b0d3e0e0768029022aaaa5ba3a7a6ac9158)
```

```
Basic base64(admin:sha256(wexflow2018))
```

The default password of the user `admin` is `wexflow2018`. For your security, change the default password after your first login.

You can access Swagger UI from: http://localhost:8000/swagger/

Some api routes may not be listed here, check Swagger UI for full list.

## Security Considerations

For production environments, it is strongly recommended to use [HTTPS/SSL](https://github.com/aelassas/wexflow/wiki/SSL) to encrypt all communication between clients and the Wexflow server.

Currently, Wexflow RESTful API uses **Basic Access Authentication** with **SHA-256 hashed passwords**. While this provides minimal protection, it has several security limitations.

To address these issues, a future update will introduce a more secure authentication mechanism based on **JWT (JSON Web Tokens)** and **PBKDF2-encrypted passwords**. This migration aims to significantly improve security by:

- Eliminating the exposure risks of basic authentication headers
- Introducing token expiration and refresh handling
- Using stronger password hashing with salting and key stretching (PBKDF2)

Until this update is released, securing Wexflow behind **HTTPS** and using strong credentials is essential for reducing potential vulnerabilities.

## Sample Clients

You can use the Wexflow RESTful API from any language that supports HTTP. Below are example clients provided for reference:

- [C# Client](https://github.com/aelassas/wexflow/wiki/C%23-Client)
- [JavaScript Client](https://github.com/aelassas/wexflow/wiki/JavaScript-Client)
- [PHP Client](https://github.com/aelassas/wexflow/wiki/PHP-client)

These samples demonstrate how to authenticate, trigger workflows, and interact with the Wexflow API.

## Dashboard
**GET** http://localhost:8000/api/v1/status-count
<br>
Returns status count.


**GET** http://localhost:8000/api/v1/entries-count-by-date?s={keyword}&from={date}&to={date}
<br>
Returns entries count by keyword and date filter.


**GET** http://localhost:8000/api/v1/search-entries-by-page-order-by?s={keyword}&from={date}&to={date}&page={page}&entriesCount={entriesCount}&heo={orderBy}
<br>
Searches for entries.


**GET** http://localhost:8000/api/v1/entry-status-date-min
<br>
Returns entry min date.


**GET** http://localhost:8000/api/v1/entry-status-date-max
<br>
Returns entry max date.

**GET** http://localhost:8000/api/v1/entry?w={workflowId}&i={jobId}
<br>
Returns workflow job entry. If jobId is not specified, it returns the latest job entry of the workflow.

Here is a sample response:
```json
{
  "Id": "2",
  "WorkflowId": 43,
  "Name": "Workflow_ExecutionGraph",
  "LaunchType": 1,
  "Description": "Workflow_ExecutionGraph",
  "Status": 1,
  "StatusDate": "19-06-2025 18:23:54"
}
```

Here are job statuses:
| Status | Integer Value |
|-------------|----------------|
| Pending     | 0              |
| Running     | 1              |
| Done(success) | 2            |
| Failed      | 3              |
| Warning     | 4              |
| Disabled    | 5              |
| Stopped     | 6              |
| Rejected    | 7              |


## Manager

**GET** http://localhost:8000/api/v1/search?s={keyword}
<br>
Search for workflows.


**GET** http://localhost:8000/api/v1/search-approval-workflows?s={keyword}
<br>
Search for approval workflows.


**GET** http://localhost:8000/api/v1/workflow?w={id}
<br>
Returns a workflow from its id.


**POST** http://localhost:8000/api/v1/start?w={id}
<br>
Starts a workflow.


**POST** http://localhost:8000/api/v1/start-with-variables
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

**POST** http://localhost:8000/api/v1/stop?w={id}
<br>
Stops a workflow.


**POST** http://localhost:8000/api/v1/suspend?w={id}
<br>
Suspends a workflow.


**POST** http://localhost:8000/api/v1/resume?w={id}
<br>
Resumes a workflow.


**POST** http://localhost:8000/api/v1/approve?w={id}
<br>
Approves a workflow.


**POST** http://localhost:8000/api/v1/disapprove?w={id}
<br>
Disapproves a workflow.

**GET** http://localhost:8000/api/v1/job?w={workflowId}&i={jobId}
<br>
Returns currently running workflow job. When job finishes, it gets removed from jobs queue which will result in an empty response but if it is the latest job it will always return the latest job status even if the job ended.

Here is a sample response:
```json
{
  "DbId": "16",
  "Id": 43,
  "InstanceId": "7d3e39df-2023-445f-9206-dfd8a4ab0a78",
  "Name": "Workflow_ExecutionGraph",
  "FilePath": null,
  "LaunchType": 1,
  "IsEnabled": true,
  "IsApproval": false,
  "EnableParallelJobs": true,
  "IsWaitingForApproval": false,
  "Description": "Workflow_ExecutionGraph",
  "IsRunning": true,
  "IsPaused": false,
  "Period": "00.00:00:00",
  "CronExpression": null,
  "IsExecutionGraphEmpty": false,
  "LocalVariables": [],
  "StartedOn": "19-06-2025 18:23:54",
  "RetryCount": 0,
  "RetryTimeout": 1500,
  "Status": "Running"
}
```

**GET** http://localhost:8000/api/v1/jobs?w={workflowId}
<br>
Returns currently running workflow jobs.

## Designer
**GET** http://localhost:8000/api/v1/tasks/{id}
<br>
Returns workflow's tasks.


**GET** http://localhost:8000/api/v1/xml/{id}
<br>
Returns a workflow as XML.

**GET** http://localhost:8000/api/v1/json/{id}
<br>
Returns a workflow as JSON.

**GET** http://localhost:8000/api/v1/task-names
<br>
Returns task names.


**GET** http://localhost:8000/api/v1/settings/{taskName}
<br>
Returns task settings.


**POST** http://localhost:8000/api/v1/task-to-xml
<br>
Returns a task as XML.


**GET** http://localhost:8000/api/v1/is-workflow-id-valid/{id}
<br>
Checks if a workflow id is valid.


**GET** http://localhost:8000/api/v1/is-cron-expression-valid?e={cronExpression}
<br>
Checks if a cron expression is valid.


**GET** http://localhost:8000/api/v1/is-period-valid/{period}
<br>
Checks if a period is valid.


**POST** http://localhost:8000/api/v1/is-xml-workflow-valid
<br>
Checks if the XML of a workflow is valid.


**POST** http://localhost:8000/api/v1/save-xml
<br>
Saves a workflow from XML.


**POST** http://localhost:8000/api/v1/save
<br>
Saves a workflow from JSON.


**POST** http://localhost:8000/api/v1/delete?w={id}
<br>
Deletes a workflow.


**POST** http://localhost:8000/api/v1/delete-workflows
<br>
Deletes workflows.


**GET** http://localhost:8000/api/v1/graph/{id}
<br>
Returns the execution graph of the workflow.


## History
**GET** http://localhost:8000/api/v1/history-entries-count-by-date?s={keyword}&from={date}&to={date}
<br>
Returns history entries count by keyword and date filter.


**GET** http://localhost:8000/api/v1/search-history-entries-by-page-order-by?s={keyword}&from={date}&to={date}&page={page}&entriesCount={entriesCount}&heo={orderBy}
<br>
Searches for history entries.


**GET** http://localhost:8000/api/v1/history-entry-status-date-min
<br>
Returns history entry min date.


**GET** http://localhost:8000/api/v1/history-entry-status-date-max
<br>
Returns history entry max date.


## Users
**GET** http://localhost:8000/api/v1/user?username={username}
<br>
Returns a user from his username.


**GET** http://localhost:8000/api/v1/search-users?keyword={keyword}&uo={orderBy}
<br>
Searches for users.


**POST** http://localhost:8000/api/v1/insert-user?username={username}&password={password}&up={userProfile}&email={email}
<br>
Inserts a user.


**POST** http://localhost:8000/api/v1/update-user?userId={userId}&username={username}&password={password}&up={userProfile}&email={email}
<br>
Updates a user.


**POST** http://localhost:8000/api/v1/update-username-email-user-profile?userId={userId}&username={username}&password={password}&up={userProfile}&email={email}
<br>
Updates the username, the email and the user profile of a user.


**POST** http://localhost:8000/api/v1/delete-user?username={username}&password={password}
<br>
Deletes a user.


**POST** http://localhost:8000/api/v1/reset-password?username={username}
<br>
Resets a password.


## Profiles
**GET** http://localhost:8000/api/v1/search-admins?keyword={keyword}&uo={orderBy}
<br>
Searches for administrators.

**GET** http://localhost:8000/api/v1/user-workflows?u={userId}
<br>
Returns user workflows.
<br>

**POST** http://localhost:8000/api/v1/save-user-workflows
<br>
Saves user workflow relations.
