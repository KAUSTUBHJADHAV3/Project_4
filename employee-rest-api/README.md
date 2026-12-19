# Employee REST API

A backend-only Employee CRUD REST API built with Java, Spring Boot, Spring Data JPA, Hibernate and MySQL. Use Postman to test the endpoints.

## Requirements
- JDK 21 or later
- Maven
- MySQL Server
- Postman

## Configure MySQL
Open `src/main/resources/application.properties` and update:
- `spring.datasource.username`
- `spring.datasource.password`

The application uses database `employee_rest_db` and attempts to create it if it does not exist.

## Run
From the project folder:

```bash
mvn spring-boot:run
```

Base URL: `http://localhost:8080`

## Postman endpoints

| Method | URL | Description |
|---|---|---|
| POST | `/api/employees` | Create employee |
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/1` | Get employee by ID |
| PUT | `/api/employees/1` | Update employee |
| DELETE | `/api/employees/1` | Delete employee |

### POST /api/employees (Body → raw → JSON)

```json
{
  "name": "Rahul Patil",
  "email": "rahul@example.com",
  "department": "IT",
  "salary": 35000
}
```

For PUT, send the same JSON structure with the changed values. The ID is supplied in the URL.

## Notes
- This project intentionally has no frontend, Node.js, JWT or Spring Security.
- Duplicate employee email addresses are rejected.
- Bean Validation checks required fields and email format.
