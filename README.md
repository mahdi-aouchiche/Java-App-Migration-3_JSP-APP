# Java App Migration: Part 3 - JSP APP

> Author: Mahdi Aouchiche (<https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP>)

## Overview

This Java App Migration Part 3:

Outlines the refactoring of the Employee Management System from a Servlet-only web application into a cleaner **Model-View-Controller (MVC)** structure by introducing **JavaServer Pages (JSP)** to separate presentation logic from HTTP request handling.

The Java Web Application allows an administrator to manage employees and departments in a company through browser-based forms and dynamic tables backed by **Java Servlets, JDBC, and MySQL**.

> Note: Login info to run the app: `username = Admin`, `password = 123`

---

### Architectural Overview: Separating Views with JSP

In Part 2, HTML pages were generated directly inside Java Servlets using `PrintWriter.println()`. Part 3 eliminates embedded HTML strings from Java classes by moving all UI templates into dedicated `.jsp` files:

| Feature | Old Architecture (Part 2: Servlets Only) | New Architecture (Part 3: Servlets + JSP) |
|:---|:---|:---|
| **View Rendering** | HTML markup hardcoded inside Java Servlets using `PrintWriter`. | Dedicated **JavaServer Pages (`.jsp`)** stored under `src/main/webapp/`. |
| **Controller Role** | Servlets handled business logic, JDBC calls, and HTML generation together. | Servlets (`@WebServlet`) act strictly as controllers, preparing data and forwarding requests. |
| **Data Transfer** | Variables concatenated directly into HTML output strings. | Data attached to the request via `request.setAttribute()` and rendered in JSP using scriptlets (`<% ... %>`) and expressions (`<%= ... %>`). |
| **Navigation Flow** | Direct `PrintWriter` responses or basic URL redirects. | Server-side forwarding via `RequestDispatcher.forward(request, response)` alongside `HttpSession` authentication. |
| **Database Layer** | Raw JDBC with `PreparedStatement` and MySQL. | Reuses the modular JDBC DAO layer with MySQL. |

---

### Key Modification Steps

#### A. Extracting HTML into JSP Views
* **UI Decoupling**: Removed `PrintWriter` HTML generation from every Servlet and created dedicated `.jsp` pages for login, menu navigation, employee/department forms, and analytical reports.
* **Dynamic Rendering**: Used JSP expressions and scriptlets to iterate over employee and department collections passed from the Servlet layer.

#### B. Refactoring Servlets into Request Controllers
* **Request Forwarding**: Updated `doGet()` and `doPost()` methods to store query results, status banners, and error messages in `HttpServletRequest` attributes before dispatching to the target `.jsp` view.
* **Session Protection**: Maintained `HttpSession` validation across protected pages and clean session invalidation on logout.

---

### Setup & Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP.git
   ```

2. **Configure MySQL Database:**
   Ensure MySQL is running locally on port `3306` and execute the SQL schema setup script to create the database and tables. Update your MySQL username and password in the JDBC connection utility class if needed.

3. **Deploy and Run on Apache Tomcat:**
   Import the project into Eclipse or IntelliJ as a Maven Web Project, deploy it onto an **Apache Tomcat** server, and open:
   ```text
   http://localhost:8080/Java-App-Migration-3_JSP-APP/
   ```
   Sign in using `username = Admin` and `password = 123`.

---

### Migration Series Roadmap
* **Part 1:** [JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) (Console / JDBC)
* **Part 2:** [Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP) (Java Servlets)
* **Part 3:** [JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP) (JavaServer Pages)
* **Part 4:** [Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP) (Hibernate ORM)
* **Part 5:** [Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP) (Spring IoC XML)
* **Part 6:** [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) (Spring Annotations)
* **Part 7:** [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) (Spring MVC)
* **Part 8:** [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) (Spring Boot 3 / OAuth 2.0)

---

### Java App Migration Series (Complete Roadmap)

Follow the step-by-step evolution of this Employee Management System from a standalone console application to a modern, OAuth 2.0-secured Spring Boot application:

| Part | Repository | Core Architecture & Tech Stack |
|:---|:---|:---|
| **Part 1** | [JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) | Console application using Core Java, raw JDBC, SQL, and MySQL. |
| **Part 2** | [Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP) | Web application introducing a browser UI with Java Servlets and JDBC. |
| **Part 3** | **[JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP)** | **Separating presentation views from Servlet controllers using JavaServer Pages (JSP).** |
| **Part 4** | [Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP) | Replacing raw SQL with Hibernate ORM, HQL, many-to-many mapping, and 2nd-level caching. |
| **Part 5** | [Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP) | Introducing Spring IoC and Dependency Injection via XML configuration (`applicationContext.xml`). |
| **Part 6** | [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) | Migrating Spring IoC from XML to Java annotations (`@Configuration`, `@Bean`, `@Service`, `@Repository`). |
| **Part 7** | [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) | Refactoring Servlets into `@Controller` classes with `DispatcherServlet`, JSTL, and Expression Language (EL). |
| **Part 8** | [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) | Migrating to Spring Boot 3 with embedded Tomcat, JPA `EntityManager`, and Spring Security OAuth 2.0 (GitHub, Facebook, Google). |
