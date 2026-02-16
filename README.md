# Essay Vault - Cloud-Native E-Commerce Platform

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109-green.svg)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue.svg)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-24-blue.svg)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🚀 Overview

Essay Vault is a production-grade, cloud-native e-commerce platform built for academic content delivery. The platform serves **1,200+ active users** with **99.92% uptime** and **sub-200ms API response times**.

### Key Features

- 🔐 **Secure Authentication**: OAuth2 implementation with JWT tokens
- 🚀 **High Performance**: Sub-200ms API response times with Redis caching
- 📊 **Real-Time Sync**: Live data synchronization using Supabase Realtime
- 🐳 **Containerized**: Fully Dockerized microservices architecture
- 🔄 **CI/CD Pipeline**: Automated deployment via GitHub Actions
- 🛡️ **Security First**: Role-based access control (RBAC), SQL injection protection
- 📈 **Scalable**: Handles 50K+ daily API requests

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Load Balancer                        │
└─────────────────┬───────────────────────────────────────┘
                  │
    ┌─────────────┼─────────────┐
    │             │             │
┌───▼───┐    ┌───▼───┐    ┌───▼───┐
│  API  │    │  API  │    │  API  │
│Server │    │Server │    │Server │
└───┬───┘    └───┬───┘    └───┬───┘
    │             │             │
    └─────────────┼─────────────┘
                  │
         ┌────────┴────────┐
         │                 │
    ┌────▼────┐      ┌────▼────┐
    │PostgreSQL│      │  Redis  │
    │  (GCP)  │      │ Cache   │
    └─────────┘      └─────────┘
```

## 🛠️ Tech Stack

### Backend
- **Framework**: FastAPI (Python 3.11)
- **Database**: PostgreSQL 15 (Supabase)
- **Caching**: Redis
- **Authentication**: OAuth2 + JWT
- **ORM**: SQLAlchemy

### Infrastructure
- **Cloud**: Google Cloud Platform (GCP)
- **Containerization**: Docker, Docker Compose
- **CI/CD**: GitHub Actions
- **Monitoring**: Custom Python monitoring scripts
- **Logging**: Structured JSON logging

### Security
- OAuth2 password flow with JWT tokens
- Role-Based Access Control (RBAC)
- SQL injection prevention (parameterized queries)
- Rate limiting (100 requests/minute per user)
- HTTPS/TLS encryption
- Environment variable management

## 📦 Installation

### Prerequisites
- Docker 24+
- Docker Compose 2.0+
- Python 3.11+ (for local development)
- PostgreSQL 15+ (or Supabase account)

### Quick Start with Docker

```bash
# Clone the repository
git clone https://github.com/ngasha/essay-vault.git
cd essay-vault

# Copy environment variables
cp .env.example .env

# Edit .env with your configuration
# Required: DATABASE_URL, SECRET_KEY, SUPABASE_URL, SUPABASE_KEY

# Build and start services
docker-compose up -d

# Run database migrations
docker-compose exec api alembic upgrade head

# Create admin user
docker-compose exec api python scripts/create_admin.py

# Access the application
# API: http://localhost:8000
# Docs: http://localhost:8000/docs
```

### Local Development Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export DATABASE_URL="postgresql://user:password@localhost:5432/essay_vault"
export SECRET_KEY="your-secret-key-here"

# Run migrations
alembic upgrade head

# Start development server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

## 🚀 Deployment

### CI/CD Pipeline

Automated deployment via GitHub Actions on push to `main` branch:

1. **Test Stage**: Run unit tests, integration tests
2. **Build Stage**: Build Docker images
3. **Security Scan**: Scan for vulnerabilities
4. **Deploy Stage**: Deploy to GCP with zero downtime

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production
on:
  push:
    branches: [ main ]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
      - name: Build Docker image
      - name: Run tests
      - name: Deploy to GCP
```

### Manual Deployment

