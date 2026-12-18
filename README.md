# Inference Budget Gateway

Inference gateway with tier routing, budget reservation, account scoped cache, and usage accounting in Python.

![CI](https://github.com/stack-overflow-survivor/inference-budget-gateway/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/badge/license-MIT-blue) ![Python](https://img.shields.io/badge/python-3.11%2B-blue)

**Status:** Working prototype | **Stack:** Python, FastAPI, SQLite | **Run:** `docker compose up`

[Architecture](#system-architecture) · [Capabilities](#core-capabilities) · [Quickstart](#quickstart) · [Benchmarks](#benchmarks-and-evaluation)

![Gateway browser demo](docs/demo.png)

## System Architecture

Each request passes account authentication, tier routing, and an account scoped exact cache lookup. On a cache miss the gateway estimates cost, reserves budget inside a SQLite transaction, then calls the provider.

The reservation settles against provider reported token usage and the receipt records route, charge, and latency. A provider failure with an uncertain outcome keeps the reservation held and blocks automatic retry.

```text
[Client request]
      |
      v
[Account authentication] -> [Tier routing] -> [Exact cache lookup]
      |                                            |
      |                                     cache hit
      v                                            v
[Budget reservation] -> [Provider call] -> [Settle and receipt]
      |
      v
[SQLite ledger and metrics]
```

## Core Capabilities

* **Tier Routing**: Small tier by default, large tier for quality priority, input over 2000 characters, or complexity keywords, with explicit tier override
* **Budget Reservation**: Per request cost cap and daily account allowance checked and reserved in one transaction before dispatch
* **Account Scoped Cache**: Exact request fingerprint with five minute expiry, temperature zero only, isolated per account
* **Idempotent Replay**: Same account and key pair returns the original receipt, and a changed payload returns status 409
* **Usage Accounting**: Integer nanodollar ledger, settle from provider token counts, metrics with cache hits and latency percentiles

## Tech Stack

| Component | Technology | Purpose |
| --- | --- | --- |
| API layer | FastAPI and Pydantic | Request validation and chat completion endpoint |
| Model layer | Demo provider or OpenAI compatible endpoint | Small and large tier generation |
| Data and storage | SQLite with write ahead logging | Ledger, cache, reservations, and metrics |
| Orchestration | Uvicorn and Docker Compose | Local service on port 8012 |
| Evaluation | Pytest and a synthetic eval script | Control flow tests and routing fixture checks |

## Quickstart

### Prerequisites

* **Python**: Version 3.11 or higher for local runs
* **Docker**: Optional, with Docker Compose for the container path
* **Provider key**: Not needed for the default demo provider

### Local setup

1. Clone the repository and enter the project directory:

```bash
git clone https://github.com/stack-overflow-survivor/inference-budget-gateway.git
cd inference-budget-gateway
```

2. Create an environment and install locked dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.lock.txt
```

3. Start the gateway on port 8012:

```bash
uvicorn budget_gateway.app:app --host 127.0.0.1 --port 8012
```

4. Open `http://127.0.0.1:8012` and use the default local access key `local-demo-key`. API documentation sits at `/docs`.

Container path from the repository root:

```bash
docker compose up --build
```

Configuration variables are documented in `.env.example`. The app reads exported shell variables and does not load a `.env` file on its own. Set `MODEL_BASE_URL`, `SMALL_MODEL`, and `LARGE_MODEL` to forward requests to a real model endpoint.

## Benchmarks And Evaluation

Numbers below come from the checked in synthetic evaluation report at `evals/results.json`. The workload sends six distinct prompts twice in demo mode, so repeats should hit the cache.

| Metric | Baseline | Current System | Notes |
| --- | --- | --- | --- |
| Routing fixture matches | Not measured | 12 of 12 | Six prompts sent twice |
| Cache hits | Not measured | 6 of 12 requests | Every repeat hit the cache |
| Charged total in USD | Not measured | 0.0001332 | Illustrative prices, demo provider |
| P50 gateway latency in ms | Not measured | 1.551 | Local demo handling only |
| P95 gateway latency in ms | Not measured | 1.982 | Local demo handling only |
| Tests passing | Not measured | 20 of 20 | Pytest run on Python 3.12.3 |

Reproduce the evaluation and test suite with:

```bash
python -m pytest -q
python evals/run.py
```

These figures check control flow on a small fixture. They say nothing about model quality, routing accuracy on real traffic, or savings against a production workload.

## Project Structure

```text
budget_gateway/   API app, routing and ledger engine, provider adapter, auth helpers
tests/            Pytest suite for cache, budget, idempotency, and accounting behavior
evals/            Synthetic evaluation script and checked in results report
web/              Single page browser workbench served by the API
docs/             Demo image used in this README
compose.yaml      Container service with a persistent data volume
Dockerfile        Python 3.12 slim image running Uvicorn on port 8012
```

## Limits And Next Steps

* **Routing scope**: Cost priority uses the same heuristic as balanced priority, and cache reuse is exact rather than semantic
* **Pricing**: Rates in code are illustrative configuration, and input estimates use byte counts rather than a provider tokenizer
* **Provider scope**: Text messages only, with no streaming, tool calls, or image input, and live endpoint use is tested through mock responses
* **Storage scope**: SQLite fits local coordination and does not provide a distributed reservation service
* **Next step one**: Run the gateway against a real model endpoint and record quality, latency, and cost on a labeled workload
* **Next step two**: Move reservations to PostgreSQL transactions and cache storage to Redis before multi instance use

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
