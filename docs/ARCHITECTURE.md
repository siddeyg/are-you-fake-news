# System Architecture Documentation

## Architectural Overview

Are You Fake News follows a **microservices architecture pattern**, where the system is decomposed into seven independently deployable services that communicate via HTTP APIs. This design provides modularity, scalability, and fault isolation.

## Architecture Diagram

```
┌─────────────┐
│    User     │
└──────┬──────┘
       │
       ▼
┌─────────────────────┐
│   Web Service       │  (Flask Frontend)
│   Port: 7007        │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ Control Flow API    │  (Request Orchestrator)
│   Port: 3333        │
└──────┬──────────────┘
       │
       ├──────────────────┐
       │                  │
       ▼                  ▼
┌─────────────┐    ┌─────────────┐
│  Predict    │    │  Plotter    │
│  Service    │    │  Service    │
│  Port: 5000 │    │  Port: 5000 │
└──────┬──────┘    └──────┬──────┘
       │                  │
       └────────┬─────────┘
                ▼
        ┌───────────────┐
        │   MongoDB     │
        │   Port: 27017 │
        └───────────────┘
                ▲
                │
        ┌───────┴────────┐
        │  Gather Data   │  (Training Pipeline)
        │  Service       │
        └────────────────┘
```

## Service Descriptions

### 1. Web Service

**Location**: `docker/web/`
**Port**: 7007
**Technology**: Flask

#### Responsibilities:
- Serves HTML/CSS frontend to users
- Handles form input validation
- Routes user requests to Control Flow API
- Displays results and visualizations
- Logs user sessions to MongoDB

#### Key Files:
- `app.py`: Main Flask application
- `webserver_get.py`: Request processing logic
- `mongo_ip.py`: IP address logging
- `templates/`: HTML templates
- `static/`: CSS stylesheets

#### API Endpoints:
- `GET /`: Homepage with URL submission form
- `POST /`: Processes user-submitted URL

### 2. Control Flow Service

**Location**: `docker/control_flow/`
**Port**: 3333
**Technology**: Flask

#### Responsibilities:
- Acts as the central orchestrator for all requests
- Manages article discovery via web scraping
- Coordinates communication between services
- Implements caching logic
- Filters and deduplicates article URLs
- Calls AWS Lambda for article text extraction

#### Key Files:
- `lambda_function.py`: Main API server
- `webserver_get.py`: Core processing logic
- `mongo_query_results.py`: Database operations
- `helpers.py`: Utility functions

#### API Endpoints:
- `POST /`: Main endpoint receiving URL from web service

#### External Dependencies:
- AWS Lambda scraper endpoint (article discovery)
- AWS Lambda meta_scraper endpoint (text extraction)

### 3. Predict Service (NLP)

**Location**: `docker/predict/`
**Port**: 5000
**Technology**: TensorFlow, Keras

#### Responsibilities:
- Loads pre-trained CNN model
- Vectorizes article text using learned vocabulary
- Performs multi-label classification
- Returns probability scores for all 17 labels

#### Key Files:
- `lambda_function.py`: Flask API server
- `cnn_predict.py`: Model loading and inference
- `model.h5`: Pre-trained model weights
- `lookup.json`: Vocabulary mapping

#### API Endpoints:
- `POST /`: Accepts dictionary of {url: text} and returns predictions

#### Model Details:
- **Architecture**: Convolutional Neural Network (CNN)
- **Input Shape**: (None, 2000) - variable batch size, 2000-dim vectors
- **Output**: 17 probability scores (one per label)
- **Vocabulary Size**: ~20,000 words

### 4. Plotter Service

**Location**: `docker/plotter/`
**Port**: 5000
**Technology**: Matplotlib, Flask

#### Responsibilities:
- Generates three visualization charts:
  1. Political Bias Spectrum
  2. Accuracy Assessment
  3. Content Characteristics
