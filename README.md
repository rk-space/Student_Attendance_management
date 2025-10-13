# Student Attendance Management System

A **Java-based REST API** to manage student attendance, built with Spring Boot and Maven.  
This service provides endpoints to record, view, update, and delete student attendance data.

You can view a running deployment at: [student-attendance-management-three.vercel.app](https://student-attendance-management-three.vercel.app)  

---

## Features

- Create, read, update, delete attendance records  
- Manage students (register, modify details)  
- Fetch attendance for a student, by date or class  
- Bulk attendance operations (mark for class)  
- API-level validations and error handling  
- Clean JSON responses, standardized status codes  

---

## 🛠️ Build & Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/rk-space/Student_Attendance_management.git
cd Student_Attendance_management
```

### 2. Configure the database

Open the file ```src/main/resources/application.properties``` (or ```.yml```) and update it with your database credentials:

``` bash
spring.datasource.url=jdbc:mysql://localhost:3306/attendance_db
spring.datasource.username=your_db_user
spring.datasource.password=your_db_password

spring.jpa.hibernate.ddl-auto=update
server.port=8080
```

### 3. Build the project

Use Maven to clean and build the project:

```bash
mvn clean install
```

### 4. Run the application

Start the Spring Boot application:

```bash
mvn spring-boot:run
```
The API will be available at:http://localhost:8080 (unless you configured a different port)



