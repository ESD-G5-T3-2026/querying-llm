# query-llm

Python microservice that orchestrates LLM-based summary generation. Fetches a prompt template from the prompt service, renders it with the supplied insights, and calls the LLM service to produce a summary.

## Stack

- Python 3.11, FastAPI, uvicorn
- httpx for downstream HTTP calls

## Configuration

| Variable | Description | Required |
|----------|-------------|----------|
| `QUERYING_LLM_PROMPT_BASE_URL` | Base URL of the prompt service | Yes |
| `QUERYING_LLM_LLM_BASE_URL` | Base URL of the LLM service | Yes |
| `QUERYING_LLM_DEFAULT_PROMPT_ID` | Prompt ID to use for generation | No (default: `summary-v2.1`) |
| `QUERYING_LLM_PROMPT_VERSION` | Prompt version label | No (default: `2.1.0`) |
| `QUERYING_LLM_TIMEOUT_MS` | Downstream request timeout in ms | No (default: `15000`) |

## Running locally

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Or via Docker:

```bash
docker build -t query-llm .
docker run -p 18085:8000 \
  -e QUERYING_LLM_PROMPT_BASE_URL=http://host.docker.internal:18091 \
  -e QUERYING_LLM_LLM_BASE_URL=http://host.docker.internal:18093 \
  query-llm
```

Service will be available at `http://localhost:18085`.

## API

Swagger UI: `http://localhost:18085/docs`

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/api/v1/querying-llm/config/current-prompt-id` | Get active prompt ID |
| `POST` | `/api/v1/querying-llm/summary:generate` | Generate a summary |

### Generate — `POST /api/v1/querying-llm/summary:generate`

```json
{
  "clubId": 1,
  "eventIds": [42, 43],
  "insights": [
    {
      "id": "d305ede5-36dd-4d83-b405-2920dae32ac4",
      "clubId": 1,
      "eventId": 42,
      "body": { "whatHappened": "Great turnout" },
      "status": "PUBLISHED"
    }
  ]
}
```

`insights` is optional — if empty, returns a default "no insights" message without calling the LLM. `eventIds` are deduplicated and sorted before processing.

**Response**

```json
{
  "summaryText": "...",
  "modelName": "llama3.2",
  "temperature": 0.7,
  "clubId": 1,
  "eventIds": [42, 43],
  "insightCount": 1,
  "generatedAt": "2026-03-31T10:00:00Z"
}
```

## Health check

```
GET /health
```
