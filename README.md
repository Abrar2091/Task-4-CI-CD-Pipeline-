# Task 3 – Web UI Forms
# Overview

This project demonstrates the development of a React-based Web UI for the Task Management Application built in Task 1.
The frontend is implemented using React and Material-UI, and it interacts with a Spring Boot backend API to manage task data.
Users can create, view, search, and delete tasks through a clean and responsive interface.

# Application Setup
# Prerequisites
Before running this application, ensure you have the following installed:
Node.js and npm
React
Material-UI
Spring Boot (for the backend API from Task 1)
Installation
Clone the repository:
git clone <repository-url>

Navigate to the project directory and install dependencies:
npm install
Running the Application
To start the frontend application, run:
npm start
By default, the application will be available at:
http://localhost:3000
Ensure that the backend (Spring Boot application) is running on:
http://localhost:8080
Application Structure

# The application is composed of multiple React components, each serving a specific purpose in the task management process.
1. App.js
This is the main component responsible for routing and layout.
It provides navigation using a sidebar drawer and integrates pages like Home, Create Task, View Tasks, and Search modules.
Key functionalities:
Implements React Router for navigation.
Includes a Material-UI Drawer and AppBar for consistent UI design.
Routes between pages such as Home, Task List, Task Creation, and Search.

2. TaskList.js
This component displays all tasks fetched from the backend.
It uses Axios to perform GET requests and dynamically render the data in a Material-UI table.
Key features:
Fetches all tasks using GET /tasks.
Allows deletion of tasks via DELETE /tasks/{id}.
Displays task data in a responsive, tabular format.
Uses Snackbar for success or error notifications after delete actions.

3. TaskForm.js
This form allows users to create new tasks by entering task details such as ID, Name, Assignee, Project, and Start Time.
Key features:
Submits data to the backend using PUT /tasks.
Automatically resets fields after successful submission.
Includes validation and error handling.
Utilizes Material-UI TextFields and Button components for a clean interface.

4. SearchByName.js
This component allows searching for tasks by their name.
Key features:
Sends requests to the endpoint GET /tasks/search/byName?name=<task_name>.
Displays search results in a structured table.
Provides error handling for invalid or missing results.
Uses Material-UI TextField, Button, and Table for a user-friendly layout.

5. SearchByAssignee.js
Similar to SearchByName, this component enables searching for tasks assigned to a particular assignee.
Key features:
Calls GET /tasks/search/byAssignee?assignee=<assignee_name>.
Displays matching results in a responsive table.
Handles both successful and unsuccessful searches gracefully.
Implements an intuitive Material-UI interface.

6. HomePage.js
This is a simple introductory page that welcomes users to the Task Management System.
It briefly describes the purpose and capabilities of the application.
Key highlights:
Provides an overview of the system’s functionality.
Serves as the default route (/) of the application.
Designed with Material-UI Typography and Paper components for clarity.
Technologies Used
Frontend: React.js, Material-UI
Backend: Spring Boot REST API (Task 1)
HTTP Client: Axios
Routing: React Router DOM
UI Framework: Material-UI components (AppBar, Drawer, Paper, Table, etc.)

# How It Works
The user interacts with the frontend through a dashboard-style interface.
React components send requests to the backend REST API for creating, retrieving, or deleting tasks.
Responses are dynamically displayed in the UI using React state management.
The frontend and backend communicate seamlessly over HTTP using Axios.

# Conclusion
The Task Management Web UI demonstrates the integration of React with a Spring Boot backend, showcasing efficient full-stack development.
It emphasizes component reusability, clean UI design, and seamless data communication.
This task illustrates modern web development practices, highlighting the power of combining React’s interactivity with Material-UI’s design system to create a professional, user-friendly, and responsive interface for task management.
