# Online Shopping Cart System

## 📌 Project Overview

The **Online Shopping Cart System** is a web-based application developed using **Java Servlets, HTML, CSS, and JDBC**.
The system simulates the basic functionality of an e-commerce platform where users can browse products, add them to a cart, and proceed to checkout.

This project demonstrates the implementation of **backend logic using Java Servlets and database connectivity**, along with frontend pages for user interaction.

---

## 🚀 Features

* User-friendly shopping interface
* Add products to cart
* Remove products from cart
* View cart items
* Card verification for payment
* Checkout functionality
* Backend processing using Servlets
* Database connectivity using JDBC

---

## 🛠 Technologies Used

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* Java
* Java Servlets
* JDBC

### Database

* MySQL

### Tools

* Eclipse IDE
* Apache Tomcat Server
* Git & GitHub

---

## 📂 Project Structure

```
OnlineShoppingCartSystem
│
├── src/main/java
│   └── com.demo
│       ├── Card.java
│       ├── CardAuthentication.java
│       ├── CardVerification.java
│       ├── DataAccess.java
│       ├── DatabaseConnect.java
│       └── LimitCheck.java
│
├── src/main/webapp
│   ├── Card.html
│   ├── Payment.html
│   └── WEB-INF
│
└── README.md
```

---

## ⚙️ How to Run the Project

1. Install **Java JDK 21**.
2. Install **Apache Tomcat Server**.
3. Open the project in **Eclipse IDE**.
4. Configure Tomcat Server in Eclipse.
5. Deploy the project on the server.
6. Run the project using:

```
http://localhost:8080/OnlineShoppingCartSystem
```

---

## 💳 Payment Module

The payment module verifies the card details entered by the user.
If the card details are valid, the system redirects the user to the payment confirmation page.

Key components:

* `CardVerification.java`
* `CardAuthentication.java`
* `LimitCheck.java`

---

## 📖 Learning Outcomes

Through this project, the following concepts were implemented and understood:

* Java Servlet Architecture
* HTTP Request and Response Handling
* Session Management
* Database Connectivity using JDBC
* MVC-based web application structure
* Web application deployment using Tomcat

---

## 👩‍💻 Author

**Rajita**

B.Tech Computer Engineering Graduate
Interested in Java Full Stack Development

---

## ⭐ Future Improvements

* User authentication (Login & Signup)
* Product catalog with database integration
* Order history
* Admin dashboard
* Payment gateway integration
