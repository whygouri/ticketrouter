# TicketRouter - CI Failure Analysis

## Purpose
Document CI failures encountered during GitHub Actions validation,
their root causes, and the fixes implemented.

## Failure 1: Missing HTTPX dependency

### Symptom
GitHub Actions failed during API test dependency collection.

### Root cause
Starlette TestClient requires HTTPX. The clean GitHub Actions
environment did not have HTTPX installed.

### Fix
Added HTTPX explicitly to CI dependency installation:

pip install "pytest>=8.0" "httpx>=0.27"

## Failure 2: API test fixture setup error

### Symptom
API tests failed during fixture setup after HTTPX was installed.

### Root cause
FastAPI lifespan startup initialized the real model predictor
and overwrote the mock predictor assigned before startup.

### Fix
Assigned the mock predictor after FastAPI startup:

with TestClient(app) as test_client:
    app.state.predictor = MockPredictor()
    yield test_client

## Verification

- Complete local test suite: 11 passed.
- GitHub Actions backend validation: successful.
- GitHub Actions frontend validation: successful.

## Conclusion
The failures were resolved by installing HTTPX and correcting
the API test fixture initialization order.
