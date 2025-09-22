# API Documentation

## Overview
This project is a .NET 8 REST API** built with:

- **MS Sql Server** for data persistence.
- **Fluent Validation** for request validation.
- **JWT (jsonwebtoken)** for authentication and authorization.
- **Multer** for file uploads.
- **Postman** for intergration testing.
- **Azure Storage**

The API provides:
- Authentication (login, logout, refresh, current user)
- Employee & Department management
- User administration
- Import/export features for employees
 
---
## Database

The database is a MS Sql Server database, hosted on Azure.
  
<img width="900" src="https://github.com/user-attachments/assets/294605ed-90e4-41f8-ae90-3a267ea00259" />
 
---

## Endpoints
- [Authentication](Authentication)
- [Departments](Departments)
- [Employees](Employees)
- [Import Employees](ImportEmployees)
- [Import Employees History](ImportEmployeesHistory)
- [Users](Users)
- [Testing](Testing)
