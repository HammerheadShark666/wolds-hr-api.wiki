# Import Employee History Endpoints

This API allows you to track and manage previously imported employee data. All requests are validated using Fluent Validation and protected with JWT-based authentication using HTTP-only cookies.

---

### GET import/employees/history
 
To view the full import history, send a `GET` request to `/v1/import-employee-history`. Example response:
```
[
  {
    "id": "220594b0-86cc-45bd-8a14-ae6989c5224a",
    "date": "2025-09-03T12:00:00Z" 
  },
  {
    "id": "7d93e33e-c611-461f-ad83-51a539e77c91",
    "date": "2025-09-02T15:00:00Z" 
  }
]
```
---
### POST import/employees/history/employees

To view only successfully imported records with paging, send a `GET` request to `/v1/import-employee-history/employees`. 
```
{
  "id": "7d93e33e-c611-461f-ad83-51a539e77c91";
  "page": 1;
  "pageSize": 5;
}
```
Example response:
```
{
  "page": 1,
  "pageSize": 5,
  "totalEmployees": 12,
  "totalPages": 3,
  "employees": [{
    "id": "7d93e33e-c611-461f-ad83-51a539e77c91",
    "firstName": "John",
    "lastName": "Doe",
    "dateOfBirth": "1999-10-07",
    "hireDate": "2020-11-23",
    "email": "john.doe@example.com",
    "photo: "00043439-5a84-4135-970d-152b2cd82bbe.jpg",
    "phoneNumber: "34534534534",
    "departmentId": "f5abf1bf-3fe7-42ef-9406-b39cfde22331"
  }]
}
```
---
### POST import/employees/history/existing

To view skipped records (already existing), use `/v1/import-employee-history/existing-employees`. 
```
{
  "id": "7d93e33e-c611-461f-ad83-51a539e77c91";
  "page": 1;
  "pageSize": 5;
}
```
Example response:
```
{
  "page": 1,
  "pageSize": 5,
  "totalEmployees": 12,
  "totalPages": 3,
  "employees": [{
    "id": "7d93e33e-c611-461f-ad83-51a539e77c91",
    "firstName": "John",
    "lastName": "Doe",
    "dateOfBirth": "1999-10-07",
    "hireDate": "2020-11-23",
    "email": "john.doe@example.com",
    "photo: "00043439-5a84-4135-970d-152b2cd82bbe.jpg",
    "phoneNumber: "34534534534",
    "departmentId": "f5abf1bf-3fe7-42ef-9406-b39cfde22331"
  }]
}
``` 
---
### POST import/employees/history/failed

To view failed records, use `/v1/import-employee-history/failed`. 
```
{
  "id": "7d93e33e-c611-461f-ad83-51a539e77c91";
  "page": 1;
  "pageSize": 5;
}
```
Example response:
```
{
  "page": 1,
  "pageSize": 5,
  "totalEmployees": 12,
  "totalPages": 3, 
  "employees": [{"_id": "7d93e33e-c611-461f-ad83-51a539e77c91",
                 "employee": "Jackson,Peter,1944-12-08,1999-10-02,,,",
                 "error": [
                    "Date of birth must be after Jan 1, 1950",
                    "Hire date must be after Jan 1, 2000"
               ],
               "importEmployeesId": "b87fe060-00e3-41f7-b735-080384c4402b"}] 
}
``` 
---
### DELETE import/employees/history/:id

To delete a specific import batch, send a `DELETE` request to `/v1/import-employee-history/:id`, replacing `:id` with the import history id. Example response:
```
{
  "message": "Import history deleted"
}
```
---

**Workflow:**  
1. View full import history with `GET /v1/import-employee-history`.  
2. Check subsets of history using `/employees`, `/existing-employees`, or `/failed` endpoints.  
3. Delete import batches with `DELETE /v1/import-employee-history/:id` as needed.  

All responses are JSON arrays or objects with consistent structure for tracking import operations.

---
### Code

The code for import employee history routes can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api/blob/main/wolds-hr-api/Endpoint/EndpointsImportEmployeeHistory.cs)

