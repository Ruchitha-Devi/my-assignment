# my-assignment
assignment 
# QA Automation Framework

##  Overview
Dedicated test automation framework showcasing API testing, UI testing, and performance testing skills for QA Automation Intern role.

##  Quick Start

### 1. Setup & Installation
```
# Create virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Linux/Mac

# Install dependencies
pip install -r requirements.txt
pytest==7.4.0
requests==2.31.0
selenium==4.15.0
webdriver-manager==4.0.1
locust==2.20.1
pytest-html==4.1.1
```

### 2. Run All Tests
```
python run_tests.py
```

### 3. Run Specific Tests
```
# API Tests
pytest tests/test_api.py -v

# UI Tests
pytest tests/ui_tests.py -v

# With HTML Reports
pytest tests/ --html=reports/test_report.html
```

## Test Design Strategy

### API Testing (`test_api.py`)
- **Robust Error Handling**: Retry mechanism for flaky tests
- **Comprehensive Coverage**: 6 test cases (4 positive + 2 negative scenarios)
- **Rate Limit Protection**: Exponential backoff for 429 errors
- **Session Management**: Consistent headers and connection reuse

### UI Testing (`ui_tests.py`)
- **Resilient Locators**: Explicit waits and graceful element detection
- **Cross-Browser Ready**: ChromeDriver auto-management
- **Smart Test Isolation**: Skip unavailable elements without failure
- **Headless Execution**: Configurable browser options

### Load Testing (`locustfile.py`)
- **Realistic Simulation**: 1-3 second think time between requests
- **Mixed Workload**: GET/POST requests in realistic ratios
- **Safe Limits**: Conservative rates to respect API terms

## Load Testing
```
# Web Interface (Recommended)
cd tests
locust -f locustfile.py
# Open http://localhost:8089

# Command Line
```
locust -f locustfile.py --headless -u 5 -r 1 -t 1m

```

##  Test Coverage
- **API**: User CRUD ops, authentication, error handling
- **UI**: Page loading, navigation, forms, critical elements
- **Performance**: Concurrent user simulation, response time metrics

##  Features
- Automated HTML reporting
- Retry mechanisms for flaky tests
- Headless browser execution
- Configurable load testing parameters
- Professional project structure

---
*QA Automation Intern Assignment - Showing API, UI & Performance Testing*
