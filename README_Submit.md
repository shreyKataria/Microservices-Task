# Node.js Microservices - Docker Assignment

## Project Overview

This project demonstrates containerization and orchestration
of Node.js microservices using Docker and Docker Compose.

### Services

| Service         | Port |
| --------------- | ---- |
| User Service    | 3000 |
| Product Service | 3001 |
| Order Service   | 3002 |
| Gateway Service | 3003 |

## Technologies Used

- Node.js
- Docker
- Docker Compose
- Express.js
- Docker Bridge Network

## Project Structure

Microservices-Task/
├── Microservices/
│ ├── user-service/
│ │ ├── app.js
│ │ ├── package.json
│ │ └── Dockerfile
│ ├── product-service/
│ │ ├── app.js
│ │ ├── package.json
│ │ └── Dockerfile
│ ├── order-service/
│ │ ├── app.js
│ │ ├── package.json
│ │ └── Dockerfile
│ └── gateway-service/
│ ├── app.js
│ ├── package.json
│ └── Dockerfile
├── docker-compose.yml
└── README.md

## Prerequisites

Install the following:

1. Docker Desktop
2. Node.js
3. Git

Verify installation:

```bash
docker --version
docker compose version
git --version
```

## Setup Instructions

Clone the repository:

```bash
git clone https://github.com/shreyKataria/Microservices-Task.git
```

Navigate to the project directory:

```bash
cd Microservices-Task
```

Build and start all services:

```bash
docker compose up --build -d
```

## Verify Running Containers

```bash
docker compose ps
```

View container logs:

```bash
docker compose logs
```

View individual service logs:

```bash
docker compose logs user-service
docker compose logs product-service
docker compose logs order-service
docker compose logs gateway-service
```

## Testing Services

The following ports are exposed locally:

- User Service: http://localhost:3000
- Product Service: http://localhost:3001
- Order Service: http://localhost:3002
- Gateway Service: http://localhost:3003

Test the services using a browser or Postman.
Use the actual API routes defined in each service's app.js.

## Docker Commands

Stop containers:

```bash
docker compose stop
```

Stop and remove containers:

```bash
docker compose down
```

Rebuild containers:

```bash
docker compose up --build -d
```

View running containers:

```bash
docker ps
```

## Troubleshooting

### Port Already in Use

Check whether another application is using the port:

```bash
lsof -i :3000
```

Stop the conflicting process or change the port mapping.

### Container Exits Unexpectedly

Check logs:

```bash
docker compose logs <service-name>
```

### Dependency Installation Issues

Rebuild the images:

```bash
docker compose build --no-cache
docker compose up -d
```

### Service Communication Issues

Ensure all services are connected to the same Docker network.

Use service names instead of localhost for
container-to-container communication.

## Screenshots and Testing Evidence

### 1. Docker demon

Docker Compose configuration showing the four microservices
and successful Docker image builds.

![Docker Compose Build](screenshots/4.png)

### 2. Gateway Service Health Check

The Gateway Service is accessible and responding
successfully through its health endpoint.

URL: http://localhost:3003/health

![Gateway Health](screenshots/3.png)

### 3. User Service

The User Service successfully returns user data.

URL: http://localhost:3000/users

![User Service](screenshots/2.png)

### 4. Product Service

The Product Service successfully returns product data.

URL: http://localhost:3001/products

![Product Service](screenshots/1.png)

### 5. Docker compose logs

logs of all services running in the Docker Compose environment.

![Docker Compose Logs](screenshots/5.png)

## Conclusion

All microservices are containerized using individual Dockerfiles
and orchestrated through Docker Compose.

A shared Docker bridge network enables communication
between the services.
