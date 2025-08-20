# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

Docker Utils is a centralized collection of development services for Docker Compose, providing ready-to-use database, cache, messaging, and utility services for development environments. It solves the problem of setting up multiple development services by providing a single compose file with all commonly needed services.

## Core Commands

### Environment Setup
```bash
# Initial setup
cp .env.example .env

# Optional: edit environment variables
vim .env
```

### Service Management
```bash
# Start all services
docker-compose up -d

# Start specific services
docker-compose up -d postgres redis
docker-compose up -d postgres adminer              # Database + web interface
docker-compose up -d mongodb mongo-express         # MongoDB + interface
docker-compose up -d elasticsearch kibana          # ElasticSearch + Kibana

# Stop services
docker-compose down
docker-compose stop [service-name]

# Remove all data (clean slate)
docker-compose down -v

# View logs
docker-compose logs -f [service-name]

# Restart specific service
docker-compose restart [service-name]
```

### Monitoring and Debugging
```bash
# Check service status
docker-compose ps

# Follow logs for troubleshooting
docker-compose logs -f postgres
docker-compose logs -f redis

# Check service health
docker-compose exec postgres pg_isready -U postgres
docker-compose exec redis redis-cli ping
```

## Architecture Overview

### Service Categories

**Databases**
- `postgres` (PostgreSQL 17, port 5432) - Primary database
- `postgres19` (PostgreSQL 19, port 5433) - For newer dump compatibility
- `mysql` (MySQL 8, port 3306) - Alternative relational database
- `mongodb` (MongoDB 7, port 27017) - Document database
- `redis` (Redis 7, port 6379) - Key-value cache/store
- `sqlserver` (SQL Server 2022, port 1433) - Microsoft database
- `elasticsearch` (ElasticSearch 8.11, port 9200) - Search engine

**Management Interfaces**
- `adminer` (port 8080) - Universal database web interface
- `redis-insight` (port 8001) - Redis management interface
- `mongo-express` (port 8081) - MongoDB web interface
- `kibana` (port 5601) - ElasticSearch interface

**Messaging & Communication**
- `rabbitmq` (AMQP: 5672, Management: 15672) - Message queue
- `mailcatcher` (SMTP: 1025, Web: 1080) - Email testing

**Storage & AWS Emulation**
- `minio` (API: 9000, Console: 9001) - S3-compatible storage
- `localstack` (port 4566) - AWS services emulator

### Network Architecture

All services are connected via the `docker-utils-network` bridge network. External projects can connect to this network:

```yaml
# In external project's docker-compose.yml
networks:
  default:
    external:
      name: docker-utils_docker-utils-network
```

### Data Persistence

Each service uses named volumes for data persistence:
- `postgres_data`, `postgres19_data` - PostgreSQL data
- `redis_data` - Redis persistence
- `mysql_data` - MySQL data
- `mongodb_data` - MongoDB data
- `sqlserver_data` - SQL Server data
- `elasticsearch_data` - ElasticSearch indices
- `rabbitmq_data` - RabbitMQ messages
- `minio_data` - MinIO objects
- `localstack_data` - LocalStack state

### Health Checks

All critical services include health checks with:
- 10-second intervals
- 5-second timeouts  
- 5 retry attempts

## Connection Details

### Database Connections
```bash
# PostgreSQL
Host: localhost:5432
User: postgres / Password: postgres

# MySQL  
Host: localhost:3306
User: mysql / Password: mysql

# MongoDB
Host: localhost:27017
User: root / Password: mongodb

# Redis
Host: localhost:6379
No authentication

# SQL Server
Host: localhost:1433
User: sa / Password: SqlServer@2024
```

### Web Interfaces
- Adminer: http://localhost:8080 (database management)
- RedisInsight: http://localhost:8001 (Redis)
- Mongo Express: http://localhost:8081 (admin/admin)
- Kibana: http://localhost:5601 (ElasticSearch)
- RabbitMQ Management: http://localhost:15672 (rabbitmq/rabbitmq)
- MinIO Console: http://localhost:9001 (minioadmin/minioadmin)
- MailCatcher: http://localhost:1080 (email viewer)

## Configuration

Environment variables are defined in `.env` file (copy from `.env.example`). Key configuration:
- All service ports are customizable
- Database credentials are configurable
- Resource limits can be adjusted via environment variables

## Development Workflow

1. **Service Selection**: Start only the services needed for your current project
2. **Data Management**: Use `docker-compose down -v` to reset all data when needed
3. **Network Integration**: Connect external projects via the shared network
4. **Monitoring**: Use web interfaces for service management and debugging
5. **Port Management**: Default ports avoid conflicts, but can be customized via `.env`

## Troubleshooting

- **Service won't start**: Check logs with `docker-compose logs [service-name]`
- **Port conflicts**: Modify ports in `.env` file
- **Data corruption**: Remove volumes with `docker-compose down -v`
- **Memory issues**: Ensure at least 4GB RAM available for all services
- **Authentication issues**: Use provided credentials or customize in `.env`

## Git Commit Guidelines

This project follows Conventional Commits specification with emojis for better readability.

### Commit Format
```
<emoji> <type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Commit Types and Emojis
- `✨ feat:` - New features
- `🐛 fix:` - Bug fixes
- `📚 docs:` - Documentation changes
- `🎨 style:` - Code style changes (formatting, missing semi-colons, etc.)
- `♻️ refactor:` - Code refactoring without feature changes
- `⚡ perf:` - Performance improvements
- `✅ test:` - Adding or updating tests
- `🔧 chore:` - Build process, dependencies, or tooling changes
- `🚀 deploy:` - Deployment related changes
- `🔒 security:` - Security improvements

### Examples
```bash
# New feature
git commit -m "✨ feat(postgres): add PostgreSQL 19 support"

# Bug fix  
git commit -m "🐛 fix(redis): resolve connection timeout issues"

# Documentation
git commit -m "📚 docs: update service connection details"

# Configuration change
git commit -m "🔧 chore(env): update default port configurations"

# Performance improvement
git commit -m "⚡ perf(elasticsearch): optimize memory usage settings"
```

### Commit Rules
- Use English for all commit messages
- Keep the description under 50 characters when possible
- Use lowercase for type and scope
- Don't add signatures or co-authorships
- Use present tense ("add" not "added")
- Use imperative mood ("change" not "changes")
- Include scope when the change affects a specific service
