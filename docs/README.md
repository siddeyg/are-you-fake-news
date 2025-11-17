# Documentation Index

Welcome to the Are You Fake News project documentation. This directory contains comprehensive documentation covering all aspects of the system.

## Documentation Files

### 1. [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md)
**Purpose**: High-level introduction to the project

**Contents**:
- Project purpose and goals
- Key features and capabilities
- Classification labels (17 types)
- Technology stack overview
- How the system works
- Project structure
- Deployment options
- Data sources
- Model architecture
- Current status and recommendations

**Best for**: First-time users, project managers, stakeholders

---

### 2. [ARCHITECTURE.md](ARCHITECTURE.md)
**Purpose**: Detailed system architecture documentation

**Contents**:
- Architectural overview and diagrams
- Detailed service descriptions (7 microservices)
- Communication flow between services
- Data flow and pipelines
- Network architecture
- Storage architecture
- Scalability considerations
- Security architecture
- Monitoring and observability
- Future improvements

**Best for**: Developers, architects, DevOps engineers

---

### 3. [BUGS_AND_ISSUES.md](BUGS_AND_ISSUES.md)
**Purpose**: Comprehensive catalog of known issues

**Contents**:
- Critical security vulnerabilities (eval, debug mode, etc.)
- Logic bugs (exception handling, URL validation, cache)
- Deprecated dependencies (Python, TensorFlow, Flask)
- Security issues (MD5, pickle, subprocess)
- Code quality issues
- Priority fix order
- Testing recommendations

**Best for**: Developers, security auditors, maintainers

---

### 4. [API_REFERENCE.md](API_REFERENCE.md)
**Purpose**: Complete API documentation for all services

**Contents**:
- Web Service API (GET /, POST /)
- Control Flow Service API
- Predict Service API (NLP)
- Plotter Service API
- MongoDB collection schemas
- AWS Lambda endpoints
- Common response codes
- Error handling
- Testing examples
- Integration examples
- Performance metrics

**Best for**: API consumers, integration developers, testers

---

### 5. [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)
**Purpose**: Step-by-step deployment instructions

**Contents**:
- Prerequisites and system requirements
- Local development setup
- Docker Compose deployment
- Kubernetes deployment
- AWS Lambda function setup
- Environment variables
- Model training instructions
- Troubleshooting guide
- Performance tuning
- Monitoring setup
- Backup and recovery
- Security hardening

**Best for**: DevOps engineers, system administrators, deployers

---

## Quick Start Guide

### For Developers New to the Project

1. Start with **PROJECT_OVERVIEW.md** to understand what the project does
2. Read **ARCHITECTURE.md** to understand how it works
3. Check **BUGS_AND_ISSUES.md** to know what needs fixing
4. Reference **API_REFERENCE.md** when working with services
5. Use **DEPLOYMENT_GUIDE.md** to get it running locally

### For DevOps/Operations

1. Review **DEPLOYMENT_GUIDE.md** for deployment steps
2. Check **ARCHITECTURE.md** for infrastructure requirements
3. Review **BUGS_AND_ISSUES.md** for security concerns
4. Reference **API_REFERENCE.md** for health check endpoints

### For Security Auditors

1. Start with **BUGS_AND_ISSUES.md** for known vulnerabilities
2. Review **ARCHITECTURE.md** for attack surface analysis
3. Check **API_REFERENCE.md** for authentication/authorization
4. Review **DEPLOYMENT_GUIDE.md** for hardening steps

### For API Integrators

1. Read **API_REFERENCE.md** for endpoint specifications
2. Check **PROJECT_OVERVIEW.md** for understanding outputs
3. Review **BUGS_AND_ISSUES.md** for known API limitations
4. Use **DEPLOYMENT_GUIDE.md** for local testing environment

---

## Additional Resources

### Root Level Documentation

- **[../claude.md](../claude.md)**: Quick reference for AI assistants (Claude, GPT, etc.)
- **[../README.md](../README.md)**: Original project README with basic information

### Code-Level Documentation

- **Inline comments**: Most Python files have docstrings and comments
- **logging.ini**: Logging configuration in each service directory
- **requirements.txt**: Dependency lists in each service directory

