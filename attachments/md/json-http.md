---
layout: reference
title: JSON & HTTP prep
description: A Python live coding reference for fetching JSON over HTTP, following pagination, handling API errors, and reading and writing JSON files.
permalink: /json-http-prep/
---

# Python interview reference

```sh
# Start the practice API from the repository root.
python3 ramp-practise/mock-interview/server.py

# In another terminal: -i shows status, headers, and body.
curl -i 'http://127.0.0.1:8765/v1/transactions'

# -sS hides progress but shows curl errors. json.tool indents the body.
curl -sS -H 'Authorization: Bearer interview-demo-token' \
  'http://127.0.0.1:8765/v1/transactions' | python3 -m json.tool

# Save the Python block as interview.py in the repository root.
./ramp-practise/exercises/.venv/bin/python interview.py
./ramp-practise/exercises/.venv/bin/python interview.py --token wrong
```

```python
import argparse
import json
from datetime import date, datetime
from pathlib import Path
from urllib.parse import urlencode, urljoin
from urllib.request import Request, urlopen
from zoneinfo import ZoneInfo
import requests


# Start here: fetch and parse one JSON response.
def load_json_api(url, token):
    response = requests.get(
        url,
        headers={"Authorization": f"Bearer {token}"},
        timeout=10,
    )
    response.raise_for_status()
    return response.json()


# Follow next links. An empty page is fine if it still has a next link.
def iter_transactions(base_url, token, fetch_json=load_json_api):
    url = urljoin(base_url, "/v1/transactions")
    while True:
        page = fetch_json(url, token)
        yield from page["data"]["transactions"]

        next_link = page["paging"]["next"]
        if next_link is None:
            return
        url = urljoin(url, next_link)


# Collect all rows: records = list(iter_transactions(base_url, token))


# Add readable errors once the request works.
# 401/403: check credentials or access. 404: check the URL. 429: check Retry-After.
def fetch_json_requests(url, token):
    try:
        return load_json_api(url, token)
    except requests.Timeout as error:
        raise RuntimeError(f"Request timed out for {url}") from error
    except requests.ConnectionError as error:
        raise RuntimeError(f"Could not connect to {url}") from error
    except requests.HTTPError as error:
        response = error.response
        request_id = response.headers.get("X-Request-Id", "unavailable")
        raise RuntimeError(f"HTTP {response.status_code} (request ID: {request_id}) for {url}") from error
    except requests.exceptions.JSONDecodeError as error:
        raise RuntimeError(f"Expected JSON from {url}") from error


# Standard-library GET. urljoin joins URLs; urlopen sends the request.
def fetch_json_urlopen(url, token):
    request = Request(url, headers={"Authorization": f"Bearer {token}"})
    with urlopen(request, timeout=10) as response:
        return json.load(response)


# Fetch one account's full payload. urlencode builds the query string.
def fetch_settlements(base_url, token, account):
    endpoint = urljoin(base_url, "/v1/settlements")
    query = urlencode({"account": account})
    return fetch_json_urlopen(f"{endpoint}?{query}", token)


# Convert to the account's time zone before comparing dates.
def settled_rows_for_date(payload, report_date):
    account_zone = ZoneInfo(payload["account"]["timezone"])
    rows = []
    for row in payload["settlements"]:
        if row["state"] != "settled":
            continue
        posted_at = datetime.fromisoformat(row["posted_at"])
        if posted_at.astimezone(account_zone).date() == report_date:
            rows.append(row)
    return rows

# JSON files. Use json.loads(text) if you already have a string.
def load_json(path):
    with open(path, encoding="utf-8") as file:
        return json.load(file)


def save_json(path, data):
    with open(path, "w", encoding="utf-8") as file:
        json.dump(data, file, indent=2)
        file.write("\n")


# Build paths relative to the script: root_to_curr_py = Path(__file__).resolve().parent . gives full path to root


# Parse CLI flags, collect pages, and print the raw rows for inspection.
def main():
    parser = argparse.ArgumentParser(description="Fetch transactions")
    parser.add_argument("--base-url", default="http://127.0.0.1:8765")
    parser.add_argument("--token", default="interview-demo-token")
    args = parser.parse_args()

    try:
        records = list(iter_transactions(args.base_url, args.token, fetch_json_requests))
    except RuntimeError as error:
        raise SystemExit(str(error)) from None

    print(json.dumps(records, indent=2))
    # save_json("output.json", records)


if __name__ == "__main__":
    main()
```
