
# Enterprise Cloud Service Catalog

## Project Description

This project is a Node.js web application developed using the Express framework. It provides an Enterprise Cloud Service Catalog interface and two JSON API endpoints.

## Features

- Customized HTML landing page.
- Displays student name and roll number.
- Cloud services API.
- System status API.
- Supports local and cloud deployment.

## Technologies Used

- Node.js
- Express.js
- HTML
- CSS
- GitHub
- Vercel

## Port Configuration: Local vs Cloud

Locally, the application uses port 8080 as its default port through the expression `process.env.PORT || 8080`. This allows developers to access the application using http://localhost:8080. During local execution, if no PORT environment variable is defined, Node.js automatically uses port 8080. In production, Vercel manages the deployment environment and provides the necessary runtime configuration. The application is designed to respect the PORT environment variable when available. Therefore, it uses the assigned port instead of forcing port 8080. This makes the application flexible and compatible with cloud deployment environments.

## API Endpoints

1. GET /api/services
2. GET /api/status

## Run Locally

1. Install dependencies using `npm install`.
2. Start the application using `npm start`.
3. Open http://localhost:8080 in your browser.
