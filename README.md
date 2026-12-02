# API Client Project

A resilient Python REST API client built with `requests` and `python-dotenv`, featuring session reuse, smart retry logic, exponential backoff with jitter, `Retry-After` support, and memory-efficient pagination.

## Key Features

- **Session Reuse:** Shares default authentication and `Content-Type` headers across requests via `requests.Session`.
- **Smart Retry Policy:** Retries only on `429` (rate limit) and `5xx` server errors; fails fast on `4xx` client errors (`400`, `401`, `403`, `404`).
- **Exponential Backoff + Jitter:** Prevents thundering-herd retries (`min(60, (2^N - 1) + jitter)`).
- **`Retry-After` Respect:** Honors server-provided `Retry-After` headers when present.
- **Generator Pagination:** `APIClient.paginate()` streams records page-by-page without loading entire responses into memory.
- **Fail-Fast Configuration:** Raises `EnvironmentError` at initialization if the required API key environment variable is missing.

## Repository Structure

```text
api_client_project/
├── api_client.py           # APIClient implementation (retry, backoff, pagination)
├── test_retry_after.py     # Unit tests for Retry-After header parsing
├── test_retry_backoff.py   # Retry & backoff tests against httpbin.org
├── test_pagination.py      # Pagination test against JSONPlaceholder
├── requirements.txt        # requests, python-dotenv, urllib3
├── .env.example            # Environment variable template
├── ANSWERS.md              # Written design & HTTP retry answers
├── QUICKSTART.txt          # Step-by-step quickstart guide
└── README.md               # Detailed API reference & examples
```

## Quick Start

```bash
cd api_client_project
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` to set `API_KEY`, then use `APIClient`:

```python
from api_client import APIClient

with APIClient(base_url="https://api.example.com", api_key_env_var="API_KEY") as client:
    response = client.get("users", params={"page": 1})
    for item in client.paginate("users", result_key="data", per_page=50):
        print(item)
```

## Running Tests

```bash
cd api_client_project
python test_retry_backoff.py
python test_pagination.py
```

For full API documentation, parameters, and examples, see [`api_client_project/README.md`](api_client_project/README.md).
