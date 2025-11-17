# Security and Bug Patches

This directory contains patch files for critical security vulnerabilities and bugs identified in the Are You Fake News project.

## Overview

These patches address **5 critical security issues** and **2 logic bugs** that could compromise system security, stability, or functionality.

## Patch Files

### 001-fix-eval-vulnerability.patch
**Severity**: CRITICAL - CVE Score 9.8
**Type**: Security - Remote Code Execution

**Issue**: Use of `eval()` to parse data allows arbitrary Python code execution

**Affected Files**:
- `docker/control_flow/webserver_get.py:129`
- `docker/web/webserver_get.py:157`

**Fix**: Replace `eval()` with `ast.literal_eval()` which safely evaluates only Python literals

**Impact**: Prevents code injection attacks that could lead to complete server compromise

**Before**:
```python
urls = eval(self.article_objs)[:100]
```

**After**:
```python
import ast
urls = ast.literal_eval(self.article_objs)[:100]
```

**Testing**: Verify that article URL parsing still works correctly with valid input

---

### 002-fix-exception-syntax.patch
**Severity**: HIGH - Logic Bug
**Type**: Bug Fix - Exception Handling

**Issue**: Incorrect exception handling syntax only catches `IndexError`, never `KeyError`

**Affected Files**:
- `docker/control_flow/mongo_query_results.py:94`

**Fix**: Use correct tuple syntax `except (IndexError, KeyError):`

**Impact**: Prevents unhandled `KeyError` exceptions that could crash the service

**Before**:
```python
except IndexError or KeyError:
    prev_urls = []
```

**After**:
```python
except (IndexError, KeyError):
    prev_urls = []
```

**Testing**: Verify exception handling with edge cases in MongoDB queries

---

### 003-fix-url-validation.patch
**Severity**: MEDIUM - Logic Bug
**Type**: Bug Fix - Input Validation

**Issue**: Incorrect boolean logic in URL protocol checking

**Affected Files**:
- `docker/gather_data/webcrawler.py:53`

**Fix**: Use proper AND logic to check if neither protocol is present

**Impact**: Prevents incorrect URL handling and potential connection failures

**Before**:
```python
if 'http://' or 'https://' not in url:
    _url = 'https://' + url
```

**After**:
```python
if 'http://' not in url and 'https://' not in url:
    _url = 'https://' + url
```

**Testing**: Test URL validation with various input formats

---

### 004-disable-flask-debug.patch
**Severity**: CRITICAL - CVE Score 8.6
**Type**: Security - Remote Code Execution

**Issue**: Flask debug mode enabled in production exposes interactive debugger

**Affected Files**:
- `docker/web/app.py:161`
- `docker/control_flow/lambda_function.py:28`
- `docker/predict/lambda_function.py:18`

**Fix**: Disable debug mode by default, allow enabling via environment variable for development

**Impact**: Prevents remote code execution via Flask debugger console

**Before**:
```python
app.run(debug=True, host='0.0.0.0', port=7007)
```

**After**:
```python
import os
debug_mode = os.environ.get('FLASK_DEBUG', 'False').lower() == 'true'
app.run(debug=debug_mode, host='0.0.0.0', port=7007)
```

**Testing**: Verify services start correctly with debug=False

**Production Note**: In production, use Gunicorn instead:
```bash
gunicorn app:app --bind 0.0.0.0:7007 --workers 4
```

---

### 005-fix-secret-key.patch
**Severity**: HIGH - CVE Score 7.5
**Type**: Security - Session Security

**Issue**: Weak secret key generation (only 10 million possible values)

**Affected Files**:
- `docker/web/app.py:26`

**Fix**: Use `secrets.token_hex(32)` for cryptographically secure 256-bit key

**Impact**: Prevents session hijacking and CSRF token bypass

**Before**:
```python
app.config['SECRET_KEY'] = bytes(str(randint(0, 10000000)), 'utf-8')
```

**After**:
```python
import secrets
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', secrets.token_hex(32))
```

**Testing**: Verify session functionality works correctly

**Production Note**: Set SECRET_KEY environment variable for persistence across restarts:
```bash
export SECRET_KEY=$(python3 -c 'import secrets; print(secrets.token_hex(32))')
```

---

## Applying Patches

### Method 1: Using git apply

```bash
# Apply individual patch
git apply patches/001-fix-eval-vulnerability.patch

# Apply all patches
for patch in patches/*.patch; do
    git apply "$patch"
done
```

### Method 2: Manual Application

Review each patch file and manually apply the changes to the corresponding source files.

### Method 3: Using patch command

```bash
patch -p1 < patches/001-fix-eval-vulnerability.patch
```

## Verification

After applying patches:

1. **Run existing tests**:
```bash
pytest docker/predict/test_api.py
pytest docker/train/test_mongo_query_results.py
```

2. **Test manually**:
```bash
docker-compose build
docker-compose up -d
# Submit a test URL through the web interface
curl -X POST http://localhost:7007/ -d "url=https://cnn.com"
```

3. **Security scan**:
```bash
# Install bandit for security scanning
pip install bandit

# Scan for remaining security issues
bandit -r docker/ -ll
```

## Patch Application Status

Track which patches have been applied:

- [ ] 001-fix-eval-vulnerability.patch
- [ ] 002-fix-exception-syntax.patch
- [ ] 003-fix-url-validation.patch
- [ ] 004-disable-flask-debug.patch
- [ ] 005-fix-secret-key.patch

## Additional Recommendations

These patches fix the most critical issues, but the following should also be addressed:

### High Priority
- Upgrade Python to 3.10+
- Upgrade TensorFlow to 2.x
- Upgrade Flask to 2.x
- Update PyMongo deprecated methods
- Add input validation for URLs
- Implement rate limiting

### Medium Priority
- Fix cache timestamp logic bug
- Consolidate duplicate helper functions
- Add comprehensive error handling
- Use environment variables for all configuration
- Improve thread safety in predict service

### Low Priority
- Add health check endpoints
- Standardize logging (remove print statements)
- Add type hints consistently
- Improve test coverage

See `docs/BUGS_AND_ISSUES.md` for complete details.

## Rollback

If a patch causes issues:

```bash
# Rollback using git
git checkout docker/control_flow/webserver_get.py

# Or revert the commit
git revert <commit-hash>
```

## Testing Checklist

After applying all patches:

- [ ] Services start without errors
- [ ] Web interface accessible at http://localhost:7007
- [ ] URL submission works correctly
- [ ] Article scraping completes successfully
- [ ] NLP prediction returns results
- [ ] Plots are generated correctly
- [ ] MongoDB stores results properly
- [ ] No Python syntax errors in logs
- [ ] No security warnings from Bandit scan
- [ ] Existing tests pass

## Support

For issues with patches:
1. Check the git diff to see what changed
2. Review the patch file comments
3. Consult `docs/BUGS_AND_ISSUES.md` for context
4. Test in a development environment first

## Patch Compatibility

**Compatible with**:
- Git versions 2.0+
- Python 3.6+ (though 3.10+ recommended)
- Current codebase as of commit 6a5a6a7

**Not compatible with**:
- Heavily modified forks
- Projects that already fixed these issues
- Projects using different file structures

## License

These patches are provided under the same license as the main project (GNU GPL).

---

**Generated**: 2025-01-17
**Last Updated**: 2025-01-17
**Patch Version**: 1.0
