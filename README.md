# StayNJoy – Backend

### Online Accommodation Portal | Java | Spring Boot | MySQL

StayNJoy is an online accommodation portal designed to connect property owners with people searching for rental accommodations such as rooms, PGs, hostels, and other rental properties.

This repository contains the backend application developed using Java and Spring Boot. It provides REST APIs and backend functionality to support the StayNJoy platform.

## 🚀 Technologies Used

| Technology | Purpose |
|---|---|
| Java 21 | Programming Language |
| Spring Boot 3.2.0 | Backend Framework |
| Spring Data JPA | Database Operations |
| Hibernate | ORM |
| MySQL | Relational Database |
| Spring Security | Application Security |
| JWT | Authentication |
| Maven | Build Management |
| Lombok | Boilerplate Code Reduction |
| ModelMapper | Object Mapping |
| Springdoc OpenAPI | API Documentation |

## ✨ Key Features

- User authentication and authorization.
- JWT-based authentication.
- Role-based access control.
- RESTful API development.
- Database integration using Spring Data JPA and Hibernate.
- Backend functionality for accommodation-related operations.

## 📁 Project Structure

```text
BackEnd-Java/
│
├── .mvn/
│   └── wrapper/
│
├── Back-End/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   │
│   └── test/
│
├── .gitignore
├── Dockerfile
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## ⚙️ Prerequisites

Before running the application, ensure you have installed:

- Java JDK 21
- MySQL Server
- Git

The project includes Maven Wrapper, so a separate Maven installation is not required.

## 🛠️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/StayNJoy-An-Online-Accommodation-Portal/BackEnd-Java.git
```

### 2. Navigate to the Project Directory

```bash
cd BackEnd-Java
```

### 3. Configure the Database

- Start your MySQL server.
- Create the required database.
- Configure the database connection and other required application properties.
- Provide the required environment variables and application secrets.

**Note:** Use your local configuration for database credentials and JWT secrets. Never commit sensitive credentials to GitHub.

### 4. Run the Application

**Windows – Command Prompt:**

```bash
mvnw.cmd spring-boot:run
```

**Windows – PowerShell:**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

### 5. Build the Project

**Windows:**

```bash
.\mvnw.cmd clean package
```

**Linux / macOS:**

```bash
./mvnw clean package
```

## 📖 API Documentation

The project includes Springdoc OpenAPI integration.

After successfully starting the application, try accessing:

```text
http://localhost:8080/swagger-ui/index.html
```

The Swagger UI URL and availability depend on the application's configuration.

## 🔐 Security

- Spring Security for application security.
- JWT-based authentication.
- Role-based authorization.
- Keep credentials and secret keys outside the public repository.

## 👨‍💻 Developer

**Ayush Pinjarkar**

- GitHub: [Ayushp07](https://github.com/Ayushp07)
- Project Organization: [StayNJoy](https://github.com/StayNJoy-An-Online-Accommodation-Portal)

---

⭐ If you find this project interesting, feel free to explore the repository!
