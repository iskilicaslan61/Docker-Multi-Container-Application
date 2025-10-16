# Docker Office Hours - E-Commerce Product Catalog

## Purpose
This hands-on training is designed to reinforce Docker concepts learned in previous sessions by building a real-world multi-container application. We will implement a complete e-commerce product catalog system using Docker, Docker Compose, and best practices.

## Learning Outcomes

At the end of this hands-on training, you will be able to:

- Design and implement multi-container applications
- Use Docker Compose to orchestrate multiple services
- Implement container networking and service communication
- Configure persistent data storage with volumes
- Manage environment variables and application configuration
- Build production-ready Docker images
- Implement caching strategies with Redis
- Debug and troubleshoot containerized applications
- Apply Docker best practices and security principles

## Project Overview

### What We're Building

A **Product Catalog System** with the following features:
- View all products
- View single product details
- Add new products
- Update existing products
- Delete products
- Redis caching for improved performance

### Technology Stack

- **Frontend**: React (simple UI for product management)
- **Backend**: Flask (RESTful API)
- **Database**: PostgreSQL (persistent data storage)
- **Cache**: Redis (performance optimization)
- **Orchestration**: Docker Compose

## Architecture

```
                       AWS EC2-INSTANCE
┌─────────────────────────────────────────────────────────────┐
│                        Docker Bridge Network                │
│                                                             │
│  ┌──────────────┐      ┌──────────────┐                     │
│  │   Frontend   │      │   Backend    │                     │
│  │   (React)    │◄────►│   (Flask)    │                     │
│  │   Port 3000  │      │   Port 5000  │                     │
│  └──────────────┘      └───────┬──────┘                     │
│                                 │                           │
│                        ┌────────┴────────┐                  │
│                        │                 │                  │
│                 ┌──────▼──────┐   ┌─────▼──────┐            │
│                 │  PostgreSQL │   │   Redis    │            │
│                 │  (Database) │   │  (Cache)   │            │
│                 │  Port 5432  │   │  Port 6379 │            │
│                 └─────────────┘   └────────────┘            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Service Details

1. **Frontend Service**
   - Technology: React
   - Purpose: User interface for product management
   - Exposed Port: 3000
   - Dependencies: Backend API

2. **Backend Service**
   - Technology: Flask (Python)
   - Purpose: RESTful API for CRUD operations
   - Exposed Port: 5000
   - Dependencies: PostgreSQL, Redis
   - Features:
     - Product CRUD operations
     - Redis caching for GET requests
     - Database connection pooling
     - Error handling

3. **PostgreSQL Service**
   - Purpose: Persistent data storage
   - Internal Port: 5432 (not exposed to host)
   - Features:
     - Data persistence with volumes
     - Initial data seeding
     - Connection from backend only

4. **Redis Service**
   - Purpose: Caching layer
   - Internal Port: 6379 (not exposed to host)
   - Features:
     - Cache product listings
     - TTL (Time To Live) configuration
     - Cache invalidation on updates

## API Endpoints

| Method | Endpoint | Description | Cache |
|--------|----------|-------------|-------|
| GET | /api/products | Get all products | Yes |
| GET | /api/products/:id | Get single product | Yes |
| POST | /api/products | Create new product | Invalidates cache |
| PUT | /api/products/:id | Update product | Invalidates cache |
| DELETE | /api/products/:id | Delete product | Invalidates cache |
| GET | /api/health | Health check | No |

## Project Structure

```
docker_office_hours_new/
├── README.md                           # This file
├── docker-compose.yml                  # Multi-container orchestration
├── .env.example                        # Environment variables template
├── .gitignore                          # Git ignore file
│
├── backend/
│   ├── Dockerfile                      # Backend image definition
│   ├── requirements.txt                # Python dependencies
│   ├── app/
│   │   ├── __init__.py                # Flask app initialization
│   │   ├── main.py                    # Application entry point
│   │   ├── models.py                  # Database models
│   │   ├── routes.py                  # API routes
│   │   └── cache.py                   # Redis cache utilities
│
├── frontend/
│   ├── Dockerfile                      # Frontend image definition
│   ├── package.json                    # Node.js dependencies
│   ├── public/
│   │   └── index.html                 # HTML template
│   └── src/
│       ├── App.js                     # Main React component
│       ├── index.js                   # React entry point
│       ├── App.css                    # Styling
│       └── components/
│           ├── ProductList.js         # Product listing component
│           └── ProductForm.js         # Add/Edit product form
│
└── database/
    └── init.sql                        # Database initialization script
