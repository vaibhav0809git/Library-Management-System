# Library Management System

A web-based library management application built with Java Servlets, JSP, and Hibernate, backed by MySQL and deployed on Apache Tomcat.

## Features

- Add, view, update, and delete books
- Track title, author, ISBN, and number of copies
- Server-side rendering with JSP and JSTL
- Database access through Hibernate ORM

## Tech Stack

- **Java Servlet**: request handling and controllers
- **JSP + JSTL**: views
- **Hibernate ORM**: database mapping and queries
- **MySQL 8**: database
- **Apache Tomcat**: application server
- **Maven**: build and WAR packaging

## Prerequisites

- JDK 17 or later
- Apache Maven 3.8 or later
- MySQL 8.0 or later
- Apache Tomcat 10.1 or later (match this to the Servlet API version in your `pom.xml`)

## Project Structure

```
library/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/app/
    │   │   ├── controller/   # Servlets
    │   │   ├── dao/          # Database access
    │   │   ├── model/        # Hibernate entities
    │   │   └── util/         # Hibernate SessionFactory helper
    │   ├── resources/
    │   │   └── hibernate.cfg.xml
    │   └── webapp/
    │       ├── WEB-INF/
    │       │   └── web.xml
    │       └── jsp/
```

## Database Setup

1. Create the database and table:

   ```sql
   CREATE DATABASE library_db;
   USE library_db;

   CREATE TABLE books (
     id     INT AUTO_INCREMENT PRIMARY KEY,
     title  VARCHAR(255) NOT NULL,
     author VARCHAR(255) NOT NULL,
     isbn   VARCHAR(50),
     copies INT NOT NULL DEFAULT 1
   );
   ```

2. Update the database credentials in `hibernate.cfg.xml` (see below).

## Hibernate Configuration

Save this as `src/main/resources/hibernate.cfg.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-configuration PUBLIC
  "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
  "http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
  <session-factory>
    <property name="hibernate.connection.driver_class">com.mysql.cj.jdbc.Driver</property>
    <property name="hibernate.connection.url">jdbc:mysql://localhost:3306/library_db</property>
    <property name="hibernate.connection.username">root</property>
    <property name="hibernate.connection.password">your_password</property>
    <property name="hibernate.dialect">org.hibernate.dialect.MySQL8Dialect</property>
    <property name="hibernate.show_sql">true</property>
    <mapping class="com.app.model.Book"/>
  </session-factory>
</hibernate-configuration>
```

> **Security note:** Don't commit real database passwords to GitHub. Use a local-only config file or environment variables, and add the file to `.gitignore`.

## Entity

`src/main/java/com/app/model/Book.java`:

```java
package com.app.model;

import jakarta.persistence.*;

@Entity
@Table(name = "books")
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String title;
    private String author;
    private String isbn;
    private int copies;

    // Add a no-argument constructor (required by Hibernate)
    // Add getters and setters for all fields
}
```

## Build and Run

1. Build the WAR file:

   ```bash
   mvn clean package
   ```

   This creates `target/library.war`.

2. Deploy the WAR to Tomcat:

   - Copy `target/library.war` into Tomcat's `webapps/` folder, or
   - Upload it through the Tomcat Manager app.

3. Start Tomcat, then open:

   ```
   http://localhost:8080/library/
   ```

## Troubleshooting

- **`Communications link failure`:** Make sure MySQL is running on port 3306 and the database name is correct.
- **`Access denied for user`:** Check the username and password in `hibernate.cfg.xml`.
- **404 error:** The context path comes from the WAR file name, so `library.war` maps to `/library/`.
- **`ClassNotFoundException` for `jakarta.*` or `javax.*`:** Your Tomcat version doesn't match your dependencies. Tomcat 10 and later use `jakarta.*`, while Tomcat 9 and earlier use `javax.*`.


## Author

**Vaibhav**
- GitHub: [@vaibhav0809git](https://github.com/vaibhav0809git)
