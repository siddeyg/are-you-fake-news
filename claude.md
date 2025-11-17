# Claude.md - Project Context for AI Assistants

This file provides context about the "Are You Fake News" project for AI assistants like Claude.

## Quick Summary

**Are You Fake News** is a fake news detection system that analyzes news websites using NLP and deep learning to classify them across 17 bias/accuracy labels. It's built with Python microservices, Flask, TensorFlow, and MongoDB.

## Project Purpose

Provides real-time bias and accuracy assessment of news websites by:
1. Scraping recent articles from a submitted URL
2. Running text through a trained CNN model
3. Outputting probability scores for political bias, accuracy, and content type
4. Visualizing results with matplotlib charts

## Architecture

**Microservices Pattern** with 7 components:
- **Web** (Flask): User-facing frontend on port 7007
- **Control Flow** (Flask): Request orchestrator on port 3333
- **Predict** (TensorFlow): NLP inference engine on port 5000
- **Plotter** (Matplotlib): Chart generator on port 5000
- **Gather Data**: Web crawler for training data
- **Train**: CNN model training pipeline
- **MongoDB**: Primary data store on port 27017

**Communication**: REST APIs with JSON payloads
**Deployment**: Docker Compose or Kubernetes
**External**: AWS Lambda for article scraping

## Technology Stack

| Category | Technology | Version |
|----------|-----------|---------|
| Language | Python | 3.6 (OUTDATED) |
| Web | Flask | 0.12.2 (OUTDATED) |
| ML | TensorFlow | 1.5.0 (OUTDATED) |
| ML | Keras | 2.x |
| DB | MongoDB | 4.0 |
| NLP | NLTK, Newspaper3k | - |
| Deploy | Docker, Kubernetes | - |
| Cloud | AWS Lambda, S3, GCS | - |

## Key File Locations

```
are-you-fake-news/
├── docker/
│   ├── web/
│   │   ├── app.py                    # Main Flask web server
│   │   └── webserver_get.py          # Request processing logic
│   ├── control_flow/
│   │   ├── lambda_function.py        # API orchestrator
│   │   ├── webserver_get.py          # Core business logic
│   │   └── mongo_query_results.py    # Database operations
│   ├── predict/
│   │   ├── lambda_function.py        # NLP API server
│   │   ├── cnn_predict.py            # Model inference
│   │   ├── model.h5                  # Trained CNN weights
│   │   └── lookup.json               # Vocabulary mapping
│   ├── plotter/
│   │   └── main.py                   # Chart generation
│   ├── gather_data/
│   │   ├── webcrawler.py             # Article scraper
│   │   └── combine_sources.py        # Data aggregation
│   ├── train/
│   │   └── CNN_train_pred.py         # Model training
│   └── docker-compose.yaml           # Service orchestration
└── docs/                             # Comprehensive documentation
    ├── PROJECT_OVERVIEW.md
    ├── ARCHITECTURE.md
    ├── BUGS_AND_ISSUES.md
    ├── API_REFERENCE.md
    └── DEPLOYMENT_GUIDE.md
```

## Classification Labels (17 total)

### Political Bias (7)
extreme left, left, left-center, center, right-center, right, extreme right

### Accuracy (4)
very high, high, mixed, low

### Content Type (6)
fake news, propaganda, satire, conspiracy, hate, pro-science

## Data Flow

```
User → Web → Control Flow → AWS Lambda (scrape) → Predict (NLP) → MongoDB
                          ↓
                       Plotter → Visualization
```

## Critical Issues to Know

### Security Vulnerabilities (MUST FIX)
1. **eval() usage** in `webserver_get.py:129` (CRITICAL CODE INJECTION)
2. **Flask debug=True** in production (CRITICAL)
3. **Weak secret key** generation (HIGH)
4. **No input validation** on URLs (HIGH)

### Logic Bugs
1. **Exception syntax error**: `except IndexError or KeyError:` should be `except (IndexError, KeyError):`
2. **URL validation bug**: `if 'http://' or 'https://' not in url:` incorrect logic
3. **Cache timestamp bug**: Updates timestamp on check instead of completion

### Outdated Dependencies
- Python 3.6 (EOL 2021) → needs 3.10+
- TensorFlow 1.5.0 (2018) → needs 2.x
- Flask 0.12.2 (2017) → needs 2.x
- PyMongo deprecated methods (update/remove/insert)

**See**: `docs/BUGS_AND_ISSUES.md` for complete details

## Common Development Tasks

### Run locally with Docker Compose
```bash
cd docker
docker-compose up
```
Access at: http://localhost:7007

### Run tests
```bash
pytest docker/predict/test_api.py
pytest docker/train/test_mongo_query_results.py
```

### Train new model
```bash
cd docker/gather_data
python webcrawler.py  # Collect training data (6-12 hours)

cd ../train
python CNN_train_pred.py  # Train model (2-4 hours on GPU)
```

### Check logs
```bash
docker-compose logs -f web
docker-compose logs -f ayfn-api
```

## Model Details

**Architecture**: Convolutional Neural Network (CNN)
**Input**: Text vectorized to 2000-dimension sequences
**Output**: 17 probability scores (0.0 to 1.0)
**Training Data**: ~3000 labeled news sources from OpenSources.co + MediaBiasFactCheck.com
**Framework**: Keras with TensorFlow backend
**Files**: model.h5 (6MB weights), lookup.json (vocabulary)

