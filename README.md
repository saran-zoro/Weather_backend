# 🌦 Weather Data Assessment Application

A full-stack Weather Data Assessment application built using modern development practices.  
This project fetches, stores, and manages weather data using REST APIs and database integration.

---

## 📌 Project Overview

The Weather Data Assessment system allows users to:
- Store weather information in database
- Retrieve stored weather records
- Perform data validation and error handling
- Use clean layered architecture (Controller → Service → Repository)
This project demonstrates backend development, API design, and database integration skills.
---
## 🛠 Tech Stack
### 🔹 Backend
- Java
- Spring Boot
- Spring Data JPA
- Maven
### 🔹 Database
 oracle sql
### 🔹 Tools
- Git & GitHub
- Postman
- VS Code / IntelliJ
## 📂 Project Structure

```
src/main/java/com/weatherapp
│
├── controller      → Handles REST APIs
├── service         → Business logic
├── repository      → Database layer
├── entity          → Database models
├── dto             → Data transfer objects
├── config          → Configuration files
└── WeatherApplication.java
```
## 🚀 Features

✅ RESTful API implementation  
✅ Clean layered architecture  
✅ Database integration  
✅ Exception handling  
✅ Input validation  
✅ Scalable structure  
✅ Production-ready project setup  

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/weather | Get all weather records |
| GET    | /api/weather/{id} | Get weather by ID |
| POST   | /api/weather | Save new weather data |
| PUT    | /api/weather/{id} | Update weather record |
| DELETE | /api/weather/{id} | Delete weather record |

---

## ⚙️ Setup & Installation

###  Clone Repository

```bash
git clone https://github.com/your-username/weather-data-assessment.git
```

###  Configure Database

Update `application.properties`:

For MySQL:
```
spring.datasource.url=jdbc:mysql://localhost:3306/weatherdb
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
```
###  Run Backend

```bash
mvn spring-boot:run
```
## 🏗 Architecture Pattern

This project follows:

Controller → Service → Repository Pattern

Benefits:
- Separation of concerns
- Clean code structure
- Easy to maintain
- Easy to scale

---

## 📈 Future Enhancements

- JWT Authentication
- Role-based access control
- External weather API integration
- Docker deployment
- CI/CD pipeline

