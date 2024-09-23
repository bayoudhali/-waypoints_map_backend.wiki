# Project Documentation
## 1. Project Overview
This project is a REST API built with Node.js, TypeScript, and Express. It supports basic CRUD operations (Create, Read, Update, and Delete) for managing **"Routes WayPoints"** which are objects that contain an id, name, and a list of waypoints (latitude and longitude coordinates). The project is designed using a service-controller pattern to ensure clean separation of concerns and improve maintainability.

## 2. System Requirements
* Node.js: v20.10.0
* Yarn: Yarn is the package manager used for this project. If you do not have Yarn installed, install it globally using:

`npm install --global yarn`

## 3. Installation Steps

### 3.1. Clone the Project
To start working on this project, clone the repository from the source:

`git clone <repository-url>`


`cd my-node-project`

### 3.2. Install Dependencies
Use Yarn to install all the necessary dependencies:

`yarn install`

### 3.3. Set Up Environment Variables
Create a .env file in the root directory of the project and define the PORT environment variable:

`PORT=5000`

### 3.4. Start the Project
To start the project in development mode with automatic reload using nodemon, run:

`yarn start`

This will start the server on port 5000 (or any port defined in your .env file).

### 3.5. Folder Structure

![image](https://github.com/user-attachments/assets/cdf4ffbb-7ed8-43ac-8016-1ee08d539896)

## 4. API Endpoints
* **GET** `/api/routes` – Get all routes
* **GET** `/api/routes/:id` – Get a specific route by its ID
* **POST** `/api/routes` – Create a new route
* **PUT** `/api/routes/:id` – Update an existing route by its ID
* **DELETE** `/api/routes/:id` – Delete a route by its ID

## 5. Design Pattern

This project follows the Service-Controller Pattern, a common design pattern used in REST APIs to organize code for scalability, maintainability, and testability. Here's a breakdown:

### 5.1 Controller Layer

The controller is responsible for handling HTTP requests and sending responses. It does not contain business logic, which ensures that it remains lightweight and focused solely on managing routes and HTTP logic.

* **File**: `src/controllers/route.controller.ts`
* **Responsibilities:**
   * Receive HTTP requests from the routes.
   * Delegate business logic to the service layer.
   * Send the appropriate HTTP response back to the client.

### 5.2 Service Layer

The service layer contains the business logic and is responsible for performing CRUD operations on the "routes" data. This separation allows the controller to remain agnostic of the specific logic being performed and ensures that the business logic is centralized.

* **File**: `src/services/route.service.ts`
* **Responsibilities:**
    * Manage the in-memory data store.
    * Perform CRUD operations (create, read, update, delete).
    * Abstract away the complexities of data manipulation from the controller.