```

## Quick Start

### Prerequisites

- Docker installed
- Docker Compose installed
- Git (optional)

### Step 1: Clone or Navigate to Project

```bash
cd docker_office_hours_new
```

### Step 2: Create Environment File

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and update HOST_IP
# For localhost: HOST_IP=localhost
# For EC2: HOST_IP=<your-ec2-public-ip>
```

Example `.env` file content:
```bash
DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=postgres
HOST_IP=localhost
```

### Step 3: Build and Start Services

```bash
# Build all images
docker-compose build

# Start all services in detached mode
docker-compose up -d

# View logs
docker-compose logs -f
```

### Step 4: Access the Application

- **Frontend**: http://localhost:3000 (or http://<EC2-IP>:3000)
- **Backend API**: http://localhost:5000/api (or http://<EC2-IP>:5000/api)
- **Health Check**: http://localhost:5000/api/health

### Step 5: Test the Application

**Test Backend API:**
```bash
# Health check
curl http://localhost:5000/api/health

# Get all products (first time - from database)
curl http://localhost:5000/api/products

# Get all products (second time - from cache)
curl http://localhost:5000/api/products
```

**Test Frontend:**
- Open browser to http://localhost:3000
- Add, edit, and delete products
- Observe the cache indicator showing whether data comes from cache or database

## Detailed Setup Instructions

### For Local Development

1. **Create Environment File:**
```bash
cat > .env << 'EOF'
DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=postgres
HOST_IP=localhost
EOF
```

2. **Build and Run:**
```bash
docker-compose up --build
```

### For AWS EC2 Deployment

#### 1. Launch EC2 Instance

- AMI: Amazon Linux 2023
- Instance Type: t2.medium (minimum)
- Security Group Rules:

| Type        | Protocol | Port Range | Source      | Description |
|-------------|----------|------------|-------------|-------------|
| SSH         | TCP      | 22         | 0.0.0.0/0   | SSH access  |
| Custom TCP  | TCP      | 3000       | 0.0.0.0/0   | Frontend    |
| Custom TCP  | TCP      | 5000       | 0.0.0.0/0   | Backend API |

#### 2. Connect to Instance

```bash
ssh -i your-key.pem ec2-user@<your-ec2-public-ip>
```

#### 3. Install Docker and Docker Compose

```bash
# Update package manager
sudo dnf update -y

# Install Docker
sudo dnf install docker -y

# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker

# Add ec2-user to docker group
sudo usermod -a -G docker ec2-user
newgrp docker

# Verify Docker installation
docker --version

# Install Docker Compose
sudo curl -SL https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-linux-x86_64 -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Verify Docker Compose
docker-compose --version
```

#### 4. Deploy Application

```bash
# Create project directory
mkdir -p ~/ecommerce-docker
cd ~/ecommerce-docker

# Upload your project files or clone from git
# (Upload via scp or use git clone)

# Create .env file with EC2 public IP
cat > .env << 'EOF'
DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=postgres
HOST_IP=<YOUR-EC2-PUBLIC-IP>
EOF

# Build and start services
docker-compose build
docker-compose up -d

# View logs
docker-compose logs -f
```

## Docker Compose Commands

### Basic Operations

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose stop

# Restart all services
docker-compose restart

# Stop and remove containers
docker-compose down

# Stop and remove containers + volumes
docker-compose down -v

# Stop and remove containers + volumes + images
docker-compose down -v --rmi all
```

### Viewing Logs

```bash
# View all logs
docker-compose logs

# Follow logs (real-time)
docker-compose logs -f

