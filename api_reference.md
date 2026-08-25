Exercise B: API Reference Entry
Create a New Task
Endpoint
HTTP Method: POST
Endpoint Path:
/api/v1/projects/{projectId}/tasks

Description
Creates a new task in a specified project for an authenticated user.
The task must contain a title, assignee user ID, due date, and priority. The description is optional. The priority must be low, medium, or high.
Path Parameters
Parameter
Type
Required
Description
projectId
string
Yes
The unique ID of the project where the task will be created.

Request Body Parameters
Parameter
Type
Required
Description
title
string
Yes
The name or title of the task.
description
string
No
Additional information about the task.
assigneeId
string
Yes
The unique ID of the user assigned to the task.
dueDate
string
Yes
The date when the task is due, using the YYYY-MM-DD format.
priority
string
Yes
The task priority. Accepted values are low, medium, or high.

Request Headers
Header
Required
Description
Authorization
Yes
Bearer access token used to authenticate the user.
Content-Type
Yes
Must be application/json because the request body uses JSON.

Example Request
POST /api/v1/projects/proj_1001/tasks HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6...
Content-Type: application/json

Example Request Body
{
  "title": "Complete database design",
  "description": "Create the database schema and prepare the SQL scripts.",
  "assigneeId": "user_2045",
  "dueDate": "2026-09-15",
  "priority": "high"
}

HTTP Response Codes
Status Code
Meaning
201 Created
The task was successfully created.
400 Bad Request
The request contains invalid or missing data.
401 Unauthorized
Authentication is missing or the access token is invalid.
403 Forbidden
The authenticated user does not have permission to create tasks in the project.
404 Not Found
The specified project or assignee does not exist.
409 Conflict
The task cannot be created because it conflicts with an existing resource or project rule.
422 Unprocessable Entity
The request format is valid, but one or more values fail validation, such as an invalid priority.
500 Internal Server Error
An unexpected error occurred on the server.

Example Successful Response
HTTP Status: 201 Created
{
  "id": "task_7834",
  "projectId": "proj_1001",
  "title": "Complete database design",
  "description": "Create the database schema and prepare the SQL scripts.",
  "assigneeId": "user_2045",
  "dueDate": "2026-09-15",
  "priority": "high",
  "status": "pending",
  "createdAt": "2026-08-21T08:35:12Z"
}

Response Field Descriptions
Field
Type
Description
id
string
Unique identifier assigned to the new task.
projectId
string
Identifier of the project containing the task.
title
string
Title of the created task.
description
string
Description provided for the task.
assigneeId
string
ID of the user assigned to the task.
dueDate
string
Date by which the task should be completed.
priority
string
Task priority: low, medium, or high.
status
string
Current task status. A newly created task starts as pending.
createdAt
string
Date and time when the task was created in ISO 8601 format.