- Saves plots to shared volume
- Optionally uploads to Google Cloud Storage

#### Key Files:
- `main.py`: Flask API and plotting logic
- `helpers.py`: Utility functions

#### API Endpoints:
- `POST /`: Receives scores and generates plots

#### Output:
- Saves PNG images to `/plotterplots/` volume
- Optional GCS upload via gcsfuse mount

### 5. MongoDB Service

**Location**: `docker/mongodb/`
**Port**: 27017
**Technology**: MongoDB

#### Responsibilities:
- Stores raw article text and metadata
- Caches user queries and results
- Maintains source lists with bias labels
- Logs user IP addresses and timestamps

#### Key Collections:

**articles**
- Raw article text from training data
- Fields: text, title, url, source, flags

**queries**
- User query results and predictions
- Fields: TLD, articles, scores, timestamps

**cache**
- Recently analyzed websites
- Fields: url, last_access

**all_sources**
- Master list of ~3000 news sources
- Fields: url, Category (bias labels)

**media_bias**
- MediaBiasFactCheck.com data

**opensources**
- OpenSources.co data

**source_logs**
- Metadata from crawling sessions

### 6. Gather Data Service

**Location**: `docker/gather_data/`
**Technology**: Newspaper3k, BeautifulSoup

#### Responsibilities:
- Scrapes articles from labeled news sources
- Filters articles by language (English) and length (200+ words)
- Stores articles with bias labels in MongoDB
- Aggregates data from OpenSources.co and MediaBiasFactCheck.com

#### Key Files:
- `webcrawler.py`: Main scraping logic
- `mongo_driver.py`: Database interface
- `combine_sources.py`: Merges OpenSources and MBFC data
- `get_data_media_bias.py`: Scrapes MediaBiasFactCheck.com
- `helpers.py`: Utility functions

#### Data Sources:
1. **OpenSources.co**: JSON database of news sources
2. **MediaBiasFactCheck.com**: Web scraping of bias ratings

#### Process:
1. Fetch source lists from external databases
2. For each source, use Newspaper library to build article list
3. Download and parse articles in parallel (thread pool)
4. Filter by language detection and word count
5. Store in MongoDB with bias labels

### 7. Train Service

**Location**: `docker/train/`
**Technology**: TensorFlow, Keras

#### Responsibilities:
- Retrieves labeled articles from MongoDB
- Vectorizes text using Keras Tokenizer
- Trains CNN model with multi-label classification
- Exports model weights (H5) and vocabulary (JSON)

#### Key Files:
- `CNN_train_pred.py`: Main training script
- `helpers_nlp.py`: Text preprocessing
- `mongo_query_results.py`: Database queries

#### Training Pipeline:
1. Load articles from MongoDB
2. Preprocess text (lowercase, remove punctuation)
3. Tokenize and pad sequences to length 2000
4. Create multi-label target matrix (17 dimensions)
5. Train CNN model with binary cross-entropy loss
6. Save model.h5 and lookup.json

## Communication Flow

### Request Processing Flow

```
User submits URL
    │
    ▼
Web Service validates URL
    │
    ▼
Control Flow API checks cache
    │
    ├─── Cache HIT ──→ Retrieve from MongoDB
    │
    └─── Cache MISS ──┐
                      │
                      ▼
              Spider website for article URLs
                      │
                      ▼
              Call AWS Lambda meta_scraper
                      │
                      ▼
              Filter already-processed URLs
                      │
                      ▼
              Send text to Predict Service
                      │
                      ▼
              Receive predictions
                      │
                      ▼
              Store results in MongoDB
                      │
                      ▼
              Send scores to Plotter
                      │
                      ▼
              Generate visualization
                      │
                      ▼
              Return results to Web Service
                      │
                      ▼
              Display to user
```

## Data Flow

### Training Data Pipeline

