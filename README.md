🚀 Real-Time Behavior Analytics Platform

A production-style full-stack system that captures, processes, and analyzes user behavior events in real time, with a complete containerized and Kubernetes-based deployment.

📌 Overview

This project simulates a real-world analytics pipeline similar to systems used by e-commerce and SaaS platforms.

It consists of:

an analytics backend API
a demo e-commerce frontend
event ingestion pipeline
MongoDB for storage
Redis for caching/queueing
fully Dockerized microservices
deployed on Kubernetes
🧠 Key Features
Real-time event ingestion (/api/v1/events)
Analytics computation (overview, top events, funnel, retention)
JWT-based authentication
Project-based API key system
E-commerce simulation with tracking
Dashboard integration
Containerized architecture
Kubernetes deployment with:
Deployments
Services
ConfigMaps
Secrets
Persistent Volumes
🏗️ Architecture
Browser
   ↓
Ecommerce Service (Node.js)
   ↓ (events)
Backend API (Express)
   ↓
MongoDB (event storage)
   ↔
Redis (caching / queue / fast access)
⚙️ Tech Stack
Backend
Node.js + Express
MongoDB + Mongoose
Redis
JWT Authentication
Frontend
Vanilla JS + HTML/CSS (demo e-commerce)
Infrastructure
Docker
Docker Compose
Kubernetes (Deployments, Services, PVC)
Container-based networking
🐳 Docker Setup
Build and run with Compose
docker compose up --build
Access
Backend: http://localhost:5000
Ecommerce: http://localhost:3000
☸️ Kubernetes Setup
Apply manifests
kubectl apply -f k8s/
Check status
kubectl get pods -n behavior-analytics
Access app
kubectl port-forward svc/ecommerce 3000:3000 -n behavior-analytics

Then open:

http://localhost:3000
🔐 Environment Configuration
Backend (ConfigMap + Secret)
MongoDB URI
Redis URL
JWT secrets
Ecommerce
Backend ingest URL
Project API key
📊 Analytics Capabilities
Total events
Unique users
Daily activity (DAU)
Event distribution
Funnel conversion tracking
Retention analysis
🧩 Key Engineering Highlights
Designed a multi-service architecture with clear separation of concerns
Implemented event ingestion and analytics pipeline
Used Redis for fast data access and processing
Containerized services using Docker
Orchestrated services with Docker Compose
Deployed the system on Kubernetes
Managed configuration using ConfigMaps and Secrets
Implemented persistent storage using PVC for MongoDB
Configured health checks and rolling updates
🚀 Future Improvements
CI/CD pipeline (Jenkins / GitHub Actions)
Horizontal scaling of backend
Message queue optimization (Kafka)
Monitoring (Prometheus + Grafana)
Ingress + domain routing