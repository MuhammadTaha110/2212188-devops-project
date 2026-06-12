# 2212188-devops-project

**Student:** MuhammadTahaTalib  
**Registration Number:** 2212188  
**Course:** DevOps Fundamentals — Final Project

A containerised FastAPI microservice with PostgreSQL, automated CI/CD via GitHub Actions, and deployment to AWS EC2.

---

## Architecture

```
┌─────────────┐     push/PR      ┌──────────────────┐
│  Developer  │ ───────────────► │  GitHub Actions  │
│  (GitHub)   │                  │  CI: lint + test │
└─────────────┘                  └────────┬─────────┘
       │                                  │ push to main
       │                                  ▼
       │                         ┌──────────────────┐
       │                         │  GitHub Actions  │
       │                         │  CD: SSH deploy  │
       │                         └────────┬─────────┘
       │                                  │
       ▼                                  ▼
┌─────────────────────────────────────────────────────┐
│                    AWS EC2 (Ubuntu)                  │
│  ┌──────────────┐         ┌──────────────────────┐  │
│  │  FastAPI App │ ◄─────► │  PostgreSQL 15       │  │
│  │  port 8000   │         │  (named volume)      │  │
│  └──────────────┘         └──────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

| Component | Technology |
|-----------|------------|
| Web Service | FastAPI + Uvicorn (port 8000) |
| Database | PostgreSQL 15 (port 5432) |
| Containerisation | Docker + Docker Compose |
| CI | GitHub Actions — flake8 + pytest |
| CD | GitHub Actions — SSH deploy to EC2 |
| Cloud | AWS EC2 t2.micro (Ubuntu) |

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check with DB status |
| POST | `/students` | Create a student record |
| GET | `/students` | List all students |
| GET | `/students/{reg_no}` | Get student by registration number |

**Health response example:**
```json
{
  "status": "ok",
  "db": "connected",
  "student": "2212188"
}
```

---

## Local Setup

### Prerequisites

- Docker & Docker Compose
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/2212188-devops-project.git
cd 2212188-devops-project
```

### 2. Configure environment

```bash
cp .env.example .env
```

### 3. Start services

```bash
docker compose up --build
```

The API will be available at `http://localhost:8000`.

### 4. Verify

```bash
curl http://localhost:8000/health
```

```bash
curl -X POST http://localhost:8000/students \
  -H "Content-Type: application/json" \
  -d '{"reg_no":"2212188","name":"MuhammadTahaTalib","semester":8,"section":"C"}'
```

```bash
curl http://localhost:8000/students
```

### 5. Run tests locally (without Docker)

```bash
pip install -r requirements.txt
pytest app/tests/ -v
flake8 app/
```

---

## AWS EC2 Deployment

### 1. Launch EC2 instance

- AMI: Ubuntu 22.04 LTS
- Instance type: t2.micro (free tier)
- Security Group: allow inbound TCP on ports **22** (SSH) and **8000** (API)

### 2. Install Docker on EC2

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-v2 git
sudo usermod -aG docker $USER
newgrp docker
```

### 3. Clone and configure on EC2

```bash
git clone https://github.com/YOUR_USERNAME/2212188-devops-project.git
cd 2212188-devops-project
cp .env.example .env
docker compose -f docker-compose.prod.yml up -d --build
```

### 4. Configure GitHub Secrets

In your GitHub repo → Settings → Secrets and variables → Actions, add:

| Secret | Value |
|--------|-------|
| `EC2_HOST` | EC2 public IP address |
| `EC2_USER` | `ubuntu` |
| `EC2_SSH_KEY` | Contents of your `.pem` private key |

After pushing to `main`, the CD pipeline will automatically SSH into EC2 and redeploy.

---

## Project Structure

```
2212188-devops-project/
├── app/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   └── tests/
│       ├── conftest.py
│       ├── test_health.py
│       └── test_students.py
├── Dockerfile
├── docker-compose.yml
├── docker-compose.prod.yml
├── requirements.txt
├── .env.example
├── .gitignore
├── .dockerignore
├── .github/workflows/
│   ├── ci.yml
│   └── cd.yml
└── README.md
```
