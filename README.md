# PetClinic DevOps Platform 🚀

A containerized Spring Boot application deployed using modern DevOps practices. This project demonstrates how to package, configure, and run a Java application together with a MySQL database using Docker and Docker Compose.

The goal of this project is to build a complete DevOps workflow covering application containerization, CI/CD automation, infrastructure provisioning, configuration management, and monitoring.

---

## 🏗️ Project Architecture

Current architecture:

```
                 User Browser
                      |
                      |
              localhost:8080
                      |
                      v
          Spring Boot PetClinic App
              (Docker Container)
                      |
                      |
          Docker Internal Network
                      |
                      v
              MySQL Database
              (Docker Container)
                      |
                      |
              Docker Volume
              (Persistent Data)
```

---

## 🛠️ Technologies Used

### Application

* Java Spring Boot
* Maven/Gradle
* MySQL Database

### Containerization

* Docker
* Docker Compose
* Docker Volumes
* Docker Networking

### DevOps Tools

* Git & GitHub
* Linux (WSL Ubuntu)
* Bash

### Planned Improvements

* NGINX Reverse Proxy
* Jenkins CI/CD Pipeline
* Ansible Configuration Management
* Terraform AWS Infrastructure
* Prometheus & Grafana Monitoring
* Kubernetes Deployment

---

# 📂 Project Structure

```
petclinic-devops-platform/

├── README.md
├── docker-compose.yml
│
├── application/
│   └── spring-petclinic/
│
├── docker/
│   └── Dockerfile
│
├── nginx/
│
├── jenkins/
│
├── monitoring/
│
├── ansible/
│
└── terraform/
```

---

# 🐳 Docker Implementation

The application is packaged into a Docker image using a Dockerfile.

Example:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY application/spring-petclinic/target/spring-petclinic-4.0.0-SNAPSHOT.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

# 🗄️ Database Implementation

The application uses MySQL running inside a Docker container.

The database is created using the official MySQL Docker image:

```
mysql:8
```

A Docker volume is attached to persist database data:

```
mysql-data:/var/lib/mysql
```

This ensures database information remains available even if the MySQL container is removed or recreated.

---

# 🚀 Running the Application

## Prerequisites

Install:

* Docker Desktop
* Docker Compose
* Git
* Java 21 (for development)

---

## Start the Application

Clone the repository:

```bash
git clone <repository-url>
```

Navigate into the project:

```bash
cd petclinic-devops-platform
```

Build and start containers:

```bash
docker compose up --build -d
```

---

## Check Running Containers

```bash
docker ps
```

Expected output:

```
petclinic-app
petclinic-mysql
```

---

## Access Application

Open:

```
http://localhost:8080
```

---

# 🔍 Useful Docker Commands

### View containers

```bash
docker ps
```

### View logs

```bash
docker logs petclinic-app
```

### Stop application

```bash
docker compose down
```

### Rebuild application

```bash
docker compose up --build -d
```

### Check Docker Compose version

```bash
docker compose version
```

---

# 💡 DevOps Concepts Demonstrated

## Containerization

The Spring Boot application is packaged into a portable Docker image.

## Service Orchestration

Docker Compose manages multiple services:

* Application container
* Database container

## Persistent Storage

Docker volumes protect important database data from container deletion.

## Container Networking

Docker Compose creates an internal network allowing containers to communicate using service names.

Example:

```
Spring Boot Container
        |
        |
      mysql
        |
        |
MySQL Container
```

---

# 📌 Current Status

✅ Spring Boot application containerized
✅ Docker image created
✅ MySQL database container running
✅ Docker volume configured
✅ Docker Compose deployment completed
✅ Application connected successfully to MySQL

---

# 🔮 Future Roadmap

## Phase 1 - Containerization ✅

* Dockerfile
* Docker Image
* Docker Compose
* MySQL Integration

## Phase 2 - Reverse Proxy

* NGINX
* Load balancing
* HTTP routing

## Phase 3 - CI/CD

* Jenkins Pipeline
* Automated builds
* Automated deployments

## Phase 4 - Cloud Deployment

* AWS EC2
* Terraform Infrastructure as Code
* Ansible Configuration Management

## Phase 5 - Monitoring

* Prometheus
* Grafana
* Application metrics

---

# 👨‍💻 Author

**Akinleye Akindeji**

DevOps Engineer in Progress

Focused on:

* Linux
* AWS Cloud
* Docker
* CI/CD
* Infrastructure Automation
* Cloud Security

---

⭐ If you find this project useful, feel free to explore the repository and follow the development journey.
