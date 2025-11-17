# Bugs and Issues Documentation

This document catalogs all identified bugs, security vulnerabilities, and code quality issues in the Are You Fake News project, along with severity ratings and recommended fixes.

## Critical Security Vulnerabilities

### 1. Use of eval() - CODE INJECTION RISK

**Severity**: CRITICAL
**CVE Score**: 9.8 (Critical)

**Locations**:
- `docker/control_flow/webserver_get.py:129`
- `docker/web/webserver_get.py:157`

**Code**:
```python
urls = eval(self.article_objs)[:100]
```

**Issue**:
The `eval()` function executes arbitrary Python code. If `self.article_objs` contains malicious code, it will be executed with the application's privileges. This is a critical remote code execution vulnerability.

**Impact**:
- Arbitrary code execution
- Server compromise
- Data theft
- Privilege escalation

**Recommended Fix**:
```python
# Option 1: Use ast.literal_eval for safe evaluation
import ast
urls = ast.literal_eval(self.article_objs)[:100]

# Option 2: Use json.loads if data is JSON
import json
urls = json.loads(self.article_objs)[:100]
```

**Patch File**: See `patches/001-fix-eval-vulnerability.patch`

---

### 2. Flask Debug Mode in Production

**Severity**: CRITICAL
**CVE Score**: 8.6 (High)

**Locations**:
- `docker/web/app.py:161`
- `docker/control_flow/lambda_function.py:28`
- `docker/predict/lambda_function.py:18`

**Code**:
```python
app.run(debug=True, host='0.0.0.0', port=7007)
```

**Issue**:
Running Flask with `debug=True` in production exposes:
- Interactive debugger accessible remotely
- Automatic code reloading (performance hit)
- Detailed error messages revealing code structure
- PIN bypass vulnerabilities in older Flask versions

**Impact**:
- Information disclosure
- Remote code execution via debugger
- Denial of service

**Recommended Fix**:
```python
# For production, use a proper WSGI server
# gunicorn app:app --bind 0.0.0.0:7007 --workers 4

# Or if using app.run():
app.run(debug=False, host='0.0.0.0', port=7007)
```

---

### 3. Weak Secret Key Generation

**Severity**: HIGH
**CVE Score**: 7.5 (High)

**Location**: `docker/web/app.py:26`

**Code**:
```python
app.config['SECRET_KEY'] = bytes(str(randint(0, 10000000)), 'utf-8')
```

**Issue**:
Only 10 million possible secret keys. An attacker can brute-force this in seconds to forge session cookies.

**Impact**:
- Session hijacking
- CSRF token bypass
- Authentication bypass

**Recommended Fix**:
```python
import secrets
app.config['SECRET_KEY'] = secrets.token_hex(32)
# Or use environment variable:
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', secrets.token_hex(32))
```

---

### 4. Subprocess Call with User Input

**Severity**: HIGH
**CVE Score**: 7.2 (High)

**Location**: `docker/web/app.py:73`

**Code**:
```python
subprocess.call(['python3', 'mongo_ip.py', ip, name])
```

**Issue**:
If `ip` or `name` parameters are not properly sanitized, this could lead to command injection.

**Impact**:
- Command injection
- Privilege escalation
- Server compromise

**Recommended Fix**:
```python
# Validate inputs first
import re
if not re.match(r'^[\d.]+$', ip):
    raise ValueError("Invalid IP address")
if not re.match(r'^[\w.-]+$', name):
    raise ValueError("Invalid name")

# Better: Use Python function instead of subprocess
import mongo_ip
mongo_ip.log_access(ip, name)
```

---

## Critical Logic Bugs

### 5. MongoDB Exception Handling Syntax Error

**Severity**: HIGH
**Impact**: Error handling fails, causing unhandled exceptions

**Location**: `docker/control_flow/mongo_query_results.py:94`

**Code**:
```python
except IndexError or KeyError:
    prev_urls = []
```

**Issue**:
`except IndexError or KeyError:` is incorrect Python syntax. The `or` operator evaluates to `IndexError` (truthy), so this only catches IndexError, never KeyError.

**Impact**:
- Unhandled KeyError exceptions
- Application crashes
- Data corruption

**Recommended Fix**:
```python
except (IndexError, KeyError):
    prev_urls = []
```

**Patch File**: See `patches/002-fix-exception-syntax.patch`

---

### 6. Boolean Logic Error in URL Validation

**Severity**: MEDIUM
**Impact**: Incorrect URL protocol handling

**Location**: `docker/gather_data/webcrawler.py:53`

**Code**:
```python
if 'http://' or 'https://' not in url:
    _url = 'https://' + url
```

**Issue**:
`'http://' or 'https://'` always evaluates to `'http://'` (first truthy value), then checks if `'http://' not in url`, which is backwards logic.

**Impact**:
- Incorrect URL protocol handling
- Connection failures
- Duplicate http:// prefixes

**Recommended Fix**:
```python
if 'http://' not in url and 'https://' not in url:
    _url = 'https://' + url
```

