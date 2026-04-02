# JWT Authentication for Banking API

## Overview

This project implements **JWT (JSON Web Token) based authentication** for a banking API.
It allows users to register, log in securely, and access protected banking routes using authentication tokens.

The API demonstrates common backend security practices such as password hashing, token generation, and route protection.

---

## Aim

To implement **JWT-based authentication** for banking API endpoints.

---

## Objectives

* Create user **registration and login endpoints**
* Generate and verify **JWT tokens**
* Protect banking routes using **middleware authentication**
* Implement **refresh token mechanism**
* Add **account-level security**

---

## Technologies Used

* **Node.js**
* **Express.js**
* **MongoDB (Atlas)**
* **JWT (jsonwebtoken)**
* **bcrypt**
* **Postman (API testing)**
* **pnpm / npm**

---

## Project Structure

```
jwt-banking-api
│
├── config
│   └── db.js
│
├── middleware
│   └── authMiddleware.js
│
├── models
│   └── User.js
│
├── routes
│   └── authRoutes.js
│
├── .env
├── index.js
├── package.json
└── README.md
```

---

## Installation

### 1. Clone the repository

```
git clone <repository-url>
cd jwt-banking-api
```

### 2. Install dependencies

```
pnpm install
```

or

```
npm install
```

### 3. Create `.env` file

Add the following environment variables:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
JWT_REFRESH_SECRET=your_refresh_secret
```

---

## Running the Project

Start the development server:

```
pnpm dev
```

or

```
npm run dev
```

Expected output:

```
MongoDB Connected
Server running on port 5000
```

---

## API Endpoints

### 1. Register User

**POST**

```
/api/auth/register
```

Example request body:

```
{
"name": "Eli",
"email": "eli@example.com",
"password": "123456"
}
```

Response:

```
{
"message": "User registered"
}
```

---

### 2. Login User

**POST**

```
/api/auth/login
```

Request body:

```
{
"email": "eli@example.com",
"password": "123456"
}
```

Response:

```
{
"token": "JWT_ACCESS_TOKEN",
"refreshToken": "JWT_REFRESH_TOKEN"
}
```

---

### 3. Get Account Details (Protected Route)

**GET**

```
/api/auth/account
```

Header required:

```
Authorization: Bearer <token>
```

Response:

```
{
"name": "Eli",
"email": "eli@example.com",
"balance": 0
}
```

---

## Security Features

* Password hashing using **bcrypt**
* Token authentication using **JWT**
* Middleware-based **route protection**
* Token expiration handling
* Refresh token mechanism
* Sensitive data protection

---

## Testing the API

The API can be tested using **Postman**:

1. Register a new user
2. Log in to receive a token
3. Use the token to access protected routes

---

## Author

Elihaki Solomon
24BCY70236
