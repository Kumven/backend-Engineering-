# Backend CRUD Operations with MongoDB

## 1. Project Overview

This project is a backend development practice project designed to demonstrate the implementation of the four fundamental database operations known as CRUD:

- **Create**
- **Read**
- **Update**
- **Delete**

The primary objective is to develop a functional backend application that communicates with a NoSQL database (MongoDB) and performs these operations on stored data through HTTP requests.

The project will provide practical experience in building RESTful APIs, handling client requests, processing data, interacting with a database, and returning appropriate responses.

## 2. Project Objectives

The main goal is to understand how backend applications interact with databases and how data is created, retrieved, modified, and deleted.

Specific objectives include:

1. Understand how a backend application communicates with a database.
2. Establish a connection between a Node.js application and MongoDB.
3. Implement all four CRUD operations.
4. Understand how HTTP methods correspond to database operations.
5. Build RESTful API endpoints for handling client requests.
6. Understand how data is received, validated, processed, and stored.
7. Implement proper error handling and HTTP status codes.
8. Test API endpoints using Thunder Client or Postman.
9. Understand the role of models, routes, controllers, and middleware in backend architecture.

## 3. Technology Stack

The following technologies will be used:

| Technology | Purpose |
|---|---|
| JavaScript | Programming language |
| Node.js | JavaScript server-side runtime |
| Express.js | Backend web framework |
| MongoDB Atlas | Cloud-hosted NoSQL database |
| Mongoose | MongoDB object modelling tool |
| dotenv | Environment variable management |
| Thunder Client / Postman | API testing |

## 4. Understanding CRUD Operations

CRUD represents the four fundamental operations performed on persistent data.

### A. CREATE

**HTTP Method: POST**

Purpose: To create and store new records in the database.

Expected functionality:
- Receive data from the client through `req.body`.
- Validate the submitted information.
- Create a new document.
- Save the document to MongoDB.
- Return an appropriate response.

Example endpoint:

`POST /api/users`

### B. READ

**HTTP Method: GET**

Purpose: To retrieve existing records from the database.

Expected functionality:
- Retrieve all records.
- Retrieve a specific record using its unique ID.
- Return the requested information.
- Handle cases where the requested record does not exist.

Example endpoints:

`GET /api/users`

`GET /api/users/:id`

### C. UPDATE

**HTTP Methods: PUT and PATCH**

Purpose: To modify existing records in the database.

Expected functionality:
- Identify the document to be updated.
- Receive the updated information.
- Validate the submitted data.
- Apply the changes to the existing document.
- Return the updated record.

Example endpoints:

`PUT /api/users/:id`

`PATCH /api/users/:id`

### D. DELETE

**HTTP Method: DELETE**

Purpose: To remove an existing record from the database.

Expected functionality:
- Identify the document using its unique ID.
- Locate the corresponding record.
- Delete the record from the database.
- Return a confirmation response.

Example endpoint:

`DELETE /api/users/:id`

## 5. Proposed Database Structure

The project will use MongoDB, a document-oriented NoSQL database.

A database named `crud_practice` will contain a collection named `users`.

Example document:

```json
{
  "_id": "unique_document_id",
  "name": "John Doe",
  "email": "johndoe@example.com",
  "age": 25,
  "occupation": "Software Developer"
}
```

The document represents a user record.

Mongoose will be used to define the expected document structure, data types, and validation rules through a schema.

## 6. Proposed Backend Architecture

The application will follow a modular structure to separate different responsibilities.

```text
backend-crud-project/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── userController.js
│
├── models/
│   └── userModel.js
│
├── routes/
│   └── userRoutes.js
│
├── middleware/
│   └── errorMiddleware.js
│
├── .env
├── .gitignore
├── package.json
└── server.js
```

### Responsibilities

- **Config:** Handles database configuration and connection.
- **Controllers:** Contains the logic for processing CRUD operations.
- **Models:** Defines the database document structure.
- **Routes:** Defines the API endpoints and their corresponding controllers.
- **Middleware:** Handles additional request processing and errors.
- **Server:** Initializes Express and starts the application.

## 7. API Endpoints

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Create user | POST | `/api/users` |
| Get all users | GET | `/api/users` |
| Get one user | GET | `/api/users/:id` |
| Update user | PUT | `/api/users/:id` |
| Partially update user | PATCH | `/api/users/:id` |
| Delete user | DELETE | `/api/users/:id` |

## 8. Expected Learning Outcomes

At the completion of this project, I should be able to:

- Explain how a backend application communicates with a database.
- Establish and manage a MongoDB database connection.
- Understand the relationship between Node.js, Express, Mongoose, and MongoDB.
- Implement CRUD operations independently.
- Understand the purpose of HTTP methods.
- Work with request parameters, request bodies, and responses.
- Understand how MongoDB documents are created and manipulated.
- Implement basic data validation.
- Handle database errors and unsuccessful requests.
- Test REST API endpoints independently.

## 9. Project Scope

This project will primarily focus on backend development and database operations.

### Included
- Backend server setup.
- MongoDB database connection.
- Database model creation.
- RESTful API development.
- CRUD implementation.
- Request validation.
- Error handling.
- API testing.

### Not Included (For Now)
- Frontend development.
- User authentication and authorization.
- Payment integration.
- Deployment and production infrastructure.
- Advanced database optimization.

These features may be introduced in future improvements.

## 10. Project Completion Criteria

The project will be considered successful when:

- [ ] The Node.js server starts successfully.
- [ ] The application connects successfully to MongoDB Atlas.
- [ ] A new document can be created.
- [ ] All documents can be retrieved.
- [ ] A specific document can be retrieved using its ID.
- [ ] An existing document can be updated.
- [ ] An existing document can be deleted.
- [ ] Invalid requests are handled appropriately.
- [ ] API responses return appropriate HTTP status codes.
- [ ] All endpoints are successfully tested using Thunder Client or Postman.

## 11. Final Project Goal

The ultimate goal of this project is not simply to create an API that performs CRUD operations.

It is to gain a practical understanding of how backend systems manage data, how HTTP requests communicate with server-side applications, and how databases store and manipulate information.

By completing this project, I aim to strengthen my backend development foundation and become more confident in independently building RESTful APIs that interact with NoSQL databases.