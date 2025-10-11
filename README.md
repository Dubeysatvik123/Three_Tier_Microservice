
# 🏗️ Three_Tier_Microservice — Emart App

The **Emart App** is a modular **three-tier microservice-based e-commerce platform** designed to demonstrate scalable, containerized application architecture using **Docker**, **Nginx**, **Node.js**, **Java API**, and **Kubernetes**.

Each layer of the architecture (client, backend APIs, and database) is containerized and orchestrated for high scalability, maintainability, and CI/CD integration.

---

## 🧱 Architecture Overview

```
         ┌──────────────────────────┐
         │        CLIENT (UI)       │
         │  React / Node Frontend   │
         │  → Handles user requests │
         └───────────┬──────────────┘
                     │
         ┌───────────▼──────────────┐
         │      APPLICATION API     │
         │ NodeAPI  |  JavaAPI      │
         │ → Business logic layer   │
         └───────────┬──────────────┘
                     │
         ┌───────────▼──────────────┐
         │     DATA & SERVICES      │
         │   DB / Charts / KKart    │
         │ → Data persistence layer │
         └──────────────────────────┘
```

---

## 🧩 Components

| Component               | Description                                                               | Tech Stack              |
| ----------------------- | ------------------------------------------------------------------------- | ----------------------- |
| **client**              | Frontend of Emart app (UI/UX Layer)                                       | React / HTML / JS       |
| **nodeapi**             | Node.js microservice handling API routes and business logic               | Node.js, Express        |
| **javaapi**             | Java-based backend service for transaction handling or catalog management | Java, Spring Boot       |
| **kkartchart**          | Analytics and visualization service (charts, metrics, sales tracking)     | Chart.js / D3 / Node.js |
| **nginx**               | Reverse proxy & load balancer for routing frontend and backend traffic    | Nginx                   |
| **docker-compose.yaml** | Defines multi-container setup for local development                       | Docker                  |
| **Dockerfile**          | Builds each service image for deployment                                  | Docker                  |
| **Jenkinsfile**         | CI/CD pipeline for automated build, test, and deployment                  | Jenkins                 |
| **package-lock.json**   | Node dependency lock file                                                 | Node.js                 |
| **README.md**           | Project documentation                                                     | Markdown                |

---

## ⚙️ Setup & Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/three_tier_microservice.git
cd three_tier_microservice
```

### 2️⃣ Build and run using Docker Compose

```bash
docker-compose up --build
```

This will start:

* `client` on port **3000**
* `nodeapi` on port **5000**
* `javaapi` on port **8080**
* `nginx` on port **80**
* `kkartchart` on port **7000**

### 3️⃣ Access the App

* 🌐 Frontend: [http://localhost](http://localhost)
* 🧠 Node API: [http://localhost:5000](http://localhost:5000)
* ☕ Java API: [http://localhost:8080](http://localhost:8080)

---

## 🧰 CI/CD Integration

**Jenkinsfile** automates:

1. **Build stage** – Builds Docker images for all services
2. **Test stage** – Runs unit/integration tests
3. **Deploy stage** – Pushes images to DockerHub / private registry
4. **Deploy to K8s** – Optionally deploys via Helm or kubectl

---

## 🧱 Folder Structure

```
📦 three_tier_microservice/
│
├── client/                # Frontend (React/HTML/JS)
├── nodeapi/               # Node.js backend API
├── javaapi/               # Java Spring Boot backend
├── kkartchart/            # Analytics service
├── nginx/                 # Reverse proxy configs
│
├── docker-compose.yaml    # Multi-container orchestration
├── Dockerfile             # Image build instructions
├── Jenkinsfile            # CI/CD pipeline definition
└── README.md              # Project documentation
```

---

## 🌍 Three-Tier Breakdown

| Tier                            | Role                | Example Services                      |
| ------------------------------- | ------------------- | ------------------------------------- |
| **Tier 1 – Presentation Layer** | User interface      | `client`, `nginx`                     |
| **Tier 2 – Application Layer**  | Business logic      | `nodeapi`, `javaapi`                  |
| **Tier 3 – Data Layer**         | Database, Analytics | `kkartchart`, DB (future integration) |

---

## 🧪 Example Workflows

* **User visits Emart site** → Nginx routes to `client`
* **Client sends API call** → `nodeapi` or `javaapi` processes it
* **Response data** → `kkartchart` handles visualization or metrics
* **Load balancing & routing** handled by Nginx

---

## 🛠️ Tech Stack Summary

| Layer                   | Technologies                                      |
| ----------------------- | ------------------------------------------------- |
| **Frontend**            | React / HTML / JS                                 |
| **Backend**             | Node.js / Express / Java Spring Boot              |
| **Proxy / Gateway**     | Nginx                                             |
| **Containerization**    | Docker / Docker Compose                           |
| **CI/CD**               | Jenkins                                           |
| **Charts / Analytics**  | KKart Chart Service                               |
| **Future Enhancements** | Kubernetes, Helm, Monitoring (Prometheus/Grafana) |

---

## 🚀 Future Enhancements

* 🧩 Add a dedicated **database microservice** (MySQL / MongoDB)
* 🛡️ Implement authentication (JWT / OAuth)
* 📈 Integrate CI/CD deployment to **Kubernetes**
* 🧭 Add monitoring and logging (ELK stack)
* ☁️ Enable cloud-native scalability with Helm charts

---

## 🧾 License

This project is licensed under the **MIT License** — free to use, modify, and distribute with credit.

---

### 💬 Author

**👤 Satvik**
AI DevSecOps Engineer | Cloud-Native Developer
📧 *Contact:* (add your email or portfolio link)

---

### ⚡ *“Three-Tier. Infinite Scalability. Zero Bottlenecks.”*


