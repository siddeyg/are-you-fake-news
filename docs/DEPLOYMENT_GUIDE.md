# Deployment Guide

This guide provides step-by-step instructions for deploying the Are You Fake News application in various environments.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Local Development Setup](#local-development-setup)
3. [Docker Compose Deployment](#docker-compose-deployment)
4. [Kubernetes Deployment](#kubernetes-deployment)
5. [AWS Lambda Functions](#aws-lambda-functions)
6. [Environment Variables](#environment-variables)
7. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Software

- **Docker**: Version 20.10+
- **Docker Compose**: Version 1.29+
- **Python**: Version 3.6+ (3.10+ recommended)
- **MongoDB**: Version 4.0+
- **Git**: For cloning the repository

### Optional Software

- **Kubernetes**: Version 1.20+ (for K8s deployment)
- **kubectl**: Kubernetes CLI tool
- **AWS CLI**: For managing Lambda functions
- **Google Cloud SDK**: For GCS integration

### System Requirements

**Minimum**:
- 4 GB RAM
- 2 CPU cores
- 10 GB disk space

**Recommended**:
- 8 GB RAM
- 4 CPU cores
- 20 GB disk space
- SSD storage

---

## Local Development Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/are-you-fake-news.git
cd are-you-fake-news
```

### 2. Install Python Dependencies

Each service has its own `requirements.txt`:

```bash
# Web service
cd docker/web
pip install -r requirements.txt

# Control flow service
cd ../control_flow
pip install -r requirements.txt

# Predict service
cd ../predict
pip install -r requirements.txt

# Plotter service
cd ../plotter
pip install -r requirements.txt

# Gather data service
cd ../gather_data
pip install -r requirements.txt
```

### 3. Start MongoDB

```bash
# Using Docker
docker run -d -p 27017:27017 --name mongodb mongo:4.0

# Or using local installation
mongod --dbpath /path/to/data/db
```

### 4. Prepare Model Files

Ensure model files are present in `docker/predict/`:
- `model.h5` (trained model weights)
- `lookup.json` (vocabulary mapping)

If missing, you'll need to train the model first (see Training section).

### 5. Run Services Individually

```bash
# Web service
cd docker/web
python app.py

# Control flow service
cd docker/control_flow
python lambda_function.py

# Predict service
cd docker/predict
python lambda_function.py

# Plotter service
cd docker/plotter
python main.py
```

### 6. Access the Application

Open browser to: `http://localhost:7007`

---

## Docker Compose Deployment

Docker Compose is the recommended method for development and testing.

### 1. Build Images

```bash
cd docker
docker-compose build
```

This builds Docker images for all services:
- `web`
- `ayfn-api` (control flow)
- `nlp` (predict)
- `plotter`
- `db` (MongoDB)

### 2. Start Services

```bash
docker-compose up -d
```

This starts all containers in detached mode.

### 3. Verify Services

```bash
# Check container status
docker-compose ps

# Should show:
# web         Up      0.0.0.0:7007->7007/tcp
# ayfn-api    Up      0.0.0.0:3333->3333/tcp
# nlp         Up      5000/tcp
# plotter     Up      5000/tcp
# db          Up      27017/tcp
```

### 4. View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f web
docker-compose logs -f ayfn-api
docker-compose logs -f nlp
```

### 5. Stop Services

```bash
# Stop containers
docker-compose stop

# Stop and remove containers
docker-compose down

# Stop, remove containers, and delete volumes
docker-compose down -v
```

### Docker Compose Configuration

The `docker-compose.yaml` file defines:

```yaml
version: '3'

services:
  web:
    build: ./web
    ports:
      - "7007:7007"
    links:
      - ayfn-api
      - plotter
      - db
    volumes:
      - plotterplots:/plotterplots

  ayfn-api:
    build: ./control_flow
    ports:
      - "3333:3333"
    links:
      - nlp
      - db

  nlp:
    build: ./predict
    ports:
      - "5000"

  plotter:
    build: ./plotter
    volumes:
      - plotterplots:/plotterplots

  db:
    image: mongo:4.0
    volumes:
      - mongodbdata:/data/db

volumes:
  mongodbdata:
  plotterplots:
```

---

## Kubernetes Deployment

For production deployments, Kubernetes provides scalability and high availability.

### 1. Prerequisites

Ensure you have:
- Kubernetes cluster running
- `kubectl` configured to access cluster
- Persistent volume provisioner (for MongoDB)

### 2. Apply Kubernetes Manifests

```bash
cd docker/yaml
kubectl apply -f .
```

This creates:
- Deployments: `web`, `ayfn-api`, `nlp`, `plotter`, `db`
- Services: `web-service`, `ayfn-api-service`, `nlp-service`, `plotter-service`, `db-service`
- PersistentVolumeClaim: `db-claim0`

### 3. Verify Deployments

```bash
# Check pods
kubectl get pods

# Check services
kubectl get services

# Check persistent volumes
kubectl get pvc
```

### 4. Access the Application

```bash
# Port forward to access locally
kubectl port-forward service/web-service 7007:7007

# Or expose via LoadBalancer (cloud providers)
kubectl expose deployment web --type=LoadBalancer --port=7007
```

### 5. Scale Services

```bash
# Scale web service to 3 replicas
kubectl scale deployment web --replicas=3

# Scale predict service to 5 replicas
kubectl scale deployment nlp --replicas=5
```

### 6. Update Deployments

```bash
# Update image
kubectl set image deployment/web web=myregistry/web:v2

# Or apply updated YAML
kubectl apply -f web-deployment.yaml
```

### 7. View Logs

```bash
# Logs from specific pod
kubectl logs <pod-name>

# Logs from deployment
kubectl logs deployment/web

# Follow logs
kubectl logs -f deployment/ayfn-api
```

### Kubernetes Resource Specifications

#### Web Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: web:latest
        ports:
        - containerPort: 7007
        env:
        - name: DB_PORT_27017_TCP_ADDR
          value: "db-service"
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 7007
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 7007
          initialDelaySeconds: 10
          periodSeconds: 5
```

#### MongoDB StatefulSet (Recommended)

For production, use StatefulSet instead of Deployment:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongodb
spec:
  serviceName: "mongodb"
  replicas: 3
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo:4.0
        ports:
        - containerPort: 27017
        volumeMounts:
        - name: mongodb-data
          mountPath: /data/db
  volumeClaimTemplates:
  - metadata:
      name: mongodb-data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 10Gi
```

---

## AWS Lambda Functions

The project uses AWS Lambda for article scraping and text extraction.

### Scraper Lambda Function

**Function Name**: `scraper`

**Runtime**: Python 3.9

**Handler**: `lambda_function.lambda_handler`

**Memory**: 512 MB

**Timeout**: 60 seconds

**Code**:
```python
import newspaper

def lambda_handler(event, context):
    url = event['body']
    paper = newspaper.build(url, memoize_articles=False)
    article_urls = [article.url for article in paper.articles[:100]]
    return {
        'statusCode': 200,
        'body': json.dumps(article_urls)
    }
```

**Dependencies** (in Lambda layer):
- newspaper3k
- beautifulsoup4
- requests
- lxml

### Meta Scraper Lambda Function

**Function Name**: `meta_scraper`

**Runtime**: Python 3.9

**Handler**: `lambda_function.lambda_handler`

**Memory**: 1024 MB

**Timeout**: 300 seconds

**Code**:
```python
import newspaper
from multiprocessing.dummy import Pool

def scrape_article(url):
    try:
        article = newspaper.Article(url)
        article.download()
        article.parse()
        return {url: article.text}
    except:
        return {url: None}

def lambda_handler(event, context):
    urls = json.loads(event['body'])

    with Pool(50) as pool:
        results = pool.map(scrape_article, urls)

    combined = {}
    for result in results:
        combined.update(result)

    return {
        'statusCode': 200,
        'body': json.dumps(combined)
    }
```

### Deployment with AWS SAM

Create `template.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  ScraperFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: scraper/
      Handler: lambda_function.lambda_handler
      Runtime: python3.9
      MemorySize: 512
      Timeout: 60
      Events:
        ScraperAPI:
          Type: Api
          Properties:
            Path: /scraper
            Method: put

  MetaScraperFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: meta_scraper/
      Handler: lambda_function.lambda_handler
      Runtime: python3.9
      MemorySize: 1024
      Timeout: 300
      Events:
        MetaScraperAPI:
          Type: Api
          Properties:
            Path: /meta_scraper
            Method: put
```

Deploy:
```bash
sam build
sam deploy --guided
```

---

## Environment Variables

### Web Service

```bash
DB_PORT_27017_TCP_ADDR=localhost  # MongoDB host
LOG_LEVEL=INFO                     # Logging level
SECRET_KEY=your-secret-key         # Flask secret key
```

### Control Flow Service

```bash
DB_PORT_27017_TCP_ADDR=localhost
LOG_LEVEL=INFO
SCRAPE_API_URL=https://...         # Lambda scraper URL
META_SCRAPER_URL=https://...       # Lambda meta scraper URL
NLP_API_URL=http://nlp:5000        # Predict service URL
```

### Predict Service

```bash
LOG_LEVEL=INFO
MODEL_PATH=/app/model.h5           # Path to model file
LOOKUP_PATH=/app/lookup.json       # Path to vocabulary
TF_CPP_MIN_LOG_LEVEL=2             # TensorFlow verbosity
```

### Plotter Service

```bash
LOG_LEVEL=INFO
PLOT_OUTPUT_DIR=/plotterplots      # Output directory
GCS_BUCKET=your-bucket             # Google Cloud Storage bucket (optional)
```

### Setting Environment Variables

**Docker Compose**:
```yaml
services:
  web:
    environment:
      - LOG_LEVEL=DEBUG
      - SECRET_KEY=${SECRET_KEY}
```

**Kubernetes**:
```yaml
env:
- name: LOG_LEVEL
  value: "INFO"
- name: SECRET_KEY
  valueFrom:
    secretKeyRef:
      name: app-secrets
      key: secret-key
```

---

## Training the Model

If you need to train the model from scratch:

### 1. Gather Training Data

```bash
cd docker/gather_data
python webcrawler.py
```

This scrapes articles from labeled sources and stores them in MongoDB.

**Expected Duration**: 6-12 hours for ~3000 sources

### 2. Train Model

```bash
cd docker/train
python CNN_train_pred.py
```

This:
1. Loads articles from MongoDB
2. Vectorizes text
3. Trains CNN model
4. Saves `model.h5` and `lookup.json`

**Expected Duration**: 2-4 hours on GPU, 12-24 hours on CPU

**Hardware Requirements**:
- 16 GB RAM minimum
- GPU recommended (NVIDIA with CUDA support)
- 50 GB disk space for data

### 3. Deploy Model

Copy trained files to predict service:

```bash
cp model.h5 ../predict/
cp lookup.json ../predict/
```

Then rebuild and restart the predict service.

---

## Troubleshooting

### Common Issues

#### 1. MongoDB Connection Error

**Symptom**: `pymongo.errors.ServerSelectionTimeoutError`

**Solution**:
```bash
# Verify MongoDB is running
docker ps | grep mongo

# Check connectivity
telnet localhost 27017

# Verify environment variable
echo $DB_PORT_27017_TCP_ADDR
```

#### 2. Model File Not Found

**Symptom**: `FileNotFoundError: model.h5`

**Solution**:
```bash
# Verify model file exists
ls -lh docker/predict/model.h5

# If missing, train model or download pre-trained
cd docker/train
python CNN_train_pred.py
```

#### 3. AWS Lambda Timeout

**Symptom**: Requests to Lambda fail after 60 seconds

**Solution**:
- Increase Lambda timeout to 300 seconds
- Reduce number of articles processed (currently 100)
- Use Lambda reserved concurrency

#### 4. Out of Memory

**Symptom**: Container killed due to OOM

**Solution**:
```bash
# Increase Docker memory limit
docker-compose up -d --scale nlp=2

# Or in Kubernetes, increase resource limits
kubectl set resources deployment nlp -c=nlp --limits=memory=2Gi
```

#### 5. Port Already in Use

**Symptom**: `Address already in use`

**Solution**:
```bash
# Find process using port
lsof -i :7007

# Kill process
kill -9 <PID>

# Or change port in docker-compose.yaml
ports:
  - "7008:7007"
```

### Debug Mode

Enable debug logging:

```bash
# Set environment variable
export LOG_LEVEL=DEBUG

# Or in docker-compose.yaml
environment:
  - LOG_LEVEL=DEBUG
```

### Health Checks

Check service health:

```bash
# Web service
curl http://localhost:7007/health

# Control flow
curl http://localhost:3333/health

# MongoDB
mongo --eval "db.adminCommand('ping')"
```

*(Note: Health endpoints need to be implemented - see BUGS_AND_ISSUES.md)*

---

## Performance Tuning

### MongoDB Indexing

```javascript
// Connect to MongoDB
use newscraper

// Create indexes
db.queries.createIndex({ "TLD": 1 })
db.queries.createIndex({ "articles.url": 1 })
db.cache.createIndex({ "url": 1 }, { unique: true })
db.articles.createIndex({ "url": 1 }, { unique: true })
db.articles.createIndex({ "flags": 1 })
```

### Nginx Reverse Proxy

For production, use Nginx as reverse proxy:

```nginx
upstream web {
    server web1:7007;
    server web2:7007;
    server web3:7007;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://web;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /static {
        alias /app/static;
        expires 30d;
    }
}
```

### Caching with Redis

Add Redis for faster caching:

```yaml
services:
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
```

Update code to use Redis instead of MongoDB for cache.

---

## Monitoring

### Prometheus + Grafana

Add monitoring stack:

```yaml
services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
```

### Application Metrics

Instrument code with Prometheus client:

```python
from prometheus_client import Counter, Histogram, start_http_server

# Define metrics
requests_total = Counter('requests_total', 'Total requests')
request_duration = Histogram('request_duration_seconds', 'Request duration')

# Use in code
requests_total.inc()
with request_duration.time():
    process_request()
```

---

## Backup and Recovery

### MongoDB Backup

```bash
# Backup
mongodump --out /backup/$(date +%Y%m%d)

# Restore
mongorestore /backup/20231215
```

### Automated Backups

```bash
#!/bin/bash
# backup.sh

BACKUP_DIR=/backups
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup
docker exec mongodb mongodump --out /tmp/backup

# Copy from container
docker cp mongodb:/tmp/backup $BACKUP_DIR/$DATE

# Compress
tar -czf $BACKUP_DIR/$DATE.tar.gz $BACKUP_DIR/$DATE
rm -rf $BACKUP_DIR/$DATE

# Upload to S3
aws s3 cp $BACKUP_DIR/$DATE.tar.gz s3://my-backups/mongodb/

# Cleanup old backups (keep last 7 days)
find $BACKUP_DIR -mtime +7 -delete
```

Run daily via cron:
```
0 2 * * * /path/to/backup.sh
```

---

## Security Hardening

See BUGS_AND_ISSUES.md for detailed security recommendations. Key steps:

1. Update all dependencies to latest versions
2. Remove eval() usage
3. Disable Flask debug mode
4. Use strong secret keys
5. Implement input validation
6. Add rate limiting
7. Use HTTPS/TLS
8. Implement authentication
9. Regular security audits
10. Monitor logs for suspicious activity
