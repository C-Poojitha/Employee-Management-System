# Employee Management System (EMS)

A modern Full-Stack Employee Management System built with a **React** (Vite + Bootstrap) frontend, a **Spring Boot** (Java) REST API backend, and a **MySQL** database. This project implements standard CRUD operations to manage employee information efficiently.

---

## 🚀 Features

- **Dashboard / Employee List**: View all registered employees in a structured table format showing Employee ID, First Name, Last Name, and Email Address.
- **Add Employee**: Create new employee records with a validated user form interface.
- **Update Employee**: Edit existing employee details with pre-populated fields.
- **Delete Employee**: Instantly remove employee records from both frontend and backend.
- **Database Persistence**: Automatic schema generation and persistence using Spring Data JPA and Hibernate.
- **CORS Configured**: Seamless frontend-backend connection with CORS enabled (`@CrossOrigin("*")`).

---

## Technologies Used

### Frontend
- React.js
- Axios
- Bootstrap
- HTML
- CSS
- JavaScript

### Backend
- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate

### Database
- MySQL

### Tools
- VS Code
- IntelliJ IDEA / Eclipse
- MySQL Workbench
- Postman
- Git & GitHub

---

## 📸 Screenshots

### 1. Dashboard (List of Employees)
The main landing page displays a list of all employees in a structured table format with actions to Update or Delete, along with an "Add Employee" button.

![Employee List](screenshots/employee_list.png)

### 2. Add Employee Form
A clean, interactive form to register a new employee with fields for First Name, Last Name, and Email Address.

![Add Employee](screenshots/add_employee.png)

### 3. Update Employee Form
An edit interface that pre-populates existing employee data, allowing immediate updates.

![Update Employee](screenshots/update_employee.png)

### 4. Database Storage (MySQL Workbench)
Shows the underlying `employees` table structure inside the `ems` schema, showing persisted employee records matching the UI dashboard.

![MySQL Workbench](screenshots/mysql_database.png)

---

## ⚙️ Configuration & Setup

### Prerequisites
Make sure you have the following installed:
- **Java JDK 17** or higher
- **Node.js** (v18+) & **npm**
- **MySQL Server**

### 1. Database Setup
1. Open your MySQL client (e.g., MySQL Workbench).
2. Create a new database schema named `ems`:
   ```sql
   CREATE DATABASE ems;
   ```
3. The Spring Boot backend is configured with `spring.jpa.hibernate.ddl-auto=update`, which will automatically create the `employees` table once the backend application runs.

### 2. Backend Configuration
1. Open [application.properties](file:///d:/employee-management-system-main/ems-backend/src/main/resources/application.properties).
2. Update the datasource credentials with your local MySQL username and password:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/ems
   spring.datasource.username=YOUR_MYSQL_USERNAME
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   ```
3. Navigate to the `ems-backend` directory and run the Spring Boot application using Maven:
   ```bash
   cd ems-backend
   ./mvnw spring-boot:run
   ```
   *The backend server starts on **`http://localhost:8080`**.*

### 3. Frontend Configuration
1. Navigate to the `ems-frontend` directory:
   ```bash
   cd ems-frontend
   ```
2. Install the required Node modules:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   *The frontend application will be hosted locally (typically at **`http://localhost:5173`** or **`http://localhost:3000`**).*

---

## 🗂️ Project Structure

```text
employee-management-system/
│
├── ems-backend/                  # Spring Boot REST API
│   ├── src/main/java/com/ijse/emsbackend/
│   │   ├── controller/          # REST Controller (EmployeeController.java)
│   │   ├── dto/                 # Data Transfer Objects (EmployeeDto.java)
│   │   ├── entity/              # JPA Entities (Employee.java)
│   │   ├── exception/           # Custom exception handling
│   │   ├── mapper/              # Model mapping utility classes
│   │   ├── repository/          # JPA Repositories (EmployeeRepository.java)
│   │   └── service/             # Business Logic Layer (Interfaces & Impl)
│   ├── src/main/resources/
│   │   └── application.properties # Spring configuration
│   └── pom.xml                  # Maven dependencies
│
├── ems-frontend/                 # React Web Application
│   ├── src/
│   │   ├── components/          # Reusable UI Components
│   │   ├── services/            # Axios API client integrations (EmployeeService.js)
│   │   ├── App.jsx              # Main App entrypoint & routing
│   │   └── main.jsx             # React DOM renderer
│   ├── package.json             # NPM dependencies & scripts
│   └── vite.config.js           # Vite server configuration
│
└── screenshots/                  # Screenshot images for documentation
```

---

## 🔌 API Endpoints Reference

The backend exposes the following REST endpoints under `http://localhost:8080/api/employees`:

| Method | Endpoint | Description | Request Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| **POST** | `/api/employees` | Create a new employee | `EmployeeDto` (JSON) | `EmployeeDto` (Saved, Status 201) |
| **GET** | `/api/employees/{id}` | Get employee by ID | None | `EmployeeDto` (Status 200) |
| **GET** | `/api/employees` | Get all employees | None | `List<EmployeeDto>` (Status 200) |
| **PUT** | `/api/employees/{id}` | Update employee by ID | `EmployeeDto` (JSON) | `EmployeeDto` (Updated, Status 200) |
| **DELETE** | `/api/employees/{id}` | Delete employee by ID | None | String message (Status 200) |

---

## Future Improvements

- Employee Search
- Pagination
- Login Authentication
- Role-Based Access
- Form Validation
- Docker Deployment
