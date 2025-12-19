# Expense Intelligence Platform — Backend API

A backend REST API platform built using Java Spring Boot and PostgreSQL to help users log expenses, categorize spending, set monthly budgets, and view analytics insights. Includes secure authentication using JWT tokens, protected routes, CRUD operations, filtering, and database-driven business logic. 

This project demonstrates backend engineering, relational schema design, REST API development, and secure authentication workflows — aligned with modern backend development practices.

## 🚀 Features  
- User registration and login  
- JWT authentication for secure API access  
- Add, view, update, delete expenses  
- Filter expenses by date and category  
- Monthly budgeting  
- Spending analytics (planned)  
- PostgreSQL relational database  

## 🧰 Tech Stack  
- Java  
- Spring Boot  
- Spring Security  
- PostgreSQL  
- REST APIs  
- JWT Authentication  

## 📂 Database Structure (Planned)
### Users Table  
- id  
- name  
- email  
- password (hashed)  
- role  

### Expenses Table  
- id  
- user_id  
- amount  
- category  
- date  
- note  

### Budgets Table  
- id  
- user_id  
- monthly_limit  

## 📌 API Endpoints (Planned)
### Auth  
- POST `/auth/register`  
- POST `/auth/login`  

### Expenses  
- POST `/expenses`  
- GET `/expenses`  
- PUT `/expenses/{id}`  
- DELETE `/expenses/{id}`  

### Budget  
- POST `/budget`  
- GET `/budget`  

### Analytics (Planned)  
- GET `/analytics/monthly`  
- GET `/analytics/category`  

## 📌 Setup (Planned)
1. Clone repository  
2. Configure PostgreSQL connection  
3. Run Spring Boot application  
4. Access API via Postman or frontend client  

## 📈 Project Status  
Work in progress – core backend setup under development.  

## 🧠 Future Enhancements  
- Role-based access control  
- Expense forecasting model  
- Dashboard metrics  
- Cloud deployment  
- Logging and monitoring  

---

Feel free to explore, contribute, or fork this repository for further development.