# View logs for specific service
docker-compose logs backend
docker-compose logs -f frontend
```

### Service Management

```bash
# Rebuild specific service
docker-compose build backend
docker-compose up -d backend

# Restart specific service
docker-compose restart backend

# View service status
docker-compose ps

# Execute command in service
docker-compose exec backend python -c "print('Hello')"
docker-compose exec postgres psql -U postgres -d ecommerce
```

## Testing and Debugging

### API Testing with cURL

**1. Health Check:**
```bash
curl http://localhost:5000/api/health
```

**2. Get All Products:**
```bash
curl http://localhost:5000/api/products
```

**3. Get Single Product:**
```bash
curl http://localhost:5000/api/products/1
```

**4. Create Product:**
```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Product",
    "description": "This is a test product",
    "price": 99.99,
    "stock": 10
  }'
```

**5. Update Product:**
```bash
curl -X PUT http://localhost:5000/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Laptop",
    "description": "Updated description",
    "price": 1399.99,
    "stock": 12
  }'
```

**6. Delete Product:**
```bash
curl -X DELETE http://localhost:5000/api/products/11
```

### Cache Testing

```bash
# First request - from database
curl http://localhost:5000/api/products | grep source
# Output: "source": "database"

# Second request - from cache (faster!)
curl http://localhost:5000/api/products | grep source
# Output: "source": "cache"

# Create new product (invalidates cache)
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"New Item","description":"Test","price":25.00,"stock":5}'

# Next request - from database again
curl http://localhost:5000/api/products | grep source
# Output: "source": "database"
```

### Database Operations

```bash
# Access PostgreSQL CLI
docker-compose exec postgres psql -U postgres -d ecommerce

# Run SQL query
docker-compose exec postgres psql -U postgres -d ecommerce -c "SELECT * FROM products LIMIT 5;"

# Check table structure
docker-compose exec postgres psql -U postgres -d ecommerce -c "\d products"

# Count products
docker-compose exec postgres psql -U postgres -d ecommerce -c "SELECT COUNT(*) FROM products;"
```

### Redis Operations

```bash
# Check Redis connection
docker-compose exec redis redis-cli ping
# Output: PONG

# View all cached keys
docker-compose exec redis redis-cli KEYS "*"

# Check TTL of cached data
docker-compose exec redis redis-cli TTL "products:all"

# Clear all cache
docker-compose exec redis redis-cli FLUSHALL
```

### Common Issues and Solutions

#### Issue 1: Port Already in Use

**Symptoms:**
```
Error: Bind for 0.0.0.0:5000 failed: port is already allocated
```

**Solution:**
```bash
# Find process using the port
sudo lsof -i :5000

# Kill the process (replace PID)
kill -9 <PID>

# Or change port in docker-compose.yml
```

#### Issue 2: Backend Can't Connect to Database

**Symptoms:**
```
Error: Connection refused
```

**Solution:**
```bash
# Check if postgres is healthy
docker-compose ps postgres

# Check postgres logs
docker-compose logs postgres

# Verify database is ready
docker-compose exec postgres pg_isready -U postgres

# Check network connectivity
docker-compose exec backend ping postgres
```

#### Issue 3: Frontend Can't Reach Backend

**Symptoms:**
```
Failed to fetch
```

**Solution:**
```bash
# Check HOST_IP in .env file
cat .env

# Rebuild frontend with correct HOST_IP
docker-compose build frontend
docker-compose up -d frontend

# Test backend from host
curl http://localhost:5000/api/health
```

#### Issue 4: Changes Not Reflected

**Solution:**
```bash
# Rebuild and recreate containers
docker-compose build
docker-compose up -d --force-recreate
```

## Understanding the Caching Strategy

### How Redis Caching Works

**1. TTL (Time To Live): 5 minutes**
- Cached data automatically expires after 5 minutes (300 seconds)
- First request fetches from PostgreSQL and stores in Redis
- Subsequent requests within 5 minutes are served from Redis (much faster!)
- After 5 minutes, cache expires and next request fetches fresh data
- Example: If you fetch products at 2:00 PM, Redis serves it instantly until 2:05 PM

**2. Cache Invalidation on Write Operations**
- When you CREATE, UPDATE, or DELETE a product, the cache is immediately cleared
- This ensures users always see the most up-to-date data after changes
- Without invalidation, users might see old data for up to 5 minutes
- Example: Add new product → cache cleared → next GET request fetches fresh data

**3. Separate Cache Keys**
- `products:all` - stores the complete list of all products
- `product:1`, `product:2`, etc. - stores individual product details
- Separate keys allow independent caching and invalidation

## Production Best Practices

### 1. Security

**Use Strong Passwords:**
```bash
# Generate strong password
openssl rand -base64 32