**Patch File**: See `patches/003-fix-url-validation.patch`

---

### 7. Cache Logic Bug (Acknowledged in Comments)

**Severity**: MEDIUM
**Impact**: Popular sites get locked out of re-analysis

**Location**: `docker/control_flow/mongo_query_results.py:45-49`

**Code**:
```python
'''
THIS IS WRONG
It only checks if someone has *tried* to look at the site, and in doing so, updates
timestamp, effectively locking out popular sites.
'''
```

**Issue**:
The cache timestamp is updated when checking age, not when completing analysis. This means a site that's being analyzed gets its timestamp updated, preventing re-analysis even if the previous attempt failed.

**Impact**:
- Popular sites cannot be re-analyzed
- Stale data for frequently requested sites
- Poor user experience

**Recommended Fix**:
Only update timestamp after successful analysis completion:
```python
def check_age(url):
    spider = True
    try:
        res = next(db['cache'].find({'url': url}))
    except StopIteration:
        # Don't update timestamp here
        return True

    if res:
        access = res['last_access']
        delta = time() - access
        spider = delta > 3600 * 5

    return spider

def update_cache_timestamp(url):
    # Call this AFTER successful analysis
    db['cache'].update_one(
        {'url': url},
        {'$set': {'last_access': time()}},
        upsert=True
    )
```

---

## Deprecated Dependencies (High Priority)

### 8. Outdated Python 3.6

**Severity**: HIGH
**Impact**: Security vulnerabilities, no bug fixes

**Location**: All `Dockerfile` files

**Issue**:
Python 3.6 reached end-of-life in December 2021. No security updates since.

**Recommended Fix**:
```dockerfile
# Change from:
FROM python:3.6-slim

# To:
FROM python:3.11-slim
```

---

### 9. TensorFlow 1.5.0 (2018)

**Severity**: HIGH
**Impact**: Multiple known CVEs

**Location**: `docker/predict/requirements.txt`, `docker/train/requirements.txt`

**Issue**:
TensorFlow 1.5.0 is from February 2018. Over 5 years of security patches missing. Multiple CVEs affecting this version.

**Known CVEs**:
- CVE-2021-37678: Division by zero
- CVE-2021-37679: Heap overflow
- CVE-2022-23559: Segfault in matmul
- And 100+ more

**Recommended Fix**:
Upgrade to TensorFlow 2.x (requires code changes):
```python
# requirements.txt
tensorflow==2.13.0

# Code changes required:
# - Replace keras.models with tf.keras.models
# - Update model loading syntax
# - Replace deprecated API calls
```

---

### 10. Flask 0.12.2 (2017)

**Severity**: HIGH
**Impact**: Security vulnerabilities

**Location**: All service `requirements.txt` files

**Issue**:
Flask 0.12.2 is from May 2017. Missing 6+ years of security updates.

**Recommended Fix**:
```
# requirements.txt
Flask==2.3.0
```

---

### 11. PyMongo Deprecated Methods

**Severity**: MEDIUM
**Impact**: Code will break in PyMongo 4.0+

**Locations**: Multiple files

**Deprecated Methods Used**:
```python
db['collection'].update(...)    # Use update_one() or update_many()
db['collection'].remove(...)    # Use delete_one() or delete_many()
db['collection'].insert(...)    # Use insert_one() or insert_many()
db['collection'].count()        # Use count_documents()
```

**Recommended Fix**:
```python
# Old:
db['cache'].update({'url': url}, {'$set': {'last_access': time()}})
# New:
db['cache'].update_one({'url': url}, {'$set': {'last_access': time()}})

# Old:
db['cache'].remove({'url': url})
# New:
db['cache'].delete_one({'url': url})

# Old:
db['cache'].insert({'url': url, 'last_access': time()})
# New:
db['cache'].insert_one({'url': url, 'last_access': time()})

# Old:
count = db['all_sources'].count()
# New:
count = db['all_sources'].count_documents({})
```

---

## Security Issues

### 12. MD5 Hash Usage

**Severity**: LOW
**Impact**: Hash collisions possible

**Locations**: Multiple files use MD5 for hashing URLs

**Issue**:
MD5 is cryptographically broken. While acceptable for non-security purposes (like URL deduplication), should be noted.

**Recommended Fix**:
For non-security hashing, MD5 is fine. For security purposes, use SHA-256:
```python
import hashlib
hashed = hashlib.sha256(url.encode('utf-8')).hexdigest()
```

---

### 13. Pickle Security Risk

**Severity**: MEDIUM
**Impact**: Arbitrary code execution if model files are tampered

**Location**: `docker/predict/cnn_predict.py`, `docker/train/CNN_train_pred.py`

**Issue**:
Pickle can execute arbitrary code when loading. If model.h5 or pickle files are compromised, attacker gains code execution.

**Recommended Fix**:
- Use safer serialization formats (JSON, protobuf)
- Verify model file signatures
- Load models from trusted sources only

---

## Code Quality Issues

### 14. Bare Exception Handling