### External Documentation

- **Google Slides**: Referenced in original README (link may be outdated)
- **OpenSources.co**: Source for news bias labels
- **MediaBiasFactCheck.com**: Source for media bias ratings

---

## Documentation Standards

### Maintenance Guidelines

This documentation should be updated when:
1. Architecture changes (new services, removed services)
2. APIs change (new endpoints, parameter changes)
3. Bugs are fixed (update BUGS_AND_ISSUES.md)
4. Deployment process changes
5. Dependencies are upgraded

### Contribution Guidelines

When updating documentation:
1. Keep language clear and concise
2. Include code examples where helpful
3. Update the table of contents
4. Cross-reference related sections
5. Use consistent formatting
6. Date significant changes

### Documentation Format

- **Language**: English (except for language-specific content)
- **Format**: Markdown (GitHub-flavored)
- **Code blocks**: Use syntax highlighting
- **Links**: Use relative paths for internal links
- **Diagrams**: ASCII art or link to external tools

---

## Version Information

**Documentation Version**: 1.0
**Last Updated**: 2025-01-17
**Project Version**: Based on commit 6a5a6a7
**Status**: Initial comprehensive documentation release

---

## Contact and Support

For questions about this documentation:
1. Check the relevant document first
2. Search for keywords in this index
3. Review code comments in the source files
4. Check git commit history for context

For project issues:
- See BUGS_AND_ISSUES.md for known issues
- Check GitHub issues (if applicable)
- Review git history for recent changes

---

## Document Statistics

| Document | Lines | Sections | Code Examples |
|----------|-------|----------|---------------|
| PROJECT_OVERVIEW.md | ~250 | 11 | 2 |
| ARCHITECTURE.md | ~600 | 20 | 15 |
| BUGS_AND_ISSUES.md | ~800 | 20 | 30 |
| API_REFERENCE.md | ~700 | 25 | 20 |
| DEPLOYMENT_GUIDE.md | ~900 | 35 | 40 |
| **Total** | **~3,250** | **111** | **107** |

---

## How This Documentation Was Created

This comprehensive documentation suite was created through:
1. **Deep code analysis**: Examined all 3,678 lines across 39 Python files
2. **Architectural review**: Mapped service interactions and data flows
3. **Bug identification**: Analyzed code for security and logic issues
4. **Dependency audit**: Reviewed all requirements.txt files
5. **Configuration review**: Examined Docker, Kubernetes, and logging configs
6. **Best practices**: Applied industry standards for documentation

The goal was to create a complete reference that serves:
- New developers joining the project
- DevOps engineers deploying the system
- Security auditors assessing risk
- Maintainers fixing bugs and adding features
- Users integrating with the APIs

---

## Navigation Tips

### By Role

**Developer**:
→ PROJECT_OVERVIEW → ARCHITECTURE → BUGS_AND_ISSUES → API_REFERENCE

**DevOps**:
→ DEPLOYMENT_GUIDE → ARCHITECTURE → BUGS_AND_ISSUES

**Security**:
→ BUGS_AND_ISSUES → ARCHITECTURE → API_REFERENCE

**API User**:
→ API_REFERENCE → PROJECT_OVERVIEW → DEPLOYMENT_GUIDE

### By Task

**Setting up locally**:
→ DEPLOYMENT_GUIDE (Local Development Setup section)

**Deploying to production**:
→ DEPLOYMENT_GUIDE (Kubernetes section) + BUGS_AND_ISSUES (Security section)

**Understanding the system**:
→ PROJECT_OVERVIEW + ARCHITECTURE

**Fixing bugs**:
→ BUGS_AND_ISSUES + API_REFERENCE + ARCHITECTURE

**Calling the APIs**:
→ API_REFERENCE + PROJECT_OVERVIEW

---

## Feedback

This documentation is a living resource. If you find:
- Errors or inaccuracies
- Missing information
- Unclear explanations
- Outdated content

Please update the relevant file and note the change in the git commit message.

---

**Thank you for reading! Navigate to any document above to dive deeper into the Are You Fake News project.**
