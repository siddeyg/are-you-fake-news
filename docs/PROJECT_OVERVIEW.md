# Are You Fake News - Project Overview

## Introduction

**Are You Fake News** is an open-source microservice-based application designed to detect bias and assess journalistic accuracy in news websites using natural language processing (NLP) and deep learning techniques. The system analyzes dozens of recent articles from a submitted news website URL to provide comprehensive predictions about political bias, accuracy levels, and content characteristics.

## Project Purpose

In an era of information overload and misinformation, this project aims to provide users with an automated tool to assess the credibility and bias of news sources. By leveraging machine learning trained on thousands of labeled news articles, the system can identify patterns in writing style, word choice, and content that correlate with different types of bias and accuracy levels.

## Key Features

- **Real-time Bias Detection**: Analyzes news websites on-demand
- **Multi-label Classification**: Provides 17 distinct categorization labels
- **Microservice Architecture**: Modular, scalable design with Docker containers
- **Intelligent Caching**: Prevents redundant scraping of recently analyzed sites
- **Visual Results**: Generates matplotlib charts showing bias spectrum and accuracy
- **Comprehensive Data**: Trained on ~3000+ labeled news sources

## Classification Labels

The system classifies news sources across three dimensions:

### Political Spectrum (7 labels)
- Extreme Left
- Left
- Left-Center
- Center
- Right-Center
- Right
- Extreme Right

### Accuracy Assessment (4 labels)
- Very High
- High
- Mixed
- Low

### Content Characteristics (6 labels)
- Fake News
- Propaganda
- Satire
- Conspiracy
- Hate
- Pro-Science

## Architecture Overview

The project follows a microservices pattern with seven main components:

1. **Web Service**: Flask-based frontend for user interaction
2. **Control Flow Service**: API orchestrator managing request processing
3. **Predict Service**: NLP inference engine using TensorFlow/Keras
4. **Plotter Service**: Visualization generator using matplotlib
5. **Gather Data Service**: Web crawler for collecting training data
6. **Train Service**: Model training pipeline
7. **MongoDB**: Primary data storage

## Technology Stack

- **Language**: Python 3.6
- **Web Framework**: Flask
- **Deep Learning**: TensorFlow 1.5.0, Keras
- **Database**: MongoDB
- **Data Processing**: Pandas, NumPy, scikit-learn
- **NLP**: NLTK, Newspaper3k
- **Deployment**: Docker, Kubernetes
- **Cloud**: AWS Lambda, AWS S3, Google Cloud Storage

## How It Works

### User Flow

1. User submits a news website URL through the web interface
2. System checks cache for recent analysis (5-hour window)
3. If not cached, spider crawls the site to discover article URLs
4. Articles are downloaded and text extracted via AWS Lambda
5. Text is vectorized and sent to the prediction model
6. CNN model outputs probability scores for all 17 labels
7. Results are aggregated, stored in MongoDB, and visualized
8. Charts and predictions are displayed to the user

### Training Process

1. **Data Collection**: Web crawler scrapes articles from 3000+ labeled news sources
2. **Data Sources**: Combines labels from OpenSources.co and MediaBiasFactCheck.com
3. **Preprocessing**: Filters English articles with minimum 200 words
4. **Vectorization**: Converts text to sequences using Keras tokenizer (2000-dimension vectors)
5. **Model Training**: CNN architecture with multi-label classification
6. **Model Export**: Saves weights to H5 file and vocabulary to JSON

## Project Structure

```
are-you-fake-news/
├── docker/
│   ├── control_flow/      # API orchestration service
│   ├── gather_data/       # Web crawler for training data
│   ├── mongodb/           # Database configuration
│   ├── plotter/           # Visualization service
│   ├── predict/           # NLP inference service
│   ├── train/             # Model training pipeline
│   ├── web/               # Frontend web service
│   ├── web_scraper/       # Article scraping utilities
│   └── yaml/              # Kubernetes deployment configs
├── docs/                  # Documentation (you are here)
├── docker-compose.yaml    # Docker Compose orchestration
└── README.md              # Project README
```

## Deployment Options

### Docker Compose (Recommended for Development)

```bash
docker-compose up
```

This starts all services with proper networking and volume mounting.

### Kubernetes (Production)

```bash
kubectl apply -f docker/yaml/
```

Deploys all microservices to a Kubernetes cluster with persistent storage.

## Data Sources

The project aggregates bias labels from two reputable sources:

1. **OpenSources.co**: Community-curated database of news source credibility
2. **MediaBiasFactCheck.com**: Professional media bias ratings and fact-checking

These sources provide the ground truth labels for training the machine learning model.

## Model Architecture

- **Type**: Convolutional Neural Network (CNN)
- **Input**: 2000-dimension vectorized text sequences
- **Output**: 17-class multi-label classification
- **Framework**: Keras with TensorFlow backend
- **Model Files**: model.h5 (weights), lookup.json (vocabulary)

## License

GNU General Public License (GPL)

## Project Statistics

- **Total Python Code**: 3,678 lines across 39 files
- **Training Data**: 3000+ labeled news sources
- **Article Minimum**: 200 words
- **Vector Dimension**: 2000
- **Cache Duration**: 5 hours
- **Batch Size**: 300 articles
- **Max Articles per Analysis**: 100

## Performance Characteristics

- **Article Processing**: Parallel processing via AWS Lambda
- **Model Inference**: Real-time prediction on 100 articles
- **Caching**: 5-hour TTL to balance freshness and performance
- **Concurrency**: Multi-threaded Flask servers with thread pooling

## Current Status

The project is functional but uses outdated dependencies that should be modernized:
- Python 3.6 (EOL 2021) → should upgrade to Python 3.10+
- TensorFlow 1.5.0 (2018) → should upgrade to TensorFlow 2.x
- Flask 0.12.2 (2017) → should upgrade to Flask 2.x

See the BUGS_AND_ISSUES.md document for detailed information about known issues and recommended fixes.
