# Daybreak Agent 🌅
[![CI Pipeline](https://github.com/AliAdanPro/daybreak-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/AliAdanPro/daybreak-agent/actions/workflows/ci.yml)

> **AWS Builder Center Weekend Agent Challenge Winner (Jul. 2026):** Read the architecture write-up — [Weekend Agent Challenge: DayBreak — the morning brief that writes itself](https://builder.aws.com/content/3GdZOr6eF0NaewoIWikF0ZpLV6i/weekend-agent-challenge-daybreak-the-morning-brief-that-writes-itself)

An event-driven, serverless AI agent deployed on AWS that autonomously aggregates external API data and generates daily briefings using Amazon Bedrock.

## 🏗️ Architecture & Tech Stack
*   **Compute:** AWS Lambda (Python 3.x)
*   **AI/LLM:** Amazon Bedrock (Nova Micro) via `boto3`
*   **Orchestration:** Amazon EventBridge Scheduler (Cron Scheduling)
*   **Delivery:** Amazon SNS (Email Notifications)
*   **Integrations:** Open-Meteo API, RSS Feeds
*   **Security:** AWS IAM (Least-Privilege Execution Roles)
*   **Containerization:** Docker (`python:3.12-slim` with non-root `USER daybreak`)

## ⚙️ Core Workflow
1.  **Trigger:** Amazon EventBridge Scheduler wakes the Lambda function on a defined schedule.
2.  **Ingestion:** Python fetches live forecast data from Open-Meteo and headlines from public RSS feeds.
3.  **Processing:** Amazon Bedrock synthesizes the raw payloads into a natural-language daily briefing (with a plain-text fallback mechanism if an upstream API or LLM call fails).
4.  **Delivery:** The final briefing is published through Amazon SNS to the subscriber inbox.

## 🧪 Quality, Testing & CI/CD
*   **Automated Local Mocking:** Pytest suite (`tests/`) using Moto (`mock_aws` for SNS) and `unittest.mock` (`@patch` interceptors) to validate external JSON/XML payloads, Bedrock Converse calls, and plain-text fallback delivery without triggering live AWS billing.
*   **Containerized Runtime:** `Dockerfile` based on `python:3.12-slim` running under an isolated non-root user (`daybreak`) for reproducible local execution.
*   **CI Pipeline:** GitHub Actions workflow (`.github/workflows/ci.yml`) running on `ubuntu-latest` (Python `3.12`) executing `python -m pytest -v tests/` automatically on pushes and pull requests to `main`.
