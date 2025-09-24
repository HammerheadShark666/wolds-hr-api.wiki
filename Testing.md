# Testing

This API uses **Postman** for automated testing of all endpoints. Authentication is handled via HTTP-only cookies, and Fluent Validation validate all requests.

Tests cover: 

* Authentication
* Departments
* Employees
* Import Employees
* Import Employees history 

The test include CRUD operations, search functionality, file uploads, and import history management.

The automated testing is done as part of the CI/CD worlflow.

---
### Code

The code for testing can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api/tree/main/PostmanCollections)