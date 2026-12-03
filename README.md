# Student Management System

A RESTful backend built with **Spring Boot** for the *Enterprise Java* lab (package `com.example.ucs067.studentmanagement`). It manages **students** and the **courses** they are enrolled in, stores data in **MySQL** through **Spring Data JPA**, validates input, and protects the API with **HTTP Basic authentication**.

**Author:** Ujjawal Sharma, B.Tech Information Technology, IIIT Sonepat

---

## Table of Contents

1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Prerequisites](#prerequisites)
5. [Setup and Running](#setup-and-running)
6. [Configuration](#configuration)
7. [Authentication](#authentication)
8. [API Reference](#api-reference)
9. [Example Requests](#example-requests)
10. [Validation and Error Handling](#validation-and-error-handling)
11. [Data Model](#data-model)
12. [Lab Experiments Covered](#lab-experiments-covered)
13. [Testing](#testing)
14. [Known Limitations](#known-limitations)

---

## Features

- Full CRUD for students (create, read, update, delete)
- One-to-many relationship: one student can have many courses
- Derived query methods: search by exact name, partial name, and email
- Pagination and sorting for student listings
- Bean Validation on incoming student data, with centralized JSON error responses
- HTTP Basic authentication on every endpoint except `GET /hello`
- Persistence in MySQL; Hibernate creates and updates the tables automatically

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4.2.0 (Spring Web MVC) |
| Persistence | Spring Data JPA (Hibernate) |
| Database | MySQL (via MySQL Connector/J) |
| Validation | Spring Boot Starter Validation (Jakarta Bean Validation) |
| Security | Spring Security (HTTP Basic) |
| Build tool | Maven (Maven Wrapper included) |

## Project Structure

```
student-management
├── pom.xml
├── mvnw / mvnw.cmd                      # Maven Wrapper
└── src
    ├── main
    │   ├── java/com/example/ucs067/studentmanagement
    │   │   ├── StudentManagementApplication.java   # Entry point
    │   │   ├── Student.java                        # JPA entity (table: students)
    │   │   ├── Course.java                         # JPA entity (many-to-one to Student)
    │   │   ├── config
    │   │   │   └── SecurityConfig.java             # HTTP Basic, public /hello
    │   │   ├── controller
    │   │   │   └── HelloController.java            # All REST endpoints
    │   │   ├── exception
    │   │   │   └── GlobalExceptionHandler.java     # Validation errors -> 400 JSON
    │   │   └── repository
    │   │       ├── StudentRepository.java          # Derived queries, paging, sorting
    │   │       └── CourseRepository.java
    │   └── resources
    │       └── application.properties
    └── test
        └── java/com/example/ucs067/studentmanagement
            └── StudentManagementApplicationTests.java
```

## Prerequisites

- **JDK 17** or newer
- **MySQL 8.x** running on `localhost:3306`
- An IDE such as IntelliJ IDEA (optional; the Maven Wrapper works from the command line)

## Setup and Running

1. **Clone the repository**

   ```bash
   git clone https://github.com/ujjawals2007-master/student-management.git
   cd student-management
   ```

2. **Create the database**

   ```sql
   CREATE DATABASE studentdb;
   ```

   Use a **fresh, empty** database. Hibernate then creates `students.id` as `AUTO_INCREMENT`. If you reuse a database created during Experiment 4 (before IDs were generated), `students.id` is not auto-increment and inserts will fail; apply the one-time correction from Experiment 8 or drop and recreate the database.

3. **Set your MySQL credentials** (see [Configuration](#configuration)). Do not commit real passwords to the repository.

4. **Run the application**

   ```bash
   # Linux / macOS
   ./mvnw spring-boot:run

   # Windows
   mvnw.cmd spring-boot:run
   ```

   The API starts on **http://localhost:8081**. On first start Hibernate creates the `students` and `course` tables.

## Configuration

Settings live in `src/main/resources/application.properties`:

| Property | Purpose |
|---|---|
| `server.port` | HTTP port (`8081`) |
| `spring.datasource.url` | JDBC URL (`jdbc:mysql://localhost:3306/studentdb`) |
| `spring.datasource.username` / `password` | MySQL login |
| `spring.jpa.hibernate.ddl-auto` | `update`: creates and alters tables automatically |
| `spring.jpa.show-sql` | Prints generated SQL to the console |
| `spring.security.user.name` / `password` | Login for HTTP Basic authentication |

The MySQL password is intentionally left empty in the repository. Set it with an environment variable before running the application **or the tests** (Spring Boot lets environment variables override any property):

```bash
# Linux / macOS
export SPRING_DATASOURCE_PASSWORD='your-mysql-password'
```

```bat
:: Windows CMD (same window that runs mvnw)
set SPRING_DATASOURCE_PASSWORD=your-mysql-password
```

```powershell
# Windows PowerShell
$env:SPRING_DATASOURCE_PASSWORD = "your-mysql-password"
```

In IntelliJ IDEA, add `SPRING_DATASOURCE_PASSWORD=your-mysql-password` under Run > Edit Configurations > Environment variables, for both the application and the test configuration.

If your MySQL `root` user has no password, nothing needs to be set. The API login (`spring.security.user.name` and `spring.security.user.password`) can be overridden the same way with `SPRING_SECURITY_USER_NAME` and `SPRING_SECURITY_USER_PASSWORD`.

## Authentication

The API uses **HTTP Basic authentication** (`SecurityConfig`):

- `GET /hello` is public.
- Every other endpoint requires the username and password configured in `spring.security.user.*`.
- CSRF protection is disabled so that stateless clients such as `curl` can send POST, PUT and DELETE requests.

Without credentials, protected endpoints return `401 Unauthorized`. In `curl`, pass credentials with `-u <username>:<password>`.

## API Reference

### General

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/hello` | Health-check message | Public |
| GET | `/student` | Returns a hard-coded sample student (demo endpoint) | Required |

### Students

| Method | Endpoint | Description |
|---|---|---|
| GET | `/students` | List all students (each with its courses) |
| GET | `/students/{id}` | Get one student; `404` if not found |
| POST | `/students` | Create a student (validated) |
| PUT | `/students/{id}` | Update name and email (validated); `404` if not found |
| DELETE | `/students/{id}` | Delete a student and their courses; `404` if not found |
| GET | `/students/search/name/{name}` | Exact name match |
| GET | `/students/search/name/contains/{keyword}` | Name contains keyword |
| GET | `/students/search/email/{email}` | Email match |
| GET | `/students/page?page=0&size=5` | Paginated list (also accepts `sort=`) |
| GET | `/students/sort/name` | All students sorted by name |

### Courses

| Method | Endpoint | Description |
|---|---|---|
| GET | `/courses` | List all courses |
| POST | `/students/{studentId}/courses` | Create a course and attach it to a student; `404` if the student does not exist |

## Example Requests

Replace `<user>:<pass>` with your configured API credentials.

```bash
# Public health check
curl http://localhost:8081/hello

# Create a student (the id is generated by the database; do not send one)
curl -u <user>:<pass> -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul","email":"rahul@example.com"}'

# List students
curl -u <user>:<pass> http://localhost:8081/students

# Add a course to student 1
curl -u <user>:<pass> -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d '{"courseName":"Enterprise Java","credits":4}'

# Update student 1
curl -u <user>:<pass> -X PUT http://localhost:8081/students/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul Verma","email":"rahul.verma@example.com"}'

# Paginated and sorted views
curl -u <user>:<pass> "http://localhost:8081/students/page?page=0&size=2"
curl -u <user>:<pass> http://localhost:8081/students/sort/name

# Delete student 1
curl -u <user>:<pass> -X DELETE http://localhost:8081/students/1
```

On Windows CMD, escape the inner quotes of the JSON body (`\"`) or use a tool such as Postman.

## Validation and Error Handling

`Student` fields are validated whenever a request body is annotated with `@Valid` (POST and PUT on `/students`):

| Field | Rule | Message |
|---|---|---|
| `name` | Must not be blank | `Student name is required` |
| `email` | Must not be blank | `Student email is required` |
| `email` | Must be a valid address | `Please provide a valid email address` |

`GlobalExceptionHandler` (`@RestControllerAdvice`) turns validation failures into a `400 Bad Request` whose body maps each field to its message:

```json
{
  "name": "Student name is required",
  "email": "Please provide a valid email address"
}
```

Unknown ids on lookup, update, delete, and course creation return `404 Not Found`.

## Data Model

```
students (Student)                 course (Course)
------------------                 -------------------------
id (PK, auto-increment)  1 ──── *  id (PK, auto-increment)
name                               course_name
email                              credits
                                   student_id (FK -> students.id)
```

- `Student` holds the `@OneToMany(mappedBy = "student", cascade = ALL, orphanRemoval = true)` side.
- `Course` owns the relationship through `@ManyToOne` and stores the foreign key.
- `@JsonManagedReference` on `Student.courses` and `@JsonBackReference` on `Course.student` prevent infinite JSON recursion. As a result, `/courses` lists courses without their owning student, while `/students` includes each student's courses.

## Lab Experiments Covered

| Experiment | Topic | Where it lives in the code |
|---|---|---|
| 1 | Client-Server Dependencies and Spring Boot project setup | Maven project configuration and dependencies in `pom.xml`; `StudentManagementApplication` as the Spring Boot entry point; `HelloController` and the `GET /hello` endpoint; Spring Web and Spring Boot DevTools dependencies |
| 2 | Student class and basic REST API endpoints | `Student.java`, `GET /student`, and `GET /students` in `HelloController`; the original hard-coded student list was later replaced with MySQL-backed retrieval through `StudentRepository`, and student IDs are now database-generated |
| 3 | REST CRUD with JSON request bodies (initially an in-memory list) | Endpoints in `HelloController`; the list was replaced by the database in Experiment 4 |
| 4 | MySQL connection, JPA entity, `JpaRepository` | `Student`, `StudentRepository`, `application.properties` |
| 5 | Derived queries, pagination, sorting | `StudentRepository`, `/students/search/*`, `/students/page`, `/students/sort/name` |
| 6 | One-to-many relationship, Student and Course | `Course`, `CourseRepository`, `Student.courses`, `/courses`, `/students/{id}/courses` |
| 7 | Input validation and centralized exception handling | `@Valid`, constraint annotations on `Student`, `GlobalExceptionHandler` |
| 8 | REST API testing with cURL and automated tests; database-generated student IDs | `@GeneratedValue` on `Student.id`, constructors without an id, `StudentManagementApplicationTests` (JUnit + MockMvc) |
| 9 | Basic authentication with Spring Security | `spring-boot-starter-security`, `SecurityConfig`, `spring.security.user.*` |

## Testing

```bash
./mvnw test
```

`StudentManagementApplicationTests` is a full `@SpringBootTest` with `MockMvc` and contains three tests: the application context loads, `GET /hello` returns `Hello, Spring Boot!`, and an invalid student POST returns `400` with the expected field messages. Because Spring Security protects `/students`, the third test sends the configured admin credentials in an `Authorization: Basic` header. Because it boots the full application, **MySQL must be running and `studentdb` must exist** for the tests to pass.

## Known Limitations

- All endpoints live in a single controller (`HelloController`), as in the lab instructions; there is no service layer.
- Authentication uses a single in-memory user, with no roles, tokens, or user table.
- `POST /students/{studentId}/courses` does not validate the course body (for example, negative credits are accepted).
- Search endpoints take values in the URL path, so special characters in names or emails should be URL-encoded.
