# Docker Utils

Conjunto de serviços úteis para desenvolvimento em Docker Compose.

## Serviços Disponíveis

### Bancos de Dados
- **PostgreSQL 17** - Porta: 5432
- **MySQL 8** - Porta: 3306
- **MongoDB 7** - Porta: 27017
- **Redis 7** - Porta: 6379
- **SQL Server 2022** - Porta: 1433
- **ElasticSearch 8.11** - Porta: 9200

### Ferramentas de Email
- **MailCatcher** - SMTP: 1025, Web: 1080

### Filas e Mensageria
- **RabbitMQ** - Porta: 5672, Management: 15672

### Armazenamento
- **MinIO** (S3 Compatible) - API: 9000, Console: 9001

### Emuladores
- **LocalStack** (AWS Services) - Porta: 4566

### Interfaces Web
- **Adminer** - Porta: 8080 (MySQL, PostgreSQL, SQL Server)
- **RedisInsight** - Porta: 8001 (Redis)
- **Mongo Express** - Porta: 8081 (MongoDB)
- **Kibana** - Porta: 5601 (ElasticSearch)

## Como Usar

1. Clone ou copie este projeto:
```bash
git clone <url-do-repositorio>
cd docker-utils
```

2. Copie o arquivo de ambiente:
```bash
cp .env.example .env
```

3. Edite o arquivo `.env` com suas configurações (opcional)

4. Inicie os serviços que precisa:
```bash
# Iniciar todos os serviços
docker-compose up -d

# Iniciar apenas serviços específicos
docker-compose up -d postgres redis

# Ver logs
docker-compose logs -f [nome-do-serviço]

# Parar todos os serviços
docker-compose down

# Remover volumes (limpar dados)
docker-compose down -v
```

### Exemplos por Serviço

Cada serviço tem um nome específico que você pode usar:

```bash
# Bancos de dados
docker-compose up -d postgres          # PostgreSQL
docker-compose up -d mysql             # MySQL
docker-compose up -d mongodb           # MongoDB
docker-compose up -d redis             # Redis
docker-compose up -d sqlserver         # SQL Server
docker-compose up -d elasticsearch     # ElasticSearch

# Ferramentas e interfaces
docker-compose up -d adminer           # Interface web para bancos
docker-compose up -d redis-insight     # Interface para Redis
docker-compose up -d mongo-express     # Interface para MongoDB
docker-compose up -d kibana            # Interface para ElasticSearch
docker-compose up -d mailcatcher       # Capturador de emails

# Mensageria e armazenamento
docker-compose up -d rabbitmq          # RabbitMQ
docker-compose up -d minio             # MinIO (S3)
docker-compose up -d localstack        # Emulador AWS

# Combinações úteis
docker-compose up -d postgres redis                    # Bancos principais
docker-compose up -d postgres adminer                  # PostgreSQL + interface
docker-compose up -d mongodb mongo-express             # MongoDB + interface
docker-compose up -d elasticsearch kibana              # ElasticSearch + Kibana
docker-compose up -d rabbitmq mailcatcher              # Mensageria + email

# Gerenciamento individual
docker-compose logs -f postgres                        # Ver logs do PostgreSQL
docker-compose stop redis                              # Parar apenas Redis
docker-compose restart mongodb                         # Reiniciar MongoDB
docker-compose down postgres                           # Remover PostgreSQL
```

## Conexões

### PostgreSQL
- Host: localhost
- Porta: 5432
- Usuário: postgres
- Senha: postgres
- Database: postgres

### MySQL
- Host: localhost
- Porta: 3306
- Usuário root: root / root
- Usuário normal: mysql / mysql
- Database: mysql

### MongoDB
- Host: localhost
- Porta: 27017
- Usuário: root
- Senha: mongodb
- Database: mongodb

### Redis
- Host: localhost
- Porta: 6379
- Sem autenticação por padrão

### SQL Server
- Host: localhost
- Porta: 1433
- Usuário: sa
- Senha: SqlServer@2024

### RabbitMQ
- Host: localhost
- Porta: 5672
- Management: http://localhost:15672
- Usuário: rabbitmq
- Senha: rabbitmq

### MailCatcher
- SMTP: localhost:1025
- Web Interface: http://localhost:1080

### MinIO
- API: http://localhost:9000
- Console: http://localhost:9001
- Access Key: minioadmin
- Secret Key: minioadmin

### LocalStack
- Endpoint: http://localhost:4566
- Serviços: S3, DynamoDB, SQS, SNS, Lambda

## Interfaces Web

- **Adminer**: http://localhost:8080
- **RedisInsight**: http://localhost:8001
- **Mongo Express**: http://localhost:8081 (admin/admin)
- **Kibana**: http://localhost:5601
- **RabbitMQ Management**: http://localhost:15672
- **MinIO Console**: http://localhost:9001
- **MailCatcher**: http://localhost:1080

## Uso em Projetos

Para usar em seus projetos, você pode:

1. **Referência Externa**: Aponte suas aplicações para `localhost` nas portas correspondentes

2. **Docker Network**: Conecte seu projeto à rede `docker-utils-network`:
```yaml
# No docker-compose.yml do seu projeto
networks:
  default:
    external:
      name: docker-utils_docker-utils-network
```

3. **Extend**: Use este compose como base:
```yaml
# docker-compose.yml do seu projeto
version: '3.8'

services:
  app:
    build: .
    networks:
      - docker-utils_docker-utils-network
    external_links:
      - docker-utils-postgres:postgres
      - docker-utils-redis:redis

networks:
  docker-utils_docker-utils-network:
    external: true
```

## Dicas

- Use variáveis de ambiente para não expor senhas em produção
- Cada serviço tem health checks configurados
- Os dados são persistidos em volumes nomeados
- Para resetar um banco, remova o volume: `docker-compose down -v`
- Verifique os logs se algum serviço não iniciar: `docker-compose logs [serviço]`

## Requisitos

- Docker 20.10+
- Docker Compose 2.0+
- Mínimo 4GB RAM disponível (para todos os serviços)
- Espaço em disco para volumes

## Compatibilidade

Este projeto é **multiplataforma** e funciona em:
- ✅ **Windows** (Docker Desktop)
- ✅ **macOS** (Docker Desktop) 
- ✅ **Linux** (Docker Engine/Docker Desktop)

Todas as imagens Docker utilizadas são oficiais e suportam múltiplas arquiteturas (x86_64, ARM64).