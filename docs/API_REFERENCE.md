# API Reference Documentation

This document provides detailed API specifications for all microservices in the Are You Fake News system.

## Overview

All services expose HTTP REST APIs. Communication between services uses JSON payloads.

## Web Service API

**Base URL**: `http://localhost:7007`

### GET /

Homepage with URL submission form.

**Response**: HTML page

**Status Codes**:
- 200: Success

---

### POST /

Submit a news website URL for analysis.

**Request**:
```http
POST / HTTP/1.1
Content-Type: application/x-www-form-urlencoded

url=https://example-news.com
```

**Form Parameters**:
- `url` (string, required): News website URL to analyze

**Response**: HTML page with results

**Status Codes**:
- 200: Success
- 400: Invalid URL
- 500: Internal error

**Example Response** (embedded in HTML):
```html
<div class="results">
  <h2>Results for example-news.com</h2>
  <img src="/plotterplots/example-news.com.png" />
  <p>Analyzed 42 articles</p>
</div>
```

---

## Control Flow Service API

**Base URL**: `http://ayfn-api:3333`

### POST /

Main orchestration endpoint for processing news website URLs.

**Request**:
```json
{
  "url": "https://example-news.com"
}
```

**Parameters**:
- `url` (string, required): News website URL to analyze

**Response**:
```json
{
  "scores": {
    "extreme left": 0.05,
    "left": 0.12,
    "left-center": 0.25,
    "center": 0.18,
    "right-center": 0.15,
    "right": 0.20,
    "extreme right": 0.05,
    "very high": 0.30,
    "high": 0.35,
    "mixed": 0.25,
    "low": 0.10,
    "fake news": 0.02,
    "propaganda": 0.05,
    "satire": 0.01,
    "conspiracy": 0.03,
    "hate": 0.01,
    "pro-science": 0.45
  },
  "url": "https://example-news.com",
  "name_clean": "examplenewscom",
  "n_articles": 42
}
```

**Response Fields**:
- `scores` (object): Dictionary of label scores (0.0 to 1.0)
- `url` (string): Original URL submitted
- `name_clean` (string): Cleaned domain name (TLD)
- `n_articles` (integer): Number of articles analyzed

**Status Codes**:
- 200: Success
- 400: Invalid request
- 502: External service error (Lambda, NLP)
- 503: Service unavailable

**Error Responses**:
```json
{
  "error": "ConnectionError",
  "message": "Unable to connect to website"
}
```

```json
{
  "error": "LanguageError",
  "message": "Website does not contain English articles"
}
```

**Processing Time**: 10-60 seconds depending on article count

---

## Predict Service API (NLP)

**Base URL**: `http://nlp:5000`

### POST /

Perform NLP inference on article text.

**Request**:
```json
{
  "url1": "Article text goes here...",
  "url2": "Another article text...",
  "url3": "More article text..."
}
```

**Parameters**:
Dictionary where:
- Key: Article URL (string)
- Value: Article text content (string)

**Maximum**: 100 articles per request

**Response**:
```json
[
  {
    "url": "url1",
    "score": {
      "extreme left": 0.05,
      "left": 0.12,
      "left-center": 0.25,
      "center": 0.18,
      "right-center": 0.15,
      "right": 0.20,
      "extreme right": 0.05,
      "very high": 0.30,
      "high": 0.35,
      "mixed": 0.25,
      "low": 0.10,
      "fake news": 0.02,
      "propaganda": 0.05,
      "satire": 0.01,
      "conspiracy": 0.03,
      "hate": 0.01,
      "pro-science": 0.45
    }
  },
  {
    "url": "url2",
    "score": { ... }
  }
]
```

**Response Fields**:
- Array of objects, one per article
- `url` (string): Article URL (key from request)
- `score` (object): Probability scores for all 17 labels

**Score Interpretation**:
- Values range from 0.0 to 1.0
- Higher values indicate stronger signal for that label
- Scores are independent (not mutually exclusive)
- Values > 0.5 typically indicate positive classification

**Status Codes**:
- 200: Success
- 400: Invalid JSON or empty request
- 500: Model inference error

