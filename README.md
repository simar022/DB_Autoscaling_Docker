# DB Autoscaling Docker

## 🚀 Project Overview

This project is a full-stack, containerized database autoscaling demo featuring:

- **Nginx** reverse proxy and static frontend
- **Node.js/Express backend** with:
  - MySQL master/slave split (writes to master, reads from slaves)
  - OpenTelemetry tracing (Jaeger)
  - Loki logging
  - Prometheus metrics
- **MySQL master/slave** with automated replication
- **Prometheus** and **Grafana** for monitoring
- **Locust** for load testing
- **Robust autoscaling** via `autoscale.sh`

---

## 🏗️ Architecture

- Nginx exposes `/api/*` endpoints and serves the dashboard UI
- Backend is horizontally scalable (Docker Compose `replicas`)
- Reads are served from MySQL slaves, writes go to master
- Health and metrics endpoints for monitoring and autoscaling
- Prometheus scrapes:
  - Nginx exporter
  - Backend `/metrics`
  - Node exporter
  - MySQL exporter
- Grafana dashboards for real-time cluster and DB metrics
- Autoscaler script dynamically scales backend and DB slaves

---

## 📦 Requirements

- Docker Engine (v20+)
- Docker Compose v2+
- Node.js (for local backend dev, optional)
- Locust (for load testing, optional)

---

## ⚡ Quick Start

1. Build and start all services:

  ```bash
  docker compose up -d --build
  ```

2. Bootstrap DB replication (after master is healthy):

  ```bash
  ./db_replica.sh
  ```

3. Access services:

- UI: http://localhost
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3001 (admin/admin)

4. (Optional) Run load test:

  ```bash
  locust -f locustfile.py --host=http://localhost
  ```

5. (Optional) Start autoscaler:

  ```bash
  chmod +x autoscale.sh
  ./autoscale.sh
  ```

---

## 🧩 Component Details

### Backend (`backend/`)

- Node.js/Express API
- OpenTelemetry tracing (Jaeger)
- Loki logging
- Prometheus `/metrics` endpoint
- `/api/data` (GET: read from slave, POST: write to master)
- `/api/health` (returns CPU/memory for autoscaler)

### Frontend (`frontend/`)

- Modern dashboard UI (Tailwind, Chart.js)
- Live cluster metrics, node health, and traffic state

### Database

- MySQL master (`mysql-master/`)
- MySQL slaves (`mysql-slave/`)
- Replication and schema auto-setup via `db_replica.sh`

### Monitoring

- Prometheus config in `prometheus/prometheus.yml`
- Grafana datasources for Prometheus, Loki, Jaeger
- Exporters for Nginx, Node, MySQL

### Autoscaling (`autoscale.sh`)

- Monitors backend CPU via `/api/health`
- Scales backend and slave containers (min 2, max 8)
- Cooldown and health checks for robust scaling

---

## 🛠️ Validation & Troubleshooting

1. Check containers:

  ```bash
  docker compose ps
  ```

2. Backend logs:

  ```bash
  docker logs -f backend
  ```

3. Replication status:

  ```bash
  docker exec db-slave mysql -uroot -ppassword -e "SHOW SLAVE STATUS\G"
  ```

4. API test:

  ```bash
  curl http://localhost/api/data
  curl -X POST http://localhost/api/data -H 'Content-Type: application/json' -d '{"name":"x","email":"x@x.com","message":"hi"}'
  ```

**Common Issues:**

- Permission errors: `chmod +x autoscale.sh db_replica.sh`
- MySQL not ready: restart containers and rerun `./db_replica.sh`
- Replication stuck: check master/slave status and credentials

---

## 🗂️ Directory Structure

- `backend/` - Express API, tracing, logging, metrics
- `frontend/` - Dashboard UI
- `nginx/` - Reverse proxy config
- `mysql-master/`, `mysql-slave/` - MySQL configs
- `prometheus/` - Prometheus config
- `grafana/` - Grafana provisioning
- `locustfile.py` - Load test scenario
- `autoscale.sh` - Autoscaling logic
- `db_replica.sh` - Replication setup

---

## 📌 Credits

Built by Simarjit Singh for DB autoscaling, monitoring, and observability demo with Docker Compose, MySQL, Prometheus, Grafana, Loki, and Jaeger.