# Update .env
DB_PASSWORD=<generated-strong-password>
```

**Don't Commit Secrets:**
- Never commit `.env` file to git
- Use `.env.example` as a template
- Use secrets management in production (AWS Secrets Manager, HashiCorp Vault)

**Run as Non-Root User:**
Add to Dockerfiles:
```dockerfile
RUN adduser -D appuser
USER appuser
```

### 2. Resource Limits

Add to `docker-compose.yml`:
```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
```

### 3. Logging Configuration

```yaml
services:
  backend:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### 4. Health Checks

Already configured in `docker-compose.yml` for all services!

### 5. Backup Strategy

**Backup Database:**
```bash
# Create backup
docker-compose exec postgres pg_dump -U postgres ecommerce > backup_$(date +%Y%m%d).sql

# Restore backup
cat backup_20241016.sql | docker-compose exec -T postgres psql -U postgres ecommerce
```

**Backup Docker Volume:**
```bash
docker run --rm \
  -v ecommerce_postgres_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/postgres-backup.tar.gz /data
```

### 6. Monitoring

Consider adding monitoring stack:
- Prometheus for metrics
- Grafana for visualization
- ELK stack for log aggregation

### 7. SSL/TLS

For production, use NGINX reverse proxy with SSL:
```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
```

## Next Steps and Learning Resources

### Practice Exercises

1. **Add user authentication to the API**
2. **Implement image upload for products**
3. **Add pagination to product listing**
4. **Implement search functionality**
5. **Add shopping cart feature**
6. **Create order management system**

### Advanced Topics to Explore

- Docker Swarm for orchestration
- Kubernetes basics
- CI/CD with GitHub Actions
- Container security scanning
- Multi-stage builds optimization
- Service mesh (Istio, Linkerd)

### Useful Resources

- **Docker Documentation**: https://docs.docker.com
- **Docker Compose Reference**: https://docs.docker.com/compose/compose-file/
- **Best Practices**: https://docs.docker.com/develop/dev-best-practices/
- **Security**: https://docs.docker.com/engine/security/
- **Kubernetes**: https://kubernetes.io/docs/tutorials/

## Troubleshooting Quick Reference

| Issue | Command | Solution |
|-------|---------|----------|
| Container won't start | `docker-compose logs <service>` | Check logs for errors |
| Port already in use | `sudo lsof -i :<port>` | Kill process or change port |
| Database connection error | `docker-compose exec postgres pg_isready` | Ensure DB is healthy |
| Cache not working | `docker-compose exec redis redis-cli ping` | Verify Redis is running |
| Changes not reflected | `docker-compose build && docker-compose up -d` | Rebuild and recreate |
| Out of disk space | `docker system df` | Check space, prune if needed |
| Network issues | `docker-compose exec <service> ping <other>` | Test connectivity |

## Cleanup

When you're done with the project:

```bash
# Stop and remove containers
docker-compose down

# Remove containers and volumes
docker-compose down -v

# Remove everything including images
docker-compose down -v --rmi all

# Clean up Docker system
docker system prune -a --volumes
```

## Contributing

Feel free to fork this project and add your own features!

## License

This project is for educational purposes.

---

**Happy Dockerizing! 🐳**

## Support

If you encounter any issues or have questions, please:
1. Check the troubleshooting section
2. Review the Docker logs
3. Consult the official Docker documentation
4. Ask your instructor or peers

---

**Project completed as part of Docker Office Hours Training**

