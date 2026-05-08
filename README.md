# TASKFLOW-API# TaskFlow API

## RESTful Backend Service for Task Management

TaskFlow API is a backend application developed using Node.js and Express.js as part of a Full Stack Development Internship Task. The main objective of this project is to build a secure and scalable RESTful API that performs CRUD (Create, Read, Update, Delete) operations for task management.

The API replaces local storage with server-side data handling and demonstrates the core concepts of backend development, middleware integration, routing, and HTTP communication.

---

# Project Overview

This project was designed to simulate a production-ready backend service for a task management application. It provides endpoints to create tasks, retrieve tasks, update task status, and delete tasks.

The application follows REST API principles and uses Express middleware for security, logging, and request handling.

---

# Features

- Create new tasks
- Retrieve all tasks
- Retrieve a single task
- Update existing tasks
- Delete tasks
- RESTful API architecture
- Middleware implementation
- Error handling
- Request logging
- Security headers using Helmet
- CORS enabled
- JSON request handling
- Modular folder structure

---

# Tech Stack

## Backend
- Node.js
- Express.js

## Middleware
- CORS
- Morgan
- Helmet

## Tools
- VS Code
- Postman / Thunder Client
- GitHub

---

# Folder Structure

```bash
taskflow-api/
│
├── server.js
├── package.json
├── README.md
├── .env
│
├── src/
│   ├── controllers/
│   │   └── taskController.js
│   │
│   ├── routes/
│   │   └── taskRoutes.js
│   │
│   └── middleware/
│       ├── security.js
│       └── errorMiddleware.js
│
└── screenshots/API  endpoints 
Method

Endpoint

Description

GET

/api/tasks

Get all tasks

GET

/api/tasks/:id

Get single task

POST

/api/tasks

Create new task

PUT

/api/tasks/:id

Update task

DELETE

/api/tasks/:id

Delete task

Example API Requests

Create Task

POST /api/tasks
Update Task

PUT /api/tasks/1
Update Task

PUT /api/tasks/1
{
  "completed": true
}
Middleware Used

CORS

Enables cross-origin requests between frontend and backend applications.

Morgan

Logs all incoming HTTP requests for monitoring and debugging.

Helmet

Adds security-related HTTP headers to improve application security.

Express JSON Middleware

Parses incoming JSON request bodies.
Error Handling

Custom error handling middleware is implemented to handle:

* Invalid routes
* Missing task IDs
* Empty task data
* Internal server errors
Testing

The API was tested using:

* Postman
* Thunder Client

Test cases include:

* GET requests
* POST requests
* PUT requests
* DELETE requests
* Invalid route testing
* Error response validation
{
  "text": "Learn Express.js"
}
author
ratna priya
