# Import Employee Endpoints

This API endpoint allows the importing of employees from CSV file. Requests are validated using Fluent Validation. Endpoints are protected with JWT-based authentication stored in HTTP-only cookies.

---

### POST import/employees

To import employees, send a `POST` request to `/v1/import-employees` with multipart/form-data containing a `file` field:

- Field name: `file`
- Accepted formats: CSV

The server validates the file data and starts the import process. Example response:
```
{ 
  "id": "68b7ffb73fb362397e6c37f0", 
  "date": "2025-09-03T08:43:35.937+00:00", 
  "importedEmployeesCount": 10, 
  "importEmployeesExistingCount": 2,       
  "importEmployeesErrorsCount": 8 
}
```
---

**Workflow:**  
1. Upload an employee file using `POST /v1/import-employees`.  
2. Server parses and validates the file, storing valid entries in the database.  
3. An ID is returned to track the import in history, along with a summary count of the import .  
 
---
### Code

The code for import employee routes can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api/blob/main/wolds-hr-api/Endpoint/EndpointsImportEmployee.cs)
