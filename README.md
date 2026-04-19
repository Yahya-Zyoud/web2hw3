# Web2 HW3 — Users & Orders API

## Project Description

This project is a simple REST API built using Node.js and Express.
It allows managing users and their orders, and demonstrates how to use Sequelize ORM with a relational database.
The project includes model relationships (one-to-many) and full CRUD operations.

---

## Technologies Used

* Node.js
* Express.js
* Sequelize 
* MySQL

---

## Setup & Run

1. Install dependencies:

```
npm install
```

2. Make sure MySQL is running and update your database credentials in:

```
config/config.json
```

3. Create the database:

```
npx sequelize-cli db:create
```

4. Run migrations:

```
npx sequelize-cli db:migrate
```

5. Start the server:

```
node server.js
```

Server will run on:

```
http://localhost:3000
```

---

## Models & Relationships

* A **User** can have many Orders
* An **Order** belongs to one User

---

## API Endpoints

### Users

| Method | Endpoint         | Description                    |
| ------ | ---------------- | ------------------------------ |
| GET    | `/api/users`     | Get all users                  |
| GET    | `/api/users/:id` | Get a user by ID (with orders) |
| POST   | `/api/users`     | Create a new user              |
| PUT    | `/api/users/:id` | Update user                    |
| DELETE | `/api/users/:id` | Delete user                    |

**Example — Create User**

```json
{ "name": "Alice", "email": "alice@example.com" }
```

**Example — Update User**

```json
{ "name": "Alice Updated" }
```

---

### Orders

| Method | Endpoint          | Description                 |
| ------ | ----------------- | --------------------------- |
| GET    | `/api/orders`     | Get all orders              |
| GET    | `/api/orders/:id` | Get order by ID (with user) |
| POST   | `/api/orders`     | Create order                |
| PUT    | `/api/orders/:id` | Update order                |
| DELETE | `/api/orders/:id` | Delete order                |

**Example — Create Order**

```json
{ "description": "Laptop", "price": 999.99, "UserId": 1 }
```

**Example — Update Order**

```json
{ "description": "Gaming Laptop", "price": 1299.99 }
```

---

## Response Status Codes

* 200 OK
* 201 Created
* 400 Bad Request
* 404 Not Found
* 500 Internal Server Error

---

## Testing

All endpoints can be tested using Postman or any API testing tool.

---
