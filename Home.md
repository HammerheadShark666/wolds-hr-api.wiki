# API Documentation

## Overview
This project is a .NET 8 REST API** built with:

- **Azure Sql Server** for data persistence.
- **Minimal Api**
- **Fluent Validation** for request validation.
- **JWT (jsonwebtoken - HttpOnly)** for authentication and authorization. 
- **Unit Testing**
- **Postman** for intergration testing.
- **Azure Storage**
- **Hosted on Azure Service App**
- **Deployed with CI/CD through Github**

The API provides:
- Authentication (login, logout, refresh)
- Employee & Department management 
- Import for employees
 
---
## Database

The database is a MS Sql Server database, hosted on Azure.
  
<img width="1000" src="https://github.com/user-attachments/assets/294605ed-90e4-41f8-ae90-3a267ea00259" />
 
---

## Hosting

The api is hosted on an Azure App Service.

<img width="1000" src="https://github.com/user-attachments/assets/db467dc9-b15e-4890-adb7-d0af71433552" />

---

## Storage

Photos are stored in an Azure Storage Container

<img width="1000" src="https://github.com/user-attachments/assets/9df40b23-5860-4d08-8376-1232caea16f5" />

---

## Endpoints
- [Authentication](Authentication)
- [Departments](Departments)
- [Employees](Employees)
- [Import Employees](Import-Employees)
- [Import Employees History](Import-Employees-History)
- [Testing](Testing)
