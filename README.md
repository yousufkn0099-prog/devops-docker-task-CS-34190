# DevOps Docker Task

## Student Information

Name: Rimsha  
Student ID: CS-34190  
Course: DevOps

## Application Description

This project is a simple web application containerized using Docker.
The application is served using Nginx and runs inside a Docker container.

## Technologies Used

- HTML
- Git
- GitHub
- Docker
- Dockerfile
- Docker Hub
- Nginx

## Dockerfile Explanation

### FROM nginx:alpine
Uses the lightweight Nginx Alpine image as the base image.

### WORKDIR /usr/share/nginx/html
Sets the working directory for the application.

### COPY index.html .
Copies the application HTML file into the Nginx web directory.

### EXPOSE 80
Documents that the Nginx web server uses port 80 inside the container.

## Docker Commands

### Build Image

docker build -t devops-docker-task .

### Run Container

docker run -d -p 8080:80 --name devops-docker-container devops-docker-task

### Check Running Containers

docker ps

### View Logs

docker logs devops-docker-container

### Inspect Container

docker inspect devops-docker-container

### Tag Image

docker tag devops-docker-task:latest rimsha00/devops-docker-task:latest

### Push Image

docker push rimsha00/devops-docker-task:latest

## Docker Hub

Docker Hub Repository:

https://hub.docker.com/r/rimsha00/devops-docker-task

## How to Run

docker pull rimsha00/devops-docker-task:latest

docker run -d -p 8080:80 --name devops-docker-container rimsha00/devops-docker-task:latest

Open in browser:

http://localhost:8080

## Screenshots

1. GitHub Repository
2. Dockerfile
3. .dockerignore
4. Successful Docker Build
5. Docker Image
6. Running Docker Container
7. Application in Browser
8. Docker Hub Repository
9. Docker Pull