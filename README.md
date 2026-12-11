# 🎓 Student Registration Portal

A cloud-connected student registration application built using **HTML, CSS, JavaScript, Azure Functions, Node.js and Azure SQL Database**.

This project demonstrates how a frontend application communicates with a serverless REST API to store and retrieve data from a cloud-hosted relational database.

![Azure](https://img.shields.io/badge/Microsoft-Azure-0078D4?logo=microsoftazure)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript)
![Database](https://img.shields.io/badge/Database-Azure%20SQL-0078D4)

## 📌 Project Overview

The Student Registration Portal allows users to register students, store their information in Azure SQL Database, and retrieve registered students through an HTTP-triggered Azure Function.

The project demonstrates end-to-end application integration, serverless computing, cloud database management, API development and cloud deployment.

## 🏗️ Architecture

```mermaid
flowchart TD
    subgraph Local[Local Computer]
        A[HTML / CSS / JavaScript]
    end
    subgraph Azure[Microsoft Azure]
        B[Azure Function App - Node.js]
        C[(Azure SQL Database - Students Table)]
    end
    A -->|HTTPS GET / POST| B
    B -->|Parameterized SQL queries| C
    C -->|Query results| B
    B -->|JSON response| A
```

The frontend runs locally using VS Code Live Server, while the backend and database are hosted in Microsoft Azure.

## ✨ Features

- Register students using full name, email and course.
- Store student records in Azure SQL Database.
- Retrieve and display registered students in an HTML table.
- HTTP-triggered serverless API supporting GET and POST.
- Required-field validation and error handling.
- Parameterized SQL queries.
- Database connection pooling and environment-based configuration.
- Responsive frontend design.
- Cross-Origin Resource Sharing (CORS) configuration.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend logic and Fetch API |
| Node.js | Backend runtime |
| Azure Functions v4 programming model | Serverless HTTP API |
| Azure SQL Database | Persistent data storage |
| mssql | Node.js SQL database connectivity |
| SSMS | Database administration and testing |
| Azure Functions Core Tools | Local development and deployment |
| Git & GitHub | Version control |
| VS Code Live Server | Local frontend hosting |

## 📁 Project Structure

```text
student-portal-project/
├── student-portal/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── student-api/
│   ├── src/
│   │   ├── db.js
│   │   └── functions/
│   │       └── students.js
│   ├── host.json
│   ├── package.json
│   ├── package-lock.json
│   └── local.settings.json  # Local only; not committed
├── .gitignore
└── README.md
```

## ⚙️ Setup and Installation

### 1. Prerequisites

- Azure subscription
- Node.js compatible with the Azure Functions runtime
- Azure Functions Core Tools v4
- VS Code with Azure Functions and Live Server extensions
- SSMS or another SQL client
- Git

### 2. Configure Azure SQL Database

Create an Azure SQL Server and a database named `StudentPortalDB`. Configure the SQL firewall to allow your development machine and the deployed Function App to connect.

Connect using SSMS and execute:

```sql
CREATE TABLE Students (
    StudentID INT IDENTITY(1,1) PRIMARY KEY,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(150) NOT NULL,
    Course VARCHAR(100) NOT NULL,
    RegistrationDate DATETIME2 DEFAULT GETDATE()
);
```

### 3. Configure the backend

From the project root:

```bash
cd student-api
npm install
```

Create `local.settings.json` inside `student-api`:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "node",
    "DB_USER": "YOUR_SQL_USERNAME",
    "DB_PASSWORD": "YOUR_SQL_PASSWORD",
    "DB_SERVER": "YOUR_SQL_SERVER.database.windows.net",
    "DB_DATABASE": "StudentPortalDB"
  },
  "Host": {
    "CORS": "http://127.0.0.1:5500,http://localhost:5500"
  }
}
```

Replace the placeholders with your own database credentials. Start Azurite if local storage emulation is required by your Functions configuration.

### 4. Run the API locally

```bash
func start
```

Local API endpoint:

```text
http://localhost:7071/api/students
```

### 5. Run the frontend

In `student-portal/script.js`, set:

```javascript
const API_URL = "http://localhost:7071/api/students";
```

Open `student-portal/index.html` using VS Code Live Server.

```text
http://127.0.0.1:5500
```

## 🔌 API Endpoints

| Method | Endpoint | Description | Success status |
|---|---|---|---|
| POST | `/api/students` | Register a new student | 201 Created |
| GET | `/api/students` | Retrieve all students | 200 OK |

### POST — Register a student

Example request body:

```json
{
  "fullName": "Test Student",
  "email": "student@example.com",
  "course": "DevOps Engineering"
}
```

Expected response:

```json
{
  "message": "Student registered successfully!"
}
```

### GET — Retrieve students

Example response:

```json
[
  {
    "StudentID": 1,
    "FullName": "Test Student",
    "Email": "student@example.com",
    "Course": "DevOps Engineering",
    "RegistrationDate": "2026-01-01T10:00:00.000Z"
  }
]
```

## ☁️ Azure Deployment

### 1. Deploy the Azure Function

Create a Function App in Azure with a compatible Node.js runtime. Sign in to Azure using Azure CLI (`az login`) or the Azure Functions extension, then run from the backend directory:

```bash
func azure functionapp publish YOUR_FUNCTION_APP_NAME
```

### 2. Configure application settings

Navigate to **Function App → Settings → Environment variables** and add:

| Variable | Value |
|---|---|
| `DB_USER` | SQL username |
| `DB_PASSWORD` | SQL password |
| `DB_SERVER` | SQL server hostname |
| `DB_DATABASE` | StudentPortalDB |

Save the settings and ensure the SQL networking configuration permits the Function App to connect.

### 3. Configure CORS

Navigate to **Function App → API → CORS** and allow the frontend origins:

```text
http://127.0.0.1:5500
http://localhost:5500
```

### 4. Update the frontend API URL

Replace the local API URL in `script.js` with the deployed endpoint. Copy the actual hostname from the Azure portal.

```javascript
const API_URL = "https://YOUR_FUNCTION_APP_HOSTNAME/api/students";
```

The frontend can now communicate with the Azure-hosted backend over HTTPS.

## 🧪 End-to-End Testing

1. Open the frontend using Live Server.
2. Enter a sample student's name, email and course.
3. Click **Register** and confirm the success message.
4. Verify the record in Azure SQL using SSMS:

```sql
SELECT * FROM Students
ORDER BY StudentID DESC;
```

5. Click **Load Students** and confirm that the database records appear in the webpage table.

## 📸 Project Screenshots

<!-- Add screenshots of the completed project here. Use fictional student records. -->

- Student registration interface
- Azure Function App deployment
- API JSON response
- Azure SQL records in SSMS
- Registered students displayed on the webpage

## 🔐 Security Considerations

- Database credentials are read from environment variables rather than hardcoded in application code.
- Parameterized SQL queries help prevent SQL injection.
- CORS is restricted to the required frontend origins.
- Sensitive local configuration and dependencies are excluded from version control.

Recommended `.gitignore`:

```gitignore
node_modules/
local.settings.json
.env
.env.*
!.env.example
```

**Lab limitations:** This is an educational application, not a production-ready student information system. The API uses anonymous authorization, and CORS is not an authentication mechanism. Use fictional records only. Before production use, add authentication and authorization, least-privilege database access, proper TLS certificate validation, tighter network controls, safe DOM rendering using `textContent` rather than interpolated `innerHTML`, and generic client-facing error messages. Rotate any credentials accidentally committed to GitHub.

## 📚 Key Learning Outcomes

- Provisioning and configuring Azure cloud resources.
- Building and deploying serverless APIs with Azure Functions.
- Integrating frontend applications with cloud databases.
- Understanding HTTP methods and JSON responses.
- Managing application settings and database credentials.
- Configuring CORS and cloud networking.
- Performing end-to-end application testing and troubleshooting.

## 🚀 Future Improvements

- Update and delete student records to support full CRUD.
- Search and filter students by course.
- Display registration dates.
- Add authentication and role-based access.
- Deploy the frontend to Azure Static Web Apps or Azure App Service.
- Implement automated CI/CD using GitHub Actions.
- Add application monitoring and logging.

## 👩🏽‍💻 Author

**Mary Ajayi — Your Techie Teacher**

Cloud & DevOps Engineer | Technical Trainer | Founder, Your Techie Hub

[LinkedIn](https://www.linkedin.com/in/maryajayisam/) · [Your Techie Hub](https://yourtechiehub.com)

---

Built as a hands-on Cloud & DevOps project to demonstrate frontend, serverless API and cloud database integration on Microsoft Azure.
