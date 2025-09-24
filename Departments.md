# Department Endpoints

This API allows you to manage departments, including creating, retrieving, updating, and deleting departments. All requests are validated using Fluent Validation, and most endpoints are protected with JWT-based authentication (using HTTP-only cookies).

---
### GET /departments 

To list all departments, send a `GET` request to `/v1/departments`. If authenticated, the server will return a JSON array of department objects:
```
[
  { "id": "1873aa0a-86fc-4773-ad33-641ba3851be1", "name": "Engineering" },
  { "id": "faf8775c-9d71-480b-92aa-0e65690d388c", "name": "Human Resources" }
]
```

---
### GET /departments/:id

To retrieve a specific department by ID, send a `GET` request to `/v1/departments/:id`, replacing `:id` with the department's ID. Example response:
```
{
  "id": "1873aa0a-86fc-4773-ad33-641ba3851be1",
  "name": "Engineering"
}
```
---
### GET /departments/name/:name

To retrieve a specific department by name, send a `GET` request to `/v1/departments/name/:name`, replacing `:name` with the department's name. Example response:
```
{
  "id": "1873aa0a-86fc-4773-ad33-641ba3851be1",
  "name": "Engineering"
}
```
---
### POST /departments

To create a new department, send a `POST` request to `/v1/departments` with a JSON body containing the department name:
```
{
  "name": "Finance"
}
```
The server will respond with the created department object:
```
{
  "id": "1873aa0a-86fc-4773-ad33-641ba3851be1",
  "name": "Finance"
}
```
---
### PUT /departments/:id

To update a department, send a `PUT` request to `/v1/departments/:id` with the updated department data:
```
{
  "name": "Operations"
}
```
The server will respond with the updated department object:
```
{ 
  "message": "Department updated successfully", 
  "departmentId": 1873aa0a-86fc-4773-ad33-641ba3851be1 
}
```
---
### DELETE /departments/:id

To delete a department, send a `DELETE` request to `/v1/departments/:id`. The response confirms deletion:
```
{ 
  "message": "Department deleted" 
}
```
--- 
**Workflow Overview:**  
1. List all departments with `GET /v1/departments`.  
2. Create new departments using `POST /v1/departments` with a valid name.  
3. Retrieve or update a department using `GET` or `PUT /v1/departments/:id`.  
4. Delete a department using `DELETE /v1/departments/:id`.  
5. Optionally, find a department by name using `/v1/departments/name/:name`.  

---
### Code

The code for department routes can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api/blob/main/wolds-hr-api/Endpoint/EndpointsDepartment.cs)