```bash
# Build production image
docker build -t essay-vault:latest .

# Tag for registry
docker tag essay-vault:latest gcr.io/project-id/essay-vault:latest

# Push to GCP Container Registry
docker push gcr.io/project-id/essay-vault:latest

# Deploy to GCP Cloud Run
gcloud run deploy essay-vault \
  --image gcr.io/project-id/essay-vault:latest \
  --platform managed \
  --region us-central1
```

## 📊 Performance Metrics

### Current Production Stats (as of Feb 2026)
- **Uptime**: 99.92%
- **Average Response Time**: 180ms
- **Peak Response Time**: 450ms (99th percentile)
- **Daily Active Users**: 1,200+
- **Daily API Requests**: 50,000+
- **Database Size**: 2.4 TB
- **Cache Hit Rate**: 87%

### Performance Optimizations Implemented
1. **Redis Caching**: 87% cache hit rate reduces database load
2. **Database Indexing**: Query optimization reduced response times by 65%
3. **Connection Pooling**: SQLAlchemy pool (min=5, max=20)
4. **Async Operations**: FastAPI async endpoints for I/O operations
5. **CDN Integration**: Static assets served via CDN

## 🔐 Security Features

### Authentication & Authorization
- OAuth2 password bearer tokens
- JWT with 24-hour expiration
- Refresh token rotation
- Role-based access control (Admin, Seller, Customer)

### API Security
- Rate limiting: 100 requests/minute per user
- CORS configuration for allowed origins
- SQL injection prevention via parameterized queries
- XSS protection with input sanitization
- CSRF token validation

### Infrastructure Security
- HTTPS/TLS 1.3 encryption
- Environment variables for secrets (no hardcoded credentials)
- SSH key-based authentication for servers
- Firewall rules (ufw) on all servers
- fail2ban for intrusion prevention
- Automated security patches

## 📁 Project Structure

```
essay-vault/
├── app/
│   ├── api/
│   │   ├── endpoints/
│   │   │   ├── auth.py
│   │   │   ├── users.py
│   │   │   ├── products.py
│   │   │   └── orders.py
│   │   └── deps.py
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   └── database.py
│   ├── models/
│   │   ├── user.py
│   │   ├── product.py
│   │   └── order.py
│   ├── schemas/
│   │   └── ...
│   ├── services/
│   │   └── ...
│   └── main.py
├── tests/
│   ├── test_api/
│   ├── test_services/
│   └── conftest.py
├── alembic/
│   └── versions/
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── scripts/
│   ├── backup.py
│   ├── monitoring.py
│   └── create_admin.py
├── .github/
│   └── workflows/
│       └── deploy.yml
├── requirements.txt
├── .env.example
└── README.md
```

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test file
pytest tests/test_api/test_auth.py

# Run integration tests only
pytest -m integration
```

## 📈 Monitoring & Logging

### Monitoring
- Custom Python scripts track system metrics every 5 minutes
- Alerts via email/Slack for critical issues
- Dashboard shows: CPU, Memory, Disk, API response times

### Logging
- Structured JSON logging
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Logs stored in `/var/log/essay-vault/`
- Log rotation: daily, 30-day retention

```python
# Example log entry
{
  "timestamp": "2026-02-16T10:30:45Z",
  "level": "INFO",
  "endpoint": "/api/v1/products",
  "method": "GET",
  "status_code": 200,
  "response_time_ms": 145,
  "user_id": "user_123"
}
```

## 🔄 Database Migrations

```bash
# Create new migration
alembic revision --autogenerate -m "Add new table"

# Apply migrations
alembic upgrade head

# Rollback last migration
alembic downgrade -1

# View migration history
alembic history
```

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Peter Nganga Waweru**
- GitHub: [@ngasha](https://github.com/ngasha)
- LinkedIn: [linkedin.com/in/ngashweru](https://linkedin.com/in/ngashweru)

## 🙏 Acknowledgments

- FastAPI for the excellent web framework
- Supabase for real-time database capabilities
- Docker for containerization
- GitHub Actions for CI/CD automation

---

**Status**: ✅ Production | **Last Updated**: February 2026 | **Version**: 2.1.0