## MongoDB Collections

- **articles**: Raw article text with bias labels (training data)
- **queries**: User query results and predictions
- **cache**: Recently analyzed websites (5-hour TTL)
- **all_sources**: Master list of ~3000 news sources
- **media_bias**: MediaBiasFactCheck.com data
- **opensources**: OpenSources.co data

## API Endpoints

**Web Service**
- `GET /` - Homepage
- `POST /` - Submit URL for analysis

**Control Flow**
- `POST /` - Main orchestration endpoint

**Predict**
- `POST /` - NLP inference (JSON: {url: text})

**Plotter**
- `POST /` - Generate charts (JSON: {scores, url, name_clean})

## Working with This Codebase

### When asked to add features:
1. Consider which microservice should own the functionality
2. Update appropriate `requirements.txt` if adding dependencies
3. Follow existing logging patterns (use logging module, not print)
4. Add proper error handling (avoid bare `except:`)
5. Update tests
6. Be mindful of the critical security issues

### When asked to fix bugs:
1. Check `docs/BUGS_AND_ISSUES.md` for known issues
2. For security issues, fix immediately and document in commit message
3. Update tests to prevent regression
4. Consider impact on other microservices

### When asked to deploy:
1. Use Docker Compose for dev/testing
2. Use Kubernetes for production
3. Ensure AWS Lambda functions are deployed separately
4. Configure environment variables properly
5. Check `docs/DEPLOYMENT_GUIDE.md` for details

### When asked about architecture:
1. Refer to `docs/ARCHITECTURE.md` for detailed diagrams
2. Note the microservices communicate via HTTP REST APIs
3. MongoDB is the single source of truth
4. AWS Lambda handles heavy I/O (article scraping)

## Code Style Notes

- Uses Python logging module with `logging.ini` config
- Type hints are inconsistent (some files have them, others don't)
- Mix of f-strings, .format(), and % formatting
- Helper functions duplicated across services (addDict, timeit)
- Some commented-out debug code left in place

## Testing

**Current State**: Limited test coverage
- Predict service: Has unit tests
- Train service: Has MongoDB tests
- Plotter: Has Tavern API tests
- Other services: Minimal/no tests

**Test Runner**: pytest
**API Testing**: Tavern (YAML-based)

## Performance Characteristics

- **Article analysis**: 10-60 seconds per website
- **Model inference**: 1-5 seconds for 100 articles
- **Caching**: 5-hour TTL reduces redundant processing
- **Bottlenecks**: AWS Lambda rate limits, model inference (CPU-bound)

## External Dependencies

**Required**:
- AWS Lambda endpoints (hardcoded in code - should be environment variables)
- OpenSources.co (for training data)
- MediaBiasFactCheck.com (for training data)

**Optional**:
- Google Cloud Storage (for plot storage)
- AWS S3 (alternative plot storage)

## License

GNU General Public License (GPL)

## Recent Development

- Latest commits focus on Docker/Kubernetes mounting issues
- Recent PR for K8s integration
- Active but infrequent maintenance
- No major feature development recently

## If You're Asked To...

### "Fix the security issues"
→ Start with eval() removal, Flask debug mode, and secret key. See patches in `patches/` directory.

### "Modernize dependencies"
→ Priority order: Python 3.11, TensorFlow 2.x, Flask 2.x, then others. Will require code changes.

### "Add authentication"
→ Consider Flask-Login or JWT tokens. Add to web service, integrate with MongoDB for user storage.

### "Improve performance"
→ Focus on: caching with Redis, horizontal scaling of predict service, MongoDB indexing, connection pooling.

### "Add tests"
→ Focus on: control_flow (core logic), predict (model inference), end-to-end integration tests with mocked Lambda.

### "Deploy to production"
→ Use Kubernetes, fix all CRITICAL security issues first, add monitoring (Prometheus), implement health checks.

### "Explain how it works"
→ User submits URL → scraped for articles → text extracted → CNN predicts bias → results visualized → displayed to user.

## Important Notes for AI Assistants

1. **DO NOT** use eval() when fixing or adding code
2. **DO** fix security issues if modifying related code
3. **DO** use proper exception handling (no bare except:)
4. **DO** add type hints to new functions
5. **DO** use environment variables for configuration
6. **DO** log errors properly instead of silent failures
7. **DO** validate user input
8. **DO NOT** enable Flask debug mode in production

## Quick Reference Commands

```bash
# Start everything
docker-compose up -d

# View logs
docker-compose logs -f

# Stop everything
docker-compose down

# Rebuild after code changes
docker-compose up -d --build

# Access MongoDB
docker exec -it mongodb mongo

# Run tests
docker exec -it web pytest

# Check container status
docker-compose ps
```

## Project Statistics

- **Lines of Code**: 3,678 Python lines (39 files)
- **Training Data**: 3,000+ labeled sources
- **Model Parameters**: ~6MB (CNN.h5)
- **Vocabulary Size**: ~20,000 words
- **Cache Duration**: 5 hours
- **Max Articles/Request**: 100
- **Vector Dimension**: 2000

---

This file was generated by comprehensive project analysis on 2025-01-17.
For detailed documentation, see the `docs/` directory.
