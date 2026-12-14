# 🎓 StudentApplication – Full-Stack Project Using Docker

### 🧱 Architecture Overview

Database: MariaDB (AWS RDS)

Backend: Spring Boot (Dockerized)

Frontend: React + Nginx (Dockerized)

Deployment: Docker containers on EC2





---
## Launch EC2 Instance(ubuntu)

## Connect and Install Docker
````
sudo apt update -y
sudo apt install  docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
newgrp docker
sudo chmod 777 /var/run/docker.sock
````
---
## 🛢️ Database Setup (MariaDB on AWS RDS)

- Create MariaDB instance using AWS RDS.
- Connect to your RDS instance


```bash
sudo apt update
sudo apt install mysql-client -y
```
### Login To RDS
````
````


### Create the database:

```sql
CREATE DATABASE student_db;
```
```
USE student_db;
```

### Create the students table:

```sql
CREATE TABLE `students` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) DEFAULT NULL,
  `email` varchar(255) DEFAULT NULL,
  `course` varchar(255) DEFAULT NULL,
  `student_class` varchar(255) DEFAULT NULL,
  `percentage` double DEFAULT NULL,
  `branch` varchar(255) DEFAULT NULL,
  `mobile_number` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=80 DEFAULT CHARSET=latin1 COLLATE=latin1_swedish_ci;
```

### Exit MySQL:

```bash
exit
```
---

## 🧠 Backend Setup (Spring Boot + Docker)

### Clone project repository:

```bash
git clone https://github.com/abhipraydhoble/studentapp-docker.git
```
### Navigate to the backend directory:

```bash
cd studentapp-docker/Backend
```

### Edit the application properties file:
  ````
  vim src/main/resources/application.properties
  ````
  - add database endpoint
  - username

### Edit Backend Dockerfile
- add database endpoint

```Dockerfile
# Build stage
FROM maven:3.9.6-eclipse-temurin-17 AS builder
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:17-jre
WORKDIR /app

COPY --from=builder /app/target/student-app.jar app.jar

EXPOSE 8080


ENTRYPOINT ["java", "-jar", "app.jar"]

```


### Now lets create an Backend Image

````
docker build -t backend .
````
### Run Container 

````

````
### Check Running Container
````
docker ps
````
---

## 🖥️ Frontend Setup (React + Docker + Nginx)

### Navigate to the frontend directory:

```bash
cd ../Frontend
```
### Configure Backend API URL
````
vim src/api/userService.js
````

### Edit Frontend Dockerfile
- replace your backend ip:
  
```Dockerfile
# ---------- Stage 1: Build React App ----------
FROM node:18-slim AS build

# Set working directory
WORKDIR /app

# Copy package files first (better caching for Docker)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy rest of the project
COPY . .

# Build the React app for production
RUN npm run build


# ---------- Stage 2: Serve with Nginx ----------
FROM nginx:alpine

# Remove default nginx index.html
RUN rm -rf /usr/share/nginx/html/*

# Copy build files from first stage (dist instead of build)
COPY --from=build /app/dist /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
````
### Build Docker Image
````
docker build -t frontend .
````
### Run Docker Container

````
docker run -itd --name frontend-cont -p 80:80 frontend
````

### Access the Application
**Open browser:
- note: make sure required ports are allowed in security group
