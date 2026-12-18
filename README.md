# E-Commerce Web Application

A full-stack e-commerce web application built with Angular, Node.js, Express, and SQLite. The application provides a shopping experience with user authentication, product browsing, cart management, order handling, and administrative functionality.

## Screenshots

### Home Page
![Home Page](Screenshots/homePage.png)

### Product Page
![Product Page](Screenshots/porductPage.png)

### Cart Page
![Cart Page](Screenshots/cartPage.png)

### Login Page
![Login Page](Screenshots/loginPage.png)

## Features

- User registration and login.
- JWT-based authentication.
- Product browsing and product details.
- Shopping cart management.
- User profile and password management.
- Order placement and order history.
- Admin functionality for managing products, users, and orders.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 19, TypeScript |
| Backend | Node.js, Express 5 |
| Database | SQLite |
| ORM | TypeORM |
| Authentication | JWT, bcrypt, cookies |
| API | REST APIs |
| Other Tools | Git, GitHub, npm |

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
│   ├── ProductImages/
│   ├── public/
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

## Getting Started

### Prerequisites

- Node.js and npm
- Angular CLI

### 1. Clone the repository

```bash
git clone https://github.com/govind-khedkar/ecommerce-project.git
cd ecommerce-project
```

### 2. Start the backend

```bash
cd ecommerce-backend
npm install
npm run dev
```

### 3. Start the frontend

Open another terminal:

```bash
cd ecommerce-frontend
npm install
npm start
```

Open the local URL displayed by Angular CLI in your browser.

## Purpose

This project was developed to gain practical experience in full-stack web development, including frontend development, backend API implementation, authentication, database operations, and integration between frontend and backend components.

## Author

**Govind Khedkar**

- GitHub: https://github.com/govind-khedkar
- LinkedIn: https://www.linkedin.com/in/govind-khedkar