**Error Response**:
```json
{
  "message": "Lambda Error"
}
```

**Processing Time**: 1-5 seconds for 100 articles

**Model Details**:
- Architecture: CNN
- Input: Text vectorized to 2000-dimension sequences
- Output: 17 probability scores
- Framework: TensorFlow 1.5 with Keras

---

## Plotter Service API

**Base URL**: `http://plotter:5000`

### POST /

Generate visualization plots from prediction scores.

**Request**:
```json
{
  "scores": {
    "extreme left": 0.05,
    "left": 0.12,
    "left-center": 0.25,
    "center": 0.18,
    "right-center": 0.15,
    "right": 0.20,
    "extreme right": 0.05,
    "very high": 0.30,
    "high": 0.35,
    "mixed": 0.25,
    "low": 0.10,
    "fake news": 0.02,
    "propaganda": 0.05,
    "satire": 0.01,
    "conspiracy": 0.03,
    "hate": 0.01,
    "pro-science": 0.45
  },
  "url": "https://example-news.com",
  "name_clean": "examplenewscom"
}
```

**Parameters**:
- `scores` (object, required): Dictionary of label scores
- `url` (string, required): Original website URL
- `name_clean` (string, required): Cleaned domain name for filename

**Response**:
```json
{
  "status": "success",
  "files": [
    "/plotterplots/examplenewscom_bias.png",
    "/plotterplots/examplenewscom_accuracy.png",
    "/plotterplots/examplenewscom_content.png"
  ]
}
```

**Generated Files**:
1. `{name_clean}_bias.png`: Political spectrum chart
2. `{name_clean}_accuracy.png`: Accuracy assessment chart
3. `{name_clean}_content.png`: Content characteristics chart

**File Location**: Saved to `/plotterplots/` volume

**Status Codes**:
- 200: Success
- 400: Invalid request
- 500: Plotting error

**Processing Time**: 1-3 seconds

**Chart Specifications**:
- Format: PNG
- DPI: 100
- Size: ~800x600 pixels
- Color scheme: Custom based on label type

---

## MongoDB Collections

### articles

Stores raw article text for training.

**Schema**:
```javascript
{
  _id: ObjectId,
  text: String,          // Article full text
  title: String,         // Article title
  url: String,           // Article URL
  source: String,        // Source website URL
  flags: [String]        // Bias labels (e.g., ["left", "high"])
}
```

**Indexes**:
- `url` (unique)
- `source`
- `flags`

---

### queries

Stores user query results and predictions.

**Schema**:
```javascript
{
  _id: ObjectId,
  TLD: String,           // Top-level domain (cleaned)
  articles: [            // Array of analyzed articles
    {
      url: String,       // Article URL
      score: {           // Prediction scores
        "extreme left": Number,
        "left": Number,
        // ... all 17 labels
      }
    }
  ]
}
```

**Indexes**:
- `TLD`
- `articles.url`

---

### cache

Caches recently analyzed websites.

**Schema**:
```javascript
{
  _id: ObjectId,
  url: String,           // Website URL
  last_access: Number    // Unix timestamp
}
```

**Indexes**:
- `url` (unique)

**TTL**: 5 hours (18000 seconds)

---

### all_sources

Master list of news sources with bias labels.

**Schema**:
```javascript
{
  _id: ObjectId,
  url: String,           // Source website URL
  Category: [String]     // Bias labels
}
```

**Indexes**:
- `url` (unique)
- `Category`

**Count**: ~3000 sources

---

## AWS Lambda Endpoints

These are external endpoints called by the Control Flow service.

### Scraper API

**URL**: `https://lbs45qdjea.execute-api.us-west-2.amazonaws.com/dev/scraper`

**Method**: PUT

**Request**:
```
https://example-news.com
```

**Response**:
```json
[
  "https://example-news.com/article1",
  "https://example-news.com/article2",
  "https://example-news.com/article3"
]
```

**Function**: Spiders website to discover article URLs using Newspaper library.

---

### Meta Scraper API

