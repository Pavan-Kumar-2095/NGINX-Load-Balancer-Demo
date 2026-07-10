# Mini Load Balancer with Docker and Nginx

<p align="center">
  <img src="Screenshots/Image.png" width="70%">
</p>

A simple containerized load balancing project built using **Docker**, **Node.js**, and **Nginx**. The project demonstrates how multiple instances of a web application can be deployed and how incoming requests can be distributed efficiently through a reverse proxy.

The primary goal of this project is to understand the fundamentals of containerization, reverse proxies, and load balancing in modern backend systems.

---

# Overview

The application consists of three identical Node.js containers serving the same web application.

An Nginx reverse proxy sits in front of these containers and distributes incoming requests using the **Least Connections** load balancing algorithm.

---

# Tech Stack

| Component | Technology |
|----------|------------|
| Containerization | Docker |
| Backend | Node.js |
| Reverse Proxy | Nginx |
| Environment | Linux Containers |

---

# Project Structure

```text
project-root/
├── Dockerfile
├── docker-compose.yaml
├── nginx.conf
├── server.js
├── package.json
├── index.html
├── images/
└── README.md
```

---

# Architecture

```text
                Client
                  │
                  ▼
          Nginx Reverse Proxy
      (Least Connections Algorithm)
        ┌─────────┼─────────┐
        ▼         ▼         ▼
    WebApp 1   WebApp 2   WebApp 3
   (Port 3001) (Port 3002) (Port 3003)
```

---

# How It Works

- Three Node.js containers run identical web applications.
- Each container exposes **port 3000** internally.
- Docker maps the containers to:
  - WebApp 1 → Port 3001
  - WebApp 2 → Port 3002
  - WebApp 3 → Port 3003
- Nginx acts as a reverse proxy.
- Incoming requests are distributed using the **Least Connections** load balancing algorithm.

---

# Running the Project

## 1. Build Docker Images

```bash
docker build -t webapp_1:1.0 .
docker build -t webapp_2:1.0 .
docker build -t webapp_3:1.0 .
```

## 2. Start the Containers

```bash
docker-compose up
```

## 3. Start Nginx

```bash
nginx -c /path/to/nginx.conf
```

## 4. Open the Application

Visit:

```
http://localhost:8080
```

---

# Verification

To verify that load balancing is working:

1. Refresh the application multiple times.
2. Observe requests being routed to different Node.js containers.
3. Monitor container logs to confirm request distribution.

Example:

```bash
docker logs <container_name>
```

---

# Key Concepts Demonstrated

- Docker containerization
- Multi-container deployment
- Docker Compose orchestration
- Reverse proxy configuration
- Nginx load balancing
- Least Connections algorithm
- Scalable backend architecture

---

# Connect

**LinkedIn**

https://www.linkedin.com/in/pavan-kumar-107655297/

**Project Post**

https://www.linkedin.com/feed/update/urn:li:activity:7427299358817267712/
