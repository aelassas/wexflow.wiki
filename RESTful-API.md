# Table of Contents

1. [Introduction](#introduction)  
1. [JWT Authentication](#jwt-authentication)  
1. [Sample Clients](#sample-clients)  
1. [Security Considerations](#security-considerations)  
1. [Swagger](#swagger)
1. [Workflow Notifications via SSE](#workflow-notifications-via-sse)
1. [Endpoints](#endpoints)  

# Introduction
Wexflow Server is a standalone workflow engine that helps automate tasks such as file handling, data processing, report generation, and more. It is language-independent, which means you can use it with any technology—whether your app is built in PHP, Node.js, .NET, Python, Ruby, or something else. Wexflow provides a RESTful API so your application can communicate with it over HTTP.

Beyond standard request-response operations, you can receive real-time workflow job status updates through **Server-Sent Events (SSE)**. For detailed instructions on how to subscribe to workflow status notifications via SSE, see the [Workflow Notifications via SSE](https://github.com/aelassas/wexflow/wiki/Workflow-Notifications-via-SSE) page.

This API lets you control workflows from your own software. You can start, stop, and monitor workflows, view logs, manage users, and access system information. Wexflow handles all the execution, so you can focus on your application logic while automating background processes with ease.

# Authentication
All Wexflow API endpoints are secured with JWT authentication. Every API request must include an `Authorization` header containing a valid **Bearer token**.

To get a JWT token, call the following endpoint:
```
POST http://localhost:8000/api/v1/login
```

With this JSON payload:
```js
{
  'username': 'username',
  'password': 'password',
  'stayConnected': false,
}
```

If the credentials are valid, you'll receive a response like:
```js
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

Include the token in your `Authorization` header for all subsequent requests:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

The default password of the user `admin` is `wexflow2018`. For security reasons, change it after your first login.

# Sample Clients

Wexflow provides a RESTful API that can be consumed from any programming language. Below are sample clients demonstrating how to authenticate, use access tokens, trigger workflows, and interact with the API:

- [C# Client](https://github.com/aelassas/wexflow/wiki/C%23-Client)  
- [PowerShell Client](https://github.com/aelassas/wexflow/wiki/PowerShell-Client)
- [JavaScript Client](https://github.com/aelassas/wexflow/wiki/JavaScript-Client)  
- [PHP Client](https://github.com/aelassas/wexflow/wiki/PHP-client)  
- [Python Client](https://github.com/aelassas/wexflow/wiki/Python-Client)  
- [Go Client](https://github.com/aelassas/wexflow/wiki/Go-Client)  
- [Rust Client](https://github.com/aelassas/wexflow/wiki/Rust-Client)  
- [Ruby Client](https://github.com/aelassas/wexflow/wiki/Ruby-Client)  
- [Java Client](https://github.com/aelassas/wexflow/wiki/Java-Client)  
- [C++ Client](https://github.com/aelassas/wexflow/wiki/CPP-Client)

You can find the source code for all these clients in the [samples/clients](https://github.com/aelassas/wexflow/tree/main/samples/clients/client) directory of the main Wexflow repository.

These examples serve as practical starting points to integrate Wexflow into your own applications regardless of the tech stack you're using.

# Security Considerations

Wexflow uses a secure authentication mechanism based on **JWT (JSON Web Tokens)**, **PBKDF2-hashed passwords**, HttpOnly secure cookies and HTTPS/SSL. 

For production environments, it is strongly recommended to use [HTTPS/SSL](https://github.com/aelassas/wexflow/wiki/SSL) to encrypt all communication between clients and the Wexflow server.

Securing Wexflow behind **HTTPS** and using strong credentials is essential for reducing potential vulnerabilities.

These measures help protect against XSS, XST, CSRF, MITM, token theft, and insecure password storage.

# Swagger

Wexflow provides a built-in Swagger interface for exploring and testing the API: http://localhost:8000/swagger-ui/

Some api routes may not be listed here, check Swagger UI for full list.

# Workflow Notifications via SSE

You can subscribe to a Server-Sent Events (SSE) endpoint that notifies your client when a workflow job finishes or stops.

For detailed instructions on how to subscribe to workflow status notifications via SSE, see the [Workflow Notifications via SSE](https://github.com/aelassas/wexflow/wiki/Workflow-Notifications-via-SSE) page.

# Endpoints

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

**POST** http://localhost:8000/api/v1/stop?w={id}&i={jobId}
<br>
Stops a workflow.


**POST** http://localhost:8000/api/v1/suspend?w={id}&i={jobId}
<br>
Suspends a workflow.


**POST** http://localhost:8000/api/v1/resume?w={id}&i={jobId}
<br>
Resumes a workflow.


**POST** http://localhost:8000/api/v1/approve?w={id}&i={jobId}
<br>
Approves a workflow.


**POST** http://localhost:8000/api/v1/disapprove?w={id}&i={jobId}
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
