# 📚 BookStore Management System

A modern full-stack Spring Boot web application designed to manage bookstore operations efficiently using CRUD functionality and MVC architecture.

This application allows users to add, update, delete, and manage books seamlessly with a responsive and user-friendly interface.

---

# 🚀 Project Highlights

✅ Full CRUD Operations  
✅ MVC Architecture Implementation  
✅ Dynamic Web Pages using Thymeleaf  
✅ MySQL Database Integration  
✅ Clean UI with Bootstrap  
✅ Responsive Design  
✅ Embedded Tomcat Server  
✅ Scalable Backend Structure

---

# 🛠️ Tech Stack

| Technology | Description |
|---|---|
| Java | Core Programming Language |
| Spring Boot | Backend Framework |
| Spring MVC | MVC Architecture |
| Thymeleaf | Server-Side Rendering |
| MySQL | Relational Database |
| Hibernate / JPA | ORM Framework |
| Bootstrap | Frontend Styling |
| Maven | Dependency Management |

---

# 📂 Project Architecture

```bash
bookstore-management
│
├── src/main/java
│   ├── controller
│   ├── service
│   ├── repository
│   ├── entity
│   └── BookStoreApplication.java
│
├── src/main/resources
│   ├── templates
│   ├── static/images
│   └── application.properties
│
├── pom.xml
└── README.md
```

---

# ⚙️ Application Configuration

Update the `application.properties` file:

```properties
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/bookstore
spring.datasource.username=root
spring.datasource.password=yourpassword

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

# 🔥 Core Features

## 📖 Book Management
- Add New Books
- Edit Existing Books
- Delete Books
- View Available Books

## ❤️ My Book Collection
- Save favorite books
- Manage personal reading list

## 💾 Database Integration
- Persistent data storage using MySQL
- Automatic table updates using Hibernate

---

# ▶️ How to Run the Project

## 1️⃣ Clone Repository

```bash
git clone https://github.com/abirami333/bookstore-project.git
```

---

## 2️⃣ Open Project

Import the project into:

- IntelliJ IDEA
- Eclipse STS
- VS Code

---

## 3️⃣ Configure Database

Create a MySQL database:

```sql
CREATE DATABASE bookstore;
```

Update database credentials inside:

```bash
application.properties
```

---

## 4️⃣ Run Application

Using Maven:

```bash
mvn spring-boot:run
```

OR run:

```bash
BookStoreApplication.java
```

---

# 🌐 Application Access

Open browser and visit:

```bash
http://localhost:8081
```

---

# 📸 Application Screenshots

## 🏠 Home Page

![Home Page](src/main/resources/static/images/home.png)

---

## 📚 Book List Page

![Book List](src/main/resources/static/images/booklist.png)

---

## ➕ Add Book Page

![Add Book](src/main/resources/static/images/addbook.png)

---

# 🧠 Concepts Used

- Spring Boot Auto Configuration
- Dependency Injection
- MVC Design Pattern
- ORM with Hibernate
- Thymeleaf Template Engine
- RESTful Principles
- Layered Architecture

---

# 🔒 Future Enhancements

- JWT Authentication
- Role-Based Authorization
- REST API Development
- Docker Containerization
- Cloud Deployment
- Search & Filter Functionality
- Pagination
- Admin Dashboard

---

# 👨‍💻 Developer

## ABIRAMI

Passionate Java Full Stack Developer focused on building scalable and clean web applications using Spring Boot.

---

# 📌 Conclusion

The BookStore Management System demonstrates real-world full-stack development practices using Java Spring Boot and MySQL. This project showcases backend development, database integration, MVC architecture, and responsive frontend design in a structured and maintainable way.

---

# ⭐ Support

If you like this project, give it a ⭐ on GitHub.