# IMS - Inventory Management System

## Running with Docker

This application can be run in Docker containers for consistent deployment across different environments.

### Prerequisites

- [Docker](https://www.docker.com/get-started) and Docker Compose installed

### Running the application

1. Clone the repository
2. Navigate to the project root directory
3. Run Docker Compose to start all services:

```bash
docker-compose up -d
```

4. Access the application at http://localhost:3000

### Architecture

The application consists of:
- Frontend: React application on port 3000
- Backend: Spring Boot API on port 8080
- Database: MongoDB on port 27017

### Troubleshooting

If you experience connectivity issues:

1. Check container status:
```bash
docker-compose ps
```

2. View logs for specific services:
```bash
docker-compose logs frontend
docker-compose logs backend
docker-compose logs mongodb
```

3. Make sure all services are running on the same network.

## Running locally (non-Docker)

To run locally:

1. Start MongoDB server on localhost:27017
2. Run the backend:
```bash
cd backend
mvn spring-boot:run
```

3. Run the frontend:
```bash
cd frontend
npm install
npm start
```

4. Access the application at http://localhost:3000
