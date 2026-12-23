# MWS GPT Model Selection Assistant

[Read in Russian](README_RU.md)

I built this assistant for an internship assignment. It helps a developer choose a model from **MWS GPT Model Hub** for a particular workload and budget. Google ADK handles the conversation. A Python service filters the catalog, ranks candidates and calculates the estimated bill from the published prices.

The assistant supports chat, coding, analysis and embeddings. It fetches the MWS catalog at runtime and compares standard and promotional prices.

## How a request moves through the service

| Component | Responsibility |
| --- | --- |
| [HTTP API](mws_assistant/api.py) | Accept requests in the OpenAI API format |
| [Google ADK agent](mws_adk_app/agent.py) | Collect requirements and call `run_mws_assistant()` |
| [Coordinator](mws_assistant/coordinator.py) | Pass the same request through the Python modules below |
| [Catalog](mws_assistant/mws_catalog.py) | Fetch, parse and cache MWS model data |
| [Recommendation](mws_assistant/recommendation.py) | Filter and rank candidates |
| [Estimation](mws_assistant/estimation.py) | Calculate cost at standard and promotional rates |
| [Reporting](mws_assistant/reporting.py) | Return `input_data`, `recommended_models`, `calculations` and `limitations` |

[Architecture diagram](docs/architecture.png) | [Detailed design in Russian](docs/architecture_overview.md)

## Local setup

Create an environment and install the dependencies.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Copy [.env_example](.env_example) to `.env` and set the service account key, endpoint and model. Keep the populated file local.

```env
OPENAI_API_KEY=<MWS_SERVICE_ACCOUNT_KEY>
OPENAI_API_BASE=https://<your-endpoint>/v1
MODEL_NAME=qwen3-235b-instruct
PYTHONUTF8=1
```

Start the API.

```powershell
.venv\Scripts\python.exe -m mws_assistant.api
```

The server listens at the following address.

```text
http://127.0.0.1:8080
```

For the ADK web interface, run this command from the repository root and select `mws_adk_app`.

```powershell
adk web
```

To run the API with Docker Compose instead, use the following command.

```powershell
docker compose up --build api
```

## HTTP API

Use `GET /health` to check the service and `GET /v1/models` to list models. Send messages to `POST /v1/chat/completions`. Set `stream=True` for server-sent events. Supply `user` and reuse the session ID through `session_id` or the `X-Session-Id` header to continue a conversation.

```powershell
$body = @{
  model = "mws-assistant"
  messages = @(
    @{
      role = "user"
      content = "Recommend an inexpensive embedding model"
    }
  )
  stream = $false
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
  -Uri "http://127.0.0.1:8080/v1/chat/completions" `
  -Method POST `
  -ContentType "application/json" `
  -Body $body
```

## Tests and examples

```powershell
.venv\Scripts\python.exe -m pytest -q
```

The tests cover request validation, model selection, cost estimates, API responses, sessions, streaming and the catalog cache. The [review guide](docs/reviewer_guide.md) and [sample Qwen conversations](docs/reviewer_runs/qwen3-235b-instruct) are in Russian.

## Limits

Sessions and the catalog cache live in memory and disappear when the process restarts. Standard responses include token usage. The streaming route does not yet include a separate usage block. The price estimator approximates the 24-hour rule with daily totals.

The parser depends on the MWS site's HTML structure. Further work includes regression tests for layout changes, persistent storage, usage reporting in streams and tests for more complex follow-up questions.
