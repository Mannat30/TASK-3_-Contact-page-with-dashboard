# Contact Management Dashboard

## Overview

This project is a Java Full Stack Contact Management System built using Spring Boot, MySQL, HTML, CSS, and JavaScript.

Users can submit contact information through a contact form, and administrators can view all submitted contacts in a dashboard table.

---

## Features

* Submit contact information
* Store contact details in MySQL database
* REST API for retrieving contacts
* View all contacts in a dashboard
* Responsive table layout
* Spring Boot backend
* MySQL database integration
* Thymeleaf frontend rendering

---

## Technologies Used

### Backend

* Java 17
* Spring Boot 3
* Spring Data JPA
* Hibernate
* MySQL

### Frontend

* HTML5
* CSS3
* JavaScript
* Thymeleaf

### Tools

* IntelliJ IDEA
* Maven
* Git & GitHub
* MySQL Workbench

---

## Project Structure

```text
src
├── main
│   ├── java
│   │   └── form.page
│   │       ├── controller
│   │       ├── dto
│   │       ├── entity
│   │       ├── repository
│   │       ├── service
│   │       └── PageApplication.java
│   │
│   └── resources
│       ├── templates
│       ├── application.yaml
│       └── static
```

---

## API Endpoints

### Create Contact

```http
POST /api/contact
```

### Get All Contacts

```http
GET /api/contacts
```

### Get Contact By ID

```http
GET /api/contact/{id}
```

### Update Contact

```http
PUT /api/contact/{id}
```

### Delete Contact

```http
DELETE /api/contact/{id}
```

---

## Database Configuration

Configure MySQL credentials in:

```yaml
src/main/resources/application.yaml
```

Example:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mannat
    username: root
    password: your_password

  jpa:
    hibernate:
      ddl-auto: update
```

---

## Running the Project

### Clone Repository

```bash
git clone https://github.com/your-username/java-fullstack-contact-form.git
```

### Navigate to Project

```bash
cd java-fullstack-contact-form/page
```

### Run Application

```bash
./mvnw spring-boot:run
```

Application will start at:

```text
http://localhost:8081
```

---

## Dashboard

Dashboard URL:

```text
http://localhost:8081/dashboard
```

Displays all contacts stored in the database in a tabular format.

---

## Author

Mannat Sharma

Java Full Stack Developer
