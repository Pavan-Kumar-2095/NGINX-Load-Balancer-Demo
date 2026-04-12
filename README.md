# 🛠️ Mini Load Balancer with Docker + Nginx 🐳🟢

## 📌 Overview

This project demonstrates a **containerized load balancing system** using **Docker**, **Node.js**, and **Nginx**. It runs multiple instances of a simple web application and distributes traffic across them using a reverse proxy.

The goal is to understand how scalable backend systems are built using lightweight containers and load balancing strategies.

---

## 🧰 Tech Stack

- Docker 🐳
- Node.js
- Nginx 🟢
- Linux-based container environment

---

## 📁 Project Structure

```
.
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

## 🚀 How It Works

- Three Node.js containers run the same application  
- Each container exposes port 3000 internally  
- Docker maps them to:  
  - 3001 → webapp1  
  - 3002 → webapp2  
  - 3003 → webapp3  

- Nginx acts as a reverse proxy  
- Traffic is distributed using **least connections algorithm**

---

## ▶️ How to Run

### 1. Build Docker Images

```
docker build -t webapp_1:1.0 .
docker build -t webapp_2:1.0 .
docker build -t webapp_3:1.0 .
```

### 2. Start Containers

```
docker-compose up
```

### 3. Run Nginx

```
nginx -c /path/to/nginx.conf
```

### 4. Open in Browser

```
http://localhost:8080
```

---

## 📊 Verification

- Refresh browser multiple times  
- Observe request distribution across services  
- Check logs from each container


## 🔗 Connect with Me

- 👉 LinkedIn: https:https://www.linkedin.com/in/pavan-kumar-107655297/
- 👉 Project Post : https://www.linkedin.com/posts/pavan-kumar-107655297_aicommunity-techfounders-startupcommunity-activity-7430480763772559360-5E9v?utm_source=share&utm_medium=member_desktop&rcm=ACoAAEfSL1cBC99eF4YvIH_JPwO48s0yPnzXfVk

