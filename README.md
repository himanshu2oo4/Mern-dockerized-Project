# 🚀 Dockerized MERN Three-Tier Application

A fully containerized three-tier MERN (MongoDB, Express.js, React.js, Node.js) application built using Docker and Docker Compose.

## 🏗️ Architecture

```text
┌─────────────┐
│  Frontend   │
│ React + Vite│
│ Port: 5173  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Backend   │
│ Express API │
│ Port: 5050  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  MongoDB    │
│ Port: 27017 │
└─────────────┘
```

All services communicate through a custom Docker network.

---

## 🛠️ Tech Stack

* React (Frontend)
* Vite
* Node.js
* Express.js
* MongoDB
* Docker
* Docker Compose

---

# 📦 Running Without Docker Compose

## 1️⃣ Create Docker Network

Create a custom network for communication between frontend, backend, and database containers.

```bash
docker network create project
```

---

## 2️⃣ Run MongoDB

MongoDB uses a volume to persist data even when containers are stopped or removed.

```bash
docker run \
--network=project \
--name mongodb \
-d \
-p 27017:27017 \
-v ~/opt/data:/data/db \
mongo:latest
```

### Why use a volume?

The volume ensures that database data remains available after container restarts.

---

## 3️⃣ Run Backend

```bash
cd backend

docker build -t backend .

docker run -d \
-p 5050:5050 \
--network=project \
backend
```

Backend will be available at:

```text
http://localhost:5050
```

---

## 4️⃣ Run Frontend

```bash
cd frontend

docker build -t frontend .

docker run -d \
-p 5173:5173 \
--network=project \
frontend
```

Frontend will be available at:

```text
http://localhost:5173
```

---

# 🐳 Running with Docker Compose

Start all services using:

```bash
docker compose up -d
```

This will automatically:

* Create containers
* Create required networks
* Attach volumes
* Connect services together

---

# ⚠️ Important Note

If you fork or modify this project:

**Do not change the MongoDB container/service name (`mongodb`) unless you also update the backend connection configuration.**

The backend uses this hostname internally to establish communication with MongoDB.

Changing the container name without updating the connection string will result in:

```text
MongoServerSelectionError:
getaddrinfo ENOTFOUND mongodb
```

---

# 🛑 Stop the Application

Remove all containers created by Docker Compose:

```bash
docker compose down
```

---

# 🧹 Cleanup Docker Resources

Remove unused containers, networks, images, and cache:

```bash
docker system prune -a -f
```

---

# 📂 Project Structure

```text
project/
│
├── frontend/
│   ├── Dockerfile
│   └── React Application
│
├── backend/
│   ├── Dockerfile
│   └── Express API
│
├── docker-compose.yml
│
└── README.md
```

---

# 🎯 Features

✅ Three-tier architecture

✅ Fully Dockerized

✅ Custom Docker networking

✅ Persistent MongoDB storage using volumes

✅ Docker Compose support

✅ Container-to-container communication

✅ Easy deployment and scalability

---

# 📸 Application Access

| Service  | URL                       |
| -------- | ------------------------- |
| Frontend | http://localhost:5173     |
| Backend  | http://localhost:5050     |
| MongoDB  | mongodb://localhost:27017 |

---

## 👨‍💻 Author

Built as a hands-on DevOps and Containerization project to demonstrate Docker networking, volumes, service orchestration, and deployment of a complete MERN stack application.