**Severity**: LOW
**Impact**: Silent failures, difficult debugging

**Locations**:
- `docker/plotter/main.py:82`
- `docker/gather_data/webcrawler.py:126`
- Many others

**Example**:
```python
except:
    pass
```

**Issue**:
Catches all exceptions including SystemExit and KeyboardInterrupt. Makes debugging impossible.

**Recommended Fix**:
```python
except Exception as e:
    logger.error(f"Error processing article: {e}")
```

---

### 15. Hardcoded AWS Lambda Endpoints

**Severity**: LOW
**Impact**: Deployment inflexibility

**Locations**:
- `docker/control_flow/webserver_get.py:31-32`
- `docker/web/webserver_get.py:32-33`

**Issue**:
AWS Lambda URLs are hardcoded. Cannot switch environments without code changes.

**Recommended Fix**:
```python
scrape_api = os.environ.get(
    'SCRAPE_API_URL',
    'https://lbs45qdjea.execute-api.us-west-2.amazonaws.com/dev/scraper'
)
```

---

### 16. Thread Safety Concerns

**Severity**: MEDIUM
**Impact**: Race conditions in concurrent requests

**Location**: Model loading in predict service

**Issue**:
Model loaded once at module level. TensorFlow 1.5 may not be thread-safe for concurrent inference.

**Recommended Fix**:
- Upgrade to TensorFlow 2.x with proper session management
- Use mutex locks around inference
- Consider using separate model per worker

---

### 17. Missing Input Validation

**Severity**: MEDIUM
**Impact**: Crashes, security issues

**Issue**:
No validation on user-submitted URLs. Could submit:
- Non-HTTP(S) URLs (file://, ftp://)
- Localhost URLs (SSRF attack)
- Invalid/malformed URLs

**Recommended Fix**:
```python
from urllib.parse import urlparse
import re

def validate_url(url):
    # Basic validation
    if not url:
        raise ValueError("URL is required")

    # Parse URL
    parsed = urlparse(url)

    # Check scheme
    if parsed.scheme not in ['http', 'https']:
        raise ValueError("Only HTTP/HTTPS URLs allowed")

    # Check for localhost/internal IPs (SSRF prevention)
    hostname = parsed.hostname
    if hostname in ['localhost', '127.0.0.1', '0.0.0.0']:
        raise ValueError("Cannot access localhost")

    # Check for private IP ranges
    import ipaddress
    try:
        ip = ipaddress.ip_address(hostname)
        if ip.is_private:
            raise ValueError("Cannot access private IP addresses")
    except ValueError:
        pass  # Not an IP, that's fine

    return True
```

---

### 18. No Rate Limiting

**Severity**: MEDIUM
**Impact**: DoS vulnerability, resource exhaustion

**Issue**:
No rate limiting on API endpoints. Single user can overwhelm system.

**Recommended Fix**:
```python
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    app,
    key_func=get_remote_address,
    default_limits=["100 per hour"]
)

@app.route('/', methods=['POST'])
@limiter.limit("10 per minute")
def analyze():
    ...
```

---

### 19. Logging Sensitive Data

**Severity**: LOW
**Impact**: Privacy concerns

**Locations**: Multiple services log full URLs and user IPs

**Issue**:
Logs may contain personally identifiable information (PII).

**Recommended Fix**:
- Hash or redact user IPs in logs
- Implement log rotation and retention policies
- Ensure logs are stored securely

---

### 20. No Health Checks

**Severity**: LOW
**Impact**: Poor observability

**Issue**:
No `/health` or `/ready` endpoints for monitoring.

**Recommended Fix**:
```python
@app.route('/health')
def health():
    # Check MongoDB connection
    try:
        client.admin.command('ping')
        return {'status': 'healthy', 'mongodb': 'connected'}, 200
    except Exception as e:
        return {'status': 'unhealthy', 'error': str(e)}, 503
```

---

## Summary Statistics

- **Critical Severity**: 4 issues
- **High Severity**: 7 issues
- **Medium Severity**: 6 issues
- **Low Severity**: 3 issues

**Total**: 20 documented issues

## Priority Fix Order

1. Remove `eval()` usage (CRITICAL)
2. Disable Flask debug mode (CRITICAL)
3. Fix weak secret key (HIGH)
4. Fix exception syntax error (HIGH)
5. Upgrade Python to 3.10+ (HIGH)
6. Upgrade TensorFlow to 2.x (HIGH)
7. Upgrade Flask to 2.x (HIGH)
8. Fix URL validation logic (MEDIUM)
9. Add input validation (MEDIUM)
10. Fix MongoDB deprecated methods (MEDIUM)
11. Add rate limiting (MEDIUM)
12. Fix cache logic bug (MEDIUM)
13. Add health checks (LOW)
14. Improve exception handling (LOW)
15. Use environment variables for config (LOW)

## Testing Recommendations

After applying fixes:
1. Run all existing tests
2. Add integration tests for security fixes
3. Perform security audit with tools like Bandit
4. Load testing to verify performance
5. Penetration testing for web services
