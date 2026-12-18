# E-Commerce Web Application

A full-stack E-Commerce web application built using Angular, Node.js, Express, and SQLite. It provides product browsing, user authentication, shopping cart management, order handling, and administrative functionality.

## Application Screenshots

### Home Page
![Home Page](Screenshots/homePage.png)

### Products Page
![Products Page](Screenshots/porductPage.png)

### Cart Page
![Cart Page](Screenshots/cartPage.png)

### Login Page
![Login Page](Screenshots/loginPage.png)

---

## Features

- User registration and login.
- JWT-based authentication and cookie handling.
- Product listing and product details.
- Shopping cart management.
- User profile and password management.
- Order placement and order history.
- Admin dashboard for managing products, users, and orders.
- Account locking functionality.
- SQLite database with pre-seeded test accounts.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 19, TypeScript |
| Backend | Node.js, Express 5 |
| Database | SQLite |
| ORM | TypeORM |
| Authentication | JWT, bcrypt, Cookies |
| API | REST APIs |
| Other Tools | Git, GitHub, npm |

---

## How to Run

### Production – Single Server

The Angular production build is already copied into `ecommerce-backend/public/`.

1. Open a terminal in the project directory.
2. Run:

```bash
cd ecommerce-backend
npm install
npm start
```

3. Open your browser:

```text
http://localhost:3000
```

### Development – Two Servers

**1. Start the Backend**

```bash
cd ecommerce-backend
npm install
npm start
```

**2. Start the Frontend**

Open another terminal:

```bash
cd ecommerce-frontend
npm install
ng serve
```

Open your browser:

```text
http://localhost:4200
```

---

## Test Credentials

The application includes pre-seeded accounts for testing.

### Admin Account

| Field | Value |
|---|---|
| Email | admin@test.com |
| Password | 123456 |

### Customer Accounts

All customer accounts use the password `123456`.

| ID | Name | Email | Status |
|---|---|---|---|
| 1 | Govind | govind@test.com | Active |
| 2 | Rahul | rahul@test.com | Active |
| 3 | Amit | amit@test.com | Active |
| 4 | Sneha | sneha@test.com | Active |
| 5 | Priya | priya@test.com | Locked |

**Note:** Priya's account is locked by default to demonstrate the account-locking functionality.

---

## Important Notes

- The SQLite database file is included in the repository.
- Admin and customer test accounts are already seeded.
- No separate database setup is required.
- The Angular production build is included in `ecommerce-backend/public/`.
- For production execution, only the backend server needs to be started.

---

## Project Structure

```text
ecommerce-project/
├── Screenshots/
├── ecommerce-backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── entity/
│   │   ├── middleware/
│   │   └── routes/
│   ├── public/
│   ├── ProductImages/
│   └── package.json
│
├── ecommerce-frontend/
│   ├── public/
│   ├── src/
│   │   └── app/
│   │       ├── components/
│   │       ├── guards/
│   │       ├── interceptors/
│   │       ├── pages/
│   │       └── services/
│   └── package.json
│
└── .gitignore
```

---

## Purpose

This project was developed to gain practical experience in full-stack web development, including frontend development, backend REST API implementation, authentication, database operations, and frontend-backend integration.

## Author

**Govind Khedkar**

- GitHub: https://github.com/govind-khedkar
- LinkedIn: https://www.linkedin.com/in/govind-khedkar