```
OpenSources.co + MediaBiasFactCheck.com
            │
            ▼
    Combine and standardize labels
            │
            ▼
    Store source list in MongoDB
            │
            ▼
    Gather Data Service scrapes articles
            │
            ▼
    Filter: English, 200+ words
            │
            ▼
    Store in MongoDB with labels
            │
            ▼
    Train Service retrieves articles
            │
            ▼
    Vectorize text → CNN training
            │
            ▼
    Export model.h5 and lookup.json
            │
            ▼
    Predict Service loads for inference
```

## Network Architecture

### Docker Compose Networking

Services communicate via Docker's internal DNS:
- `web` → `http://ayfn-api:3333`
- `ayfn-api` → `http://nlp:5000`
- `ayfn-api` → `http://plotter:5000`
- All services → `mongodb://db:27017`

### Kubernetes Networking

Each service has a ClusterIP service:
- `web-service` → `ayfn-api-service`
- `ayfn-api-service` → `nlp-service`
- `ayfn-api-service` → `plotter-service`
- All → `db-service`

## Storage Architecture

### Persistent Volumes

**MongoDB Data**
- Volume: `mongodbdata`
- Mount: `/data/db` inside MongoDB container
- Purpose: Persist article database across container restarts

**Plotter Output**
- Volume: `plotterplots`
- Mount: `/plotterplots` in plotter and web containers
- Purpose: Share generated PNG files between services

**Optional: Google Cloud Storage**
- gcsfuse mount in web deployment
- Stores plots in cloud for distributed access

## Scalability Considerations

### Horizontal Scaling

**Stateless Services** (can scale easily):
- Web Service
- Control Flow Service
- Predict Service
- Plotter Service

**Stateful Services** (require coordination):
- MongoDB (use replica sets)

### Bottlenecks

1. **MongoDB Write Throughput**: Single instance limits concurrent writes
2. **Model Inference**: CPU-bound, benefits from more replicas
3. **External APIs**: AWS Lambda rate limits

### Optimization Strategies

1. **Caching**: 5-hour TTL reduces redundant processing
2. **Batch Processing**: Process up to 100 articles per request
3. **Thread Pooling**: Parallel article downloads
4. **Connection Pooling**: Reuse MongoDB connections
5. **Model Loading**: Load once at startup, not per request

## Security Architecture

### Current Security Posture

**Vulnerabilities Identified**:
1. Flask debug mode enabled in production
2. Use of `eval()` for parsing data
3. Weak secret key generation
4. No input validation on URLs
5. Deprecated dependencies with known CVEs

**Recommendations**:
See SECURITY.md for detailed security improvements.

## Monitoring and Observability

### Logging

All services use Python's logging module with configuration from `logging.ini`:
- File Handler: Writes to local log files
- Stream Handler: Outputs to stdout (captured by Docker)
- Log Levels: Configurable via `LOG_LEVEL` environment variable

### Health Checks

Currently missing proper health checks. Recommended additions:
- `/health` endpoint for each service
- Kubernetes liveness and readiness probes
- MongoDB connection checks

## Deployment Architecture

### Docker Compose (Development)

```yaml
services:
  web, ayfn-api, db, nlp, plotter
networks:
  default (bridge)
volumes:
  mongodbdata, plotterplots
```

### Kubernetes (Production)

- Deployments for each service
- ClusterIP services for internal communication
- PersistentVolumeClaim for MongoDB
- Optional: Ingress for web service
- Optional: HorizontalPodAutoscaler for auto-scaling

## Future Architecture Improvements

1. **API Gateway**: Add Kong/NGINX for rate limiting and authentication
2. **Message Queue**: Use RabbitMQ/Kafka for async processing
3. **Caching Layer**: Add Redis for faster cache lookups
4. **CDN**: Serve static assets and plots from CDN
5. **Monitoring**: Add Prometheus + Grafana
6. **Tracing**: Implement distributed tracing with Jaeger
7. **Service Mesh**: Consider Istio for advanced traffic management