**URL**: `https://lbs45qdjea.execute-api.us-west-2.amazonaws.com/dev/meta_scraper`

**Method**: PUT

**Request**:
```json
[
  "https://example-news.com/article1",
  "https://example-news.com/article2"
]
```

**Response**:
```json
{
  "https://example-news.com/article1": "Full article text...",
  "https://example-news.com/article2": "Full article text..."
}
```

**Function**: Extracts text content from article URLs.

---

## Common Response Codes

All services use standard HTTP status codes:

**Success Codes**:
- `200 OK`: Request succeeded
- `201 Created`: Resource created

**Client Error Codes**:
- `400 Bad Request`: Invalid request format
- `404 Not Found`: Endpoint not found
- `422 Unprocessable Entity`: Valid format but invalid data

**Server Error Codes**:
- `500 Internal Server Error`: Server-side error
- `502 Bad Gateway`: Upstream service error
- `503 Service Unavailable`: Service temporarily unavailable

---

## Rate Limits

**Current**: No rate limiting (see BUGS_AND_ISSUES.md)

**Recommended**:
- Web Service: 10 requests/minute per IP
- Control Flow: 100 requests/hour per IP
- Predict Service: No limit (internal only)
- Plotter Service: No limit (internal only)

---

## Authentication

**Current**: None (public access)

**Recommended**:
- API key authentication for external access
- JWT tokens for user sessions
- IP whitelisting for internal services

---

## Versioning

**Current**: No API versioning

**Recommended**:
Use URL path versioning:
- `/v1/analyze`
- `/v2/analyze`

---

## Error Handling

### Error Response Format

```json
{
  "error": "ErrorType",
  "message": "Human-readable error message",
  "code": "ERROR_CODE",
  "timestamp": 1234567890
}
```

### Common Error Types

**ConnectionError**:
- Cannot connect to website
- Website timeout
- DNS resolution failure

**LanguageError**:
- Website does not contain English articles
- Language detection failed

**ValidationError**:
- Invalid URL format
- Missing required parameters

**LambdaError**:
- AWS Lambda function failed
- External API unavailable

---

## Testing Examples

### Test Web Service

```bash
curl -X POST http://localhost:7007/ \
  -d "url=https://cnn.com"
```

---

### Test Control Flow API

```bash
curl -X POST http://localhost:3333/ \
  -H "Content-Type: application/json" \
  -d '{"url": "https://cnn.com"}'
```

---

### Test Predict Service

```bash
curl -X POST http://localhost:5000/ \
  -H "Content-Type: application/json" \
  -d '{
    "article1": "This is a test article about politics...",
    "article2": "Another article about science..."
  }'
```

---

### Test Plotter Service

```bash
curl -X POST http://localhost:5000/ \
  -H "Content-Type: application/json" \
  -d '{
    "scores": {
      "left": 0.3,
      "center": 0.5,
      "right": 0.2,
      "high": 0.7,
      "mixed": 0.3
    },
    "url": "https://test.com",
    "name_clean": "testcom"
  }'
```

---

## Integration Examples

### Python Client

```python
import requests

# Analyze a news website
response = requests.post(
    'http://localhost:3333/',
    json={'url': 'https://example-news.com'}
)

result = response.json()
print(f"Analyzed {result['n_articles']} articles")
print(f"Bias scores: {result['scores']}")
```

---

### JavaScript Client

```javascript
fetch('http://localhost:3333/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    url: 'https://example-news.com'
  })
})
.then(response => response.json())
.then(data => {
  console.log(`Analyzed ${data.n_articles} articles`);
  console.log('Scores:', data.scores);
});
```

---

## Performance Metrics

Typical response times (on commodity hardware):

- **Web Service**: < 100ms (serving cached results)
- **Control Flow**: 10-60 seconds (full pipeline)
- **Predict Service**: 1-5 seconds (100 articles)
- **Plotter Service**: 1-3 seconds
- **MongoDB Queries**: < 10ms

**Bottlenecks**:
1. Article scraping (AWS Lambda)
2. Model inference (CPU-bound)
3. MongoDB writes (with large documents)
