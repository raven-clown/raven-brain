# API examples

How the APIs behind the DET-AI-Center portal are called and what comes back. Every system in the portal has its own service, so this page goes system by system: what the call is for, the request, the response (trimmed to the useful fields) and what happens behind it.

Everything here is sample data. The host is always `https://api.example.internal`, tokens and employee numbers are placeholders, and every id, order, serial number, line and machine is invented. The shapes of the requests and responses are the real ones, read from the services. Long answers are cut with `...`.

Systems on this page:

1. AI OpenSearch, the log platform (FastAPI)
2. AI Deltron, the chat and knowledge backend (FastAPI)
3. AI Finance (FastAPI)
4. Digital Twin (Go)
5. MES gateway and the MES REST API (gateway calls and ASP.NET Core)

In the curl examples `<token>` is the bearer token of the signed-in person or of a service, and `<employee-no>` is the employee number the portal sends along.

---

## 1. AI OpenSearch: the log platform

Base path: `https://api.example.internal/deltron/ask/logs`. The service reads the logs of the API gateway, the routing service, the SMT machine service and the IoT aggregators from OpenSearch. Counts, time series and crosstabs are plain OpenSearch queries with no AI call. Only the summary and the ask endpoints use the AI.

### 1.1 Search the records

Full-text search over the kept logs, with filters, time range and paging. No AI is involved.

Request

```bash
curl -X POST "https://api.example.internal/deltron/ask/logs/search" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "SN-000123",
    "time_range": "24h",
    "indices": ["gateway-events"],
    "filters": {"test_type": ["ROUTING_UPDATE"], "result_status": ["FAIL"]},
    "top_k": 50,
    "offset": 0,
    "emp_no": "<employee-no>"
  }'
```

Response

```json
{
  "count": 2,
  "total": 2,
  "total_exact": true,
  "documents": [
    {
      "@timestamp": "2026-11-20T09:14:03.512+07:00",
      "factory": "F-01",
      "test_type": "ROUTING_UPDATE",
      "routing_sn": "SN-000123",
      "routing_mo": "MO-1001",
      "routing_line": "L-01",
      "routing_station": "ST-AOI",
      "result_status": "FAIL",
      "error_code": "E-07",
      "source_ip": "10.0.0.21",
      "request_id": "req-0001"
    },
    "..."
  ]
}
```

What happens behind it

- The API turns the body into one OpenSearch query over the daily indices and sorts by time. `time_range` accepts `today`, `yesterday`, `6h`, `7d` or an explicit `2026-11-20 08:00-2026-11-20 18:00`.
- A search that fails is never shown as "nothing found". The API answers 504 with "Search took too long, try again or use a shorter time range" or 502 with "Search failed, try again in a moment".
- When only the total could not be counted, the records still come back and `total_exact` is `false`.
- Database statements inside records are hidden unless the caller has the MES IT role, which is checked from `emp_no`.

### 1.2 Crosstab

Two dimensions side by side, for example which sender is behind a flood of calls in each factory. No AI is involved.

Request

```bash
curl -X POST "https://api.example.internal/deltron/ask/logs/crosstab" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "dim_x": "factory",
    "dim_y": "source_ip",
    "time_range": "24h",
    "top_x": 10,
    "top_y": 5
  }'
```

Response

```json
{
  "total_matched": 18452,
  "rows": [
    {
      "value": "F-01",
      "count": 12010,
      "breakdown": [
        {"value": "10.0.0.21", "count": 9120},
        {"value": "10.0.0.34", "count": 1410},
        "..."
      ]
    },
    {
      "value": "F-02",
      "count": 6442,
      "breakdown": [{"value": "10.0.0.57", "count": 5300}, "..."]
    }
  ]
}
```

What happens behind it

- One nested terms aggregation in OpenSearch. `dim_x` and `dim_y` must be one of `factory`, `source_ip`, `api_name`, `test_type`, `station`, `line`, `wo_mo`, `host`, `machine`, `aggregator`, `level`, `exception_class`, `result_status`, `missing_field`, `db_error_code`. Anything else is a 422.
- `top_x` is at most 30 and `top_y` at most 15. Answers are cached for a short time, and `"fresh": true` skips the cache.
- If OpenSearch fails the crosstab comes back empty (`total_matched` 0 and no rows) and the failure is logged on the server.

### 1.3 Summary with counts and a written explanation

The real counts over the whole matched period, plus a short written summary from the AI.

Request

```bash
curl -X POST "https://api.example.internal/deltron/ask/logs/summary" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"time_range": "24h", "top_n": 5, "response_language": "en", "emp_no": "<employee-no>"}'
```

Response

```json
{
  "total_matched": 18452,
  "aggregations": {
    "factory": [{"value": "F-01", "count": 12010}, {"value": "F-02", "count": 6442}],
    "test_type": [{"value": "ROUTING_UPDATE", "count": 9100}, {"value": "ROUTING_CHECK", "count": 8800}],
    "result_status": [{"value": "PASS", "count": 17900}, {"value": "FAIL", "count": 552}],
    "api_name": ["..."]
  },
  "answer": "About 18,000 records in the last 24 hours. Most come from F-01. Failures are 3 percent, almost all ROUTING_UPDATE at station ST-AOI."
}
```

What happens behind it

- The counts come from OpenSearch over the whole matched set, not from a sample. The AI only writes the explanation from those counts and from short notes taken from the manuals.
- If the AI gateway is down, `answer` is an empty string and the counts are still returned, so the dashboard keeps working.
- Each call is written to a usage log (kind, language, time range, size of the prompt) for the usage page. The usage numbers are kept, the question text follows the retention rule.

### 1.4 Issues of a period

Every kind of problem counted once, with where it happens, since when and the likely cause, plus the incidents of the period.

Request

```bash
curl -X POST "https://api.example.internal/deltron/ask/logs/issues" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"time_range": "7d", "max_groups": 8, "compare": true}'
```

Response

```json
{
  "time_range": {"start": "2026-11-13T09:00:00", "end": "2026-11-20T09:00:00", "interval": "1d"},
  "total": 1280,
  "by_source": [{"source": "gateway", "label": "API Gateway", "count": 1100}, "..."],
  "issues": [
    {
      "id": "iss-0001",
      "source_label": "API Gateway",
      "kind": "db_pool",
      "title": "Connection is not available, request timed out",
      "count": 640,
      "first_seen": "2026-11-18T03:12:00+07:00",
      "last_seen": "2026-11-18T03:31:00+07:00",
      "peak_time": "2026-11-18T03:20:00+07:00",
      "peak_count": 210,
      "where": [{"label": "API", "field": "api_name", "values": [{"value": "/api/example", "count": 400}]}],
      "cause": "The database pool ran out of connections.",
      "check": "Look at the database listener and the pool size first.",
      "previous_count": 0
    }
  ],
  "incidents": ["..."],
  "noise": [],
  "failed_kinds": []
}
```

What happens behind it

- The API groups errors by kind in OpenSearch, merges near-duplicate titles, and adds the incidents that the alert watcher already recorded. Large answers are serialised once on a worker thread so one big read does not hold up other requests.
- `fresh`, `system_only`, `sites` and `buildings` narrow or refresh the answer. A multi-day view may be shown for up to an hour while it is read again in the background.
- If part of the data cannot be read, the kinds that failed are listed in `failed_kinds` and the rest is still returned. A total failure is a 502 with "Issues unavailable".

### 1.5 Newly seen errors, and marking one as looked at

Errors and kinds of record whose pattern was first seen in the last hours. The second call is the only write here and it is limited to the MES IT role.

Request

```bash
curl "https://api.example.internal/deltron/ask/logs/new_errors?hours=24&kind=error" \
  -H "Authorization: Bearer <token>"

curl -X POST "https://api.example.internal/deltron/ask/logs/new_errors/look" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"key": "<pattern-key>", "emp_no": "<employee-no>", "note": "Known, caller fixed", "undo": false}'
```

Response

```json
{
  "errors": [
    {
      "key": "<pattern-key>",
      "kind": "error",
      "source_label": "API Gateway",
      "category": "database",
      "pattern": "Connection is not available",
      "first_seen": "2026-11-20T03:12:00+07:00",
      "last_seen": "2026-11-20T03:31:00+07:00",
      "seen": 640,
      "sites": ["SITE-A"],
      "looked_by": null,
      "looked_at": null
    }
  ],
  "shown": 1, "new": 1, "known": 212, "waiting": 1,
  "by_kind": [{"value": "error", "count": 1}],
  "scanned_until": "2026-11-20T09:10:00+07:00",
  "hours": 24
}
```

```json
{"ok": true}
```

What happens behind it

- A watcher scans every ten minutes and keeps one row per pattern. Patterns known from the first scan are not "new".
- `kind` is `error`, `record` or `format`. The `format` kind lists lines no parser rule matched, folded by shape, so a new kind of line never hides.
- The mark call answers 403 "Only the admin role can mark what was looked at." for other people, and 404 when the key does not exist. `undo: true` takes the mark back.

### 1.6 Database pools

Whether each MES database answers and when its connection pools ran out, read from logs that were already kept. It never connects to a database.

Request

```bash
curl -X POST "https://api.example.internal/deltron/ask/logs/db_pools" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"time_range": "24h", "top_n": 5, "emp_no": "<employee-no>"}'
```

Response

```json
{
  "time_range": {"start": "2026-11-19T09:00:00", "end": "2026-11-20T09:00:00", "interval": "1h"},
  "timestamps": ["2026-11-20T03:00", "2026-11-20T04:00", "..."],
  "series": [640, 0, "..."],
  "total": 640,
  "named": 640,
  "not_named": 0,
  "timed_out": false,
  "pools": [
    {
      "pool": "POOL-A",
      "first_seen": "2026-11-20T03:12:00+07:00",
      "last_seen": "2026-11-20T03:31:00+07:00",
      "series": [640, 0, "..."],
      "peak_time": "2026-11-20T03:00",
      "peak_count": 640,
      "systems": ["..."],
      "top": {"api_name": [{"value": "/api/example", "count": 400}], "...": "..."}
    }
  ]
}
```

What happens behind it

- The numbers come from log records and from the one-minute checks of the alert watcher. Each pool entry also carries the latest database check and how many incidents named it, cut here.
- Only the MES IT role may read it. Anyone else gets 403 "Only the admin role may read the database pools."

### 1.7 Ask the logs (AI)

A question in plain words. The service plans a search, runs real counts, and the AI writes the answer from them. Every answer carries the exact scope it used.

Request

```bash
curl -X POST "https://api.example.internal/deltron/ask/logs" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Why did SN-000123 fail at ST-AOI today?",
    "time_range": "today",
    "response_language": "en",
    "history": [],
    "emp_no": "<employee-no>",
    "app": "det-ai-center"
  }'
```

Response

```json
{
  "query": "Why did SN-000123 fail at ST-AOI today?",
  "answer": "SN-000123 failed twice at ST-AOI with error code E-07 and then passed on the third try. Both failures came from the same test PC (10.0.0.21).",
  "sources": [{"@timestamp": "2026-11-20T09:14:03.512+07:00", "routing_sn": "SN-000123", "result_status": "FAIL", "...": "..."}],
  "trace": {
    "total_ms": 4120,
    "tokens": {"prompt": 2300, "completion": 180, "total": 2480, "estimated": false},
    "steps": [
      {"name": "Plan", "ms": 900, "detail": "Looked up one serial number", "tokens": {"total": 640}},
      {"name": "Search", "ms": 420, "detail": "3 records"},
      {"name": "Answer", "ms": 2800, "detail": "Wrote the answer"}
    ]
  },
  "charts": [{"type": "timeline", "...": "..."}],
  "lookups": [{"field": "routing_sn", "value": "SN-000123"}],
  "export": null,
  "search_scope": {
    "time_range": "today",
    "indices": ["gateway-events"],
    "sites": [],
    "places": [],
    "entities": {"routing_sn": ["SN-000123"]}
  }
}
```

What happens behind it

- `POST /deltron/ask/logs/stream` takes the same body and sends one JSON object per line: `{"type": "begin", "name": ...}` when a step starts, `{"type": "step", "name", "ms", "detail"}` when it ends, then `{"type": "answer", ...}` or `{"type": "error", "message": ...}`. That is how the waiting bubble shows its steps.
- The planner finds serial numbers, orders, stations and lines in the question and counts the whole matched set. Simple questions are answered straight from the counts with no AI call.
- Follow-up questions work from `history` (at most 12 turns) and `summary`, which the page keeps. Nothing is stored by this call except the usage log.
- Calls go through the shared AI gateway proxy, so a busy gateway queues the call instead of failing it with a 429.

---

## 2. AI Deltron: chat and knowledge

Base path: `https://api.example.internal/ai-service/api`. The chat answers from published documents (Confluence, SharePoint, uploads) and keeps the sources next to each answer. The admin routes manage tools, evaluation and modes and need an admin.

### 2.1 Ask a question, with citations

The chat takes a multipart form, the same fields the older chat screen used.

Request

```bash
curl -X POST "https://api.example.internal/ai-service/api/AI/chat" \
  -H "Authorization: Bearer <token>" \
  -F "Message=How do I request a new MES account?" \
  -F "Mode=auto" \
  -F "EmpNo=<employee-no>" \
  -F "SessionId=<session-id>" \
  -F "Language=en"
```

Response

```json
{
  "id": "chatcmpl-0001",
  "model": "<model-name>",
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "Open the account request form in the IT portal and choose MES [1]. Your manager approves it, then IT MES creates the account [2]."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {"prompt_tokens": 2100, "completion_tokens": 96, "total_tokens": 2196},
  "logId": "<log-id>",
  "mode": "mes",
  "autoMode": true,
  "guideImageUrl": null,
  "citations": [
    {
      "n": 1,
      "file_name": "MES Account Request Guide.pdf",
      "page": 3,
      "snippet": "To request a new MES account, open the account request form and choose the system...",
      "score": 0.912,
      "url": "https://wiki.example.internal/pages/12345",
      "download": "/AI/files/<file-id>?exp=<expiry>&sig=<signature>#page=3"
    },
    {
      "n": 2,
      "file_name": "MES Account Approval.docx",
      "page": 1,
      "snippet": "After the manager approves the request, IT MES creates the account within one working day...",
      "score": 0.871,
      "url": null,
      "download": "/AI/files/<file-id>?exp=<expiry>&sig=<signature>"
    }
  ],
  "documents": [
    {"file_name": "MES Account Request Guide.pdf", "download": "/AI/files/<file-id>?exp=<expiry>&sig=<signature>", "url": null}
  ]
}
```

What happens behind it

- With `Mode=auto` the service picks MES, SAP or General from the question and reports the choice in `mode` and `autoMode`. Modes are rows in the database, so they can be changed without a release.
- Retrieval is hybrid (vector plus keyword), then a rerank step with caps per document. The model is told to cite with labels, and the service turns the labels into `citations` with file, page, a 240 character snippet, the rerank score and links.
- `download` is a signed, time-limited link to the kept copy of the original, so it opens without a Confluence or SharePoint login. For PDFs it ends in `#page=N`. An expired or altered link answers 403 "this link has expired, ask again to get a new one".
- The design also reserves `page_image_url` and `figure_urls` per citation, for thumbnails of the cited page and its pictures. They are not part of the response shown above.
- Errors: 413 for a file over 25 MB, 503 when the AI gateway is not configured, 500 `{"error": true, "message": "..."}` for an unexpected failure, and a busy gateway gives `{"error": true, "message": "The AI service is busy right now...", "logId": "..."}`.

### 2.2 A question the documents cannot answer

When nothing good enough is found, the chat says so and cites nothing.

Request

```bash
curl -X POST "https://api.example.internal/ai-service/api/AI/chat" \
  -H "Authorization: Bearer <token>" \
  -F "Message=What is the cafeteria menu on Friday?" \
  -F "Mode=mes" \
  -F "EmpNo=<employee-no>" \
  -F "Language=en"
```

Response

```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "I could not find this in the published MES documents, so I would rather not guess. You can ask in General mode or contact the IT team."
      },
      "finish_reason": "stop"
    }
  ],
  "logId": "<log-id>",
  "mode": "mes",
  "autoMode": false,
  "guideImageUrl": null,
  "citations": [],
  "documents": []
}
```

What happens behind it

- The log row is saved as "abstained". Questions like this feed the Knowledge gaps page in AI Monitor, where answering one turns it into a support note and an evaluation question.
- The same applies to a thumbs-down. The rating is sent with `POST /AI/feedback` and the body `{"logId": "<log-id>", "rating": 0, "comment": "..."}`, which answers `{"message": "Thanks for the feedback."}` or 404 when the chat is not found.

### 2.3 The tools the AI may call

The lookups the model can use before it answers, and a test box to try one. Admins only.

Request

```bash
curl "https://api.example.internal/ai-service/api/admin/tools" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>"

curl -X POST "https://api.example.internal/ai-service/api/admin/tools/find_error" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>" \
  -H "Content-Type: application/json" \
  -d '{"mode": "mes", "args": {"code": "E-07"}}'
```

Response

```json
{
  "tools": [
    {"name": "find_key_user", "description": "The business key user, plant MES owner and IT contact of a plant, factory or BU.", "parameters": {"type": "object", "properties": {"plant": {"type": "string"}, "bu": {"type": "string"}}, "required": []}},
    {"name": "find_error", "description": "The meaning, cause and fix of an error code or error message, written exactly as the user saw it.", "parameters": {"...": "..."}},
    {"name": "list_contacts", "description": "Who to contact for a team, system, module or topic.", "parameters": {"...": "..."}},
    {"name": "query_table", "description": "Rows of one data table whose columns contain the given values.", "parameters": {"...": "..."}},
    {"name": "search_documents", "description": "Passages of the published documents that answer a question, with document name and page.", "parameters": {"...": "..."}},
    {"name": "get_document", "description": "The text of one published document by its id, or one page of it.", "parameters": {"...": "..."}}
  ]
}
```

```json
{
  "table": "error_codes",
  "rows": [
    {"values": {"code": "E-07", "meaning": "Wrong mark or dot", "fix": "Check the label and run the test again"}, "source": "Error code list"}
  ]
}
```

What happens behind it

- The list is the same tool specification the model receives. During a chat the model may call tools for at most four steps, then it answers, and if tools fail the chat falls back to plain retrieval.
- A tool returns rows with their source table, or passages with document and page. An unknown tool name is a 404 "no such tool".
- Admin routes need the `X-Emp-No` header. The service accepts the person from a configured list, the admin table, or the MES admin role. Otherwise it answers 401 "X-Emp-No header missing" or 403 "not an admin".

### 2.4 Run an evaluation

A set of questions with expected answers is asked again after every change. The run scores correct answer, correct source and saying "I do not know".

Request

```bash
curl -X POST "https://api.example.internal/ai-service/api/admin/eval/runs" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>" \
  -H "Content-Type: application/json" \
  -d '{"mode": "mes"}'

curl "https://api.example.internal/ai-service/api/admin/eval/runs/<run-id>" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>"
```

Response

```json
{
  "id": "<run-id>",
  "mode": "mes",
  "status": "done",
  "started_at": "2026-11-20T01:00:00+00:00",
  "finished_at": "2026-11-20T01:06:41+00:00",
  "started_by": "<employee-no>",
  "revision": 128,
  "total": 40,
  "done": 40,
  "correct": 34,
  "source_ok": 36,
  "abstain_ok": 3,
  "score": 85.0,
  "error": null,
  "results": [
    {
      "id": 9001,
      "question_id": "<question-id>",
      "question": "How do I request a new MES account?",
      "answer": "Open the account request form in the IT portal...",
      "sources": ["MES Account Request Guide.pdf"],
      "correct": true,
      "source_ok": true,
      "abstained": false,
      "note": null,
      "latency_ms": 5200
    },
    "..."
  ]
}
```

What happens behind it

- The first call answers at once with the new run (status `running`) and the work continues in the background. Poll the second call until `status` is `done`.
- `revision` is the revision number of the knowledge when the run started, so a score can be tied to a version of the documents.
- Errors: 409 "a run of this mode is still going", 400 "this mode has no active questions yet", 503 when the AI gateway is not configured.
- `GET /admin/eval/runs/<run-id>/compare` lists each question against the last finished run as `fixed`, `broke`, `still_right`, `still_wrong`, `not_judged` or `new`. `POST /admin/eval/results/<result-id>/note` turns a wrong answer into a draft support note for a person to check and publish.

---

## 3. AI Finance

Base path: `https://api.example.internal/finance/api`. Each month the service reads SAP customer and vendor exports, finds the same company across them, groups companies under a parent and adds up sales and purchases per currency. The AI only answers narrow questions such as whether two names are one legal entity. A month is called a report and is named by its period, for example `2026-10`.

### 3.1 Who am I

Request

```bash
curl "https://api.example.internal/finance/api/auth/me" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>"
```

Response

```json
{
  "kind": "user",
  "source": "portal",
  "username": "<employee-no>",
  "display_name": "<name>",
  "email": "<email>",
  "role": "finance",
  "active": true
}
```

What happens behind it

- There are three kinds of caller: a person signed in to the portal (portal token plus `X-Emp-No`), a local account with a session cookie, and a service token for automation. Service tokens have a scope: `upload`, `knowledge` or `review`.
- The role is `finance`, `it` or `admin`. The portal decides who has which role, and the service asks it, so a person without access gets 403 "AI Finance is not open to you; ask for it in AI Monitor".
- With a cookie, changes must also send `X-AIFinance: 1`, otherwise 403. A token in the `Authorization` header does not need it.
- Every request is logged with the caller, route, status and time for the monitor page.

### 3.2 Upload files and start a run

Request

```bash
curl -X POST "https://api.example.internal/finance/api/reports/2026-10/files" \
  -H "Authorization: Bearer <token>" \
  -F "kind=customer" \
  -F "file=@customers-2026-10.xlsx"

curl -X POST "https://api.example.internal/finance/api/reports/2026-10/run" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>" \
  -H "Content-Type: application/json" \
  -d '{}'
```

Response

```json
{
  "id": 41,
  "kind": "customer",
  "filename": "customers-2026-10.xlsx",
  "size": 482113,
  "uploaded_by": "<employee-no>",
  "uploaded_at": "2026-11-02T08:30:00+07:00",
  "source": "web",
  "kind_guessed": false,
  "files": ["..."]
}
```

```json
{
  "status": "running",
  "running": true,
  "overall": 0.214,
  "steps": [
    {"key": "read", "status": "done", "fraction": 1.0},
    {"key": "normalize", "status": "running", "fraction": 0.5},
    {"key": "exclude", "status": "waiting", "fraction": 0.0},
    {"key": "match", "status": "waiting", "fraction": 0.0},
    {"key": "group", "status": "waiting", "fraction": 0.0},
    {"key": "check", "status": "waiting", "fraction": 0.0},
    {"key": "summarize", "status": "waiting", "fraction": 0.0}
  ],
  "error": null
}
```

What happens behind it

- Upload answers 201 with the stored file. If `kind` is not `customer` or `vendor` the service guesses it and sets `kind_guessed`. A file over the size limit is a 413, and a non-uploader gets 403 "needs the it role or an upload token". Automation uploads with a service token and the source shows as `nifi`.
- Starting a run answers 202 right away. The work runs in a worker, and `GET /reports/2026-10/progress` returns the same progress shape for any copy of the backend, because progress is stored with the month.
- The seven steps are read, normalize, exclude, match, group, check and summarize. `overall` is 1.0 once the report is in `review`, `ready` or `released`.

### 3.3 Questions waiting for a person, and answering them

Matches the AI was unsure about wait in a To check list. A person answers, and the answer applies from the next run.

Request

```bash
curl "https://api.example.internal/finance/api/reports/2026-10/review?lang=en&filter=pending&page=1" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>"

curl -X POST "https://api.example.internal/finance/api/reports/2026-10/answers" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>" \
  -H "Content-Type: application/json" \
  -d '{"keys": ["<decision-key>"], "answer": "yes"}'
```

Response

```json
{
  "separator": " | ",
  "columns": [
    {"title": "Name A", "numeric": false, "note": "", "parts": null, "list": ""},
    {"title": "Name B", "numeric": false, "note": "", "parts": null, "list": ""},
    {"title": "AI answer", "numeric": false, "note": "", "parts": null, "list": ""}
  ],
  "rows": [["Example Trading Co., Ltd.", "Example Trading Company", "yes"]],
  "keys": ["<decision-key>"],
  "total": 1,
  "page": 1,
  "pages": 1,
  "note": "Rows 1 to 1 of 1"
}
```

```json
{"saved": 1, "message": "Saved 1 answer", "note": "answers apply from the next run of this month"}
```

What happens behind it

- Tables come in pages of 100 rows with `page`, `pages` and `total`, and can be searched and sorted on the server.
- The answers body takes `yes`, `no` or `null` to clear an answer. Anything else is a 422, and an empty `keys` list is a 422 "choose at least one question".
- A reviewer token sees a cut-down page with only names, the question and the AI answer, without money, codes or file names.
- The answer is saved under the signed-in person and the action is written to the audit log. The wording of `message` depends on the language.

### 3.4 Release, then read the summary

Request

```bash
curl -X POST "https://api.example.internal/finance/api/reports/2026-10/release" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>" \
  -H "Content-Type: application/json" \
  -d '{"force": false}'

curl "https://api.example.internal/finance/api/reports/2026-10/overview?lang=en" \
  -H "Authorization: Bearer <token>" \
  -H "X-Emp-No: <employee-no>"
```

Response

```json
{
  "period": "2026-10",
  "status": "released",
  "records": 5230,
  "companies": 3112,
  "groups": 1480,
  "review_items": 0,
  "created_by": "<employee-no>",
  "run_by": "<employee-no>",
  "run_at": "2026-11-02T08:55:00+07:00",
  "released_by": "<employee-no>",
  "released_at": "2026-11-02T09:40:00+07:00",
  "error": null
}
```

```json
{
  "has_result": true,
  "scope": "__all__",
  "tiles": [
    {"key": "records", "label": "Records", "value": "5,230", "note": "..."},
    {"key": "companies", "label": "Companies", "value": "3,112", "note": "..."},
    {"key": "groups", "label": "Groups", "value": "1,480", "note": "..."},
    {"key": "money", "label": "Total sales (USD)", "value": "12,400,000", "note": "..."}
  ],
  "tabs": [{"key": "summary", "label": "Summary", "count": 0, "attention": false, "detail": false}, "..."],
  "narrative": "Sales and purchases are shown per currency. 14 groups appear as both customer and vendor.",
  "charts": ["..."],
  "status": ["Took 94 seconds", "AI calls: 212", "..."]
}
```

What happens behind it

- Only a finished run can be released. Otherwise 409 "2026-10 is running; only a finished run can be released". When questions are still waiting the answer is 409 "N item(s) still wait for a person...", unless `force` is true.
- Release sends a notice to the Finance list. After release the Finance role can read the month, and before that the month is hidden from them (404). `POST /reports/<period>/withdraw` takes it back.
- Every number comes from code. The narrative is the only text written by the AI and it is built from those numbers.
- Exports are `GET /reports/<period>/download/<kind>?detail=standard&lang=en`, as a file in Excel, PDF, Word or PowerPoint. `detail=full` is for IT only (403 otherwise), and each download is written to the audit log.
- Errors share one shape, `{"detail": "..."}`.

---

## 4. Digital Twin

Base path: `https://api.example.internal/twin`. A Go service builds a model of each pilot production line from the factory's own test data and answers line metrics, machine health, warnings and a what-if. Responses are JSON, errors are `{"error": "..."}` with 400, 403, 404, 405 or 500. Times are written like `2026-11-24T21:36:56.000+07:00`.

### 4.1 Lines

The pilot lines of every site, with the last build and its quality grade.

Request

```bash
curl "https://api.example.internal/twin/pilots" \
  -H "Authorization: Bearer <token>"
```

Response

```json
{
  "window": "7d",
  "sites": [
    {
      "site": "SITE-A",
      "lines": [
        {
          "factory": "F-01",
          "line": "L-01",
          "state": "pilot",
          "last_run": {
            "built_at": "2026-11-24T21:36:56+07:00",
            "state": "built",
            "error": "",
            "stations": 8,
            "sampled": 1600,
            "sn_paths": 241,
            "quality": {"order_pct": 86, "cycle_pct": 100, "yield_pct": 100, "machine_pct": 100, "grade": "ready to review"},
            "metrics": {"line_balance_pct": 52.1, "fpyr_pct": 86.7, "bottleneck": "ST-FUNCTION", "bottleneck_ct_s": 8.6, "output_per_hour": 418},
            "last_good": "2026-11-24T21:36:56+07:00"
          },
          "confirmed": {"by": "<employee-no>", "at": "2026-11-25T09:00:00+07:00", "built_at": "2026-11-24T21:36:56+07:00"}
        }
      ]
    }
  ]
}
```

What happens behind it

- `state` is `pilot` or `waiting`. `last_run` and `confirmed` can be null. `grade` is `ready to review`, `partial` or `too few stations`.
- The model is built from a sample of recent test records of the last seven days.

### 4.2 One line with its stations

Request

```bash
curl "https://api.example.internal/twin/spec?site=SITE-A&factory=F-01&line=L-01" \
  -H "Authorization: Bearer <token>"
```

Response

```json
{
  "site": "SITE-A",
  "factory": "F-01",
  "line": "L-01",
  "window": "7d",
  "built_at": "2026-11-24T21:36:56+07:00",
  "source": {"records_in_window": 70191, "sampled": 1600, "sn_paths": 241},
  "models": [{"model": "MODEL-100", "records": 1600}],
  "metrics": {"line_balance_pct": 52.1, "fpyr_pct": 86.7, "bottleneck": "ST-FUNCTION", "bottleneck_ct_s": 8.6, "output_per_hour": 418, "stations_used": 7},
  "stations": [
    {
      "name": "ST-AOI",
      "order": 1,
      "records": 6597,
      "results": {"PASS": 5776, "FAIL": 821},
      "yield_pct": 87.55,
      "cycle": {"gaps": 196, "median_s": 1.7, "p90_s": 3.1, "batched": false},
      "machines": [{"machine_no": "MC-0001", "records": 200, "cycle": {"median_s": 1.7}}],
      "test_items": [
        {"group": "G-01", "item": "Item-A", "unit": "mH", "lower": "2.5", "upper": "3.0", "records": 200, "out_of_limits": 0, "value_min": 2.61, "value_median": 2.73, "value_max": 2.88, "margin_pct": 54.0}
      ],
      "top_errors": [{"code": "E-07", "desc": "Wrong mark or dot", "records": 170}],
      "edit": null
    },
    "..."
  ],
  "confirmed": null,
  "missing": []
}
```

What happens behind it

- `line_balance_pct` is the sum of cycle times divided by the bottleneck cycle time times the number of stations. `fpyr_pct` is the product of the station yields. `output_per_hour` is 3600 divided by the bottleneck cycle time, times the yield. Any of them can be null.
- `cycle.batched` is true when records arrive in bursts, and then the gap is not a cycle time. `margin_pct` is how far the median value is from the nearer limit, and is null when a limit is missing.
- Saving a station edit (`PUT /spec/edit`) and confirming a line (`POST /spec/confirm`) are switched off unless the service runs with edits on, and they read the acting employee from the `X-Actor` header.

### 4.3 What-if

Compute what happens if a station gets another machine, a different cycle time or yield. Nothing is stored.

Request

```bash
curl -X POST "https://api.example.internal/twin/whatif" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "site": "SITE-A", "factory": "F-01", "line": "L-01",
    "hours_per_day": 20,
    "stations": [
      {"name": "ST-FUNCTION", "machines": 2},
      {"name": "ST-AOI", "yield_pct": 95}
    ]
  }'
```

Response

```json
{
  "baseline": {
    "output_per_hour": 418,
    "output_per_day": 8360,
    "bottleneck": "ST-FUNCTION",
    "line_yield_pct": 86.7,
    "stations": [{"name": "ST-AOI", "order": 1, "ct_s": 1.7, "machines": 1, "effective_ct_s": 1.7, "yield_pct": 87.55}, "..."]
  },
  "changed": {"output_per_hour": 551, "bottleneck": "ST-HIPOT", "...": "same shape as baseline"},
  "change_pct": 31.9
}
```

What happens behind it

- `machines` defaults to 1, `ct_s` defaults to the observed median (or the confirmed standard time) and `hours_per_day` defaults to 20. The effective cycle time of a station is its cycle time divided by its machines.
- The result is computed from the stored spec of the line, so the line must have been built. Errors use the `{"error": "..."}` shape.

### 4.4 Machines summary

Every machine of a site in a small form for the overview, grouped by aggregator, with the groups that have the most stopped machines first.

Request

```bash
curl "https://api.example.internal/twin/machines/map?site=SITE-A" \
  -H "Authorization: Bearer <token>"
```

Response

```json
{
  "date": "2026-11-26",
  "reported_from": "2026-10-04T00:18:06.016",
  "reported_to": "2026-11-26T05:04:07.793",
  "total": 2763,
  "counts": {"run": 1118, "wait": 674, "stop": 207, "off": 764},
  "groups": [
    {
      "aggregator": "SITE-A:AGG-01",
      "area": "AREA-01",
      "total": 120,
      "counts": {"run": 60, "wait": 20, "stop": 30, "off": 10},
      "machines": [{"m": "MC-0001", "s": "stop", "l": "Error alarm", "p": "BLD-1/FLR-2"}]
    }
  ]
}
```

What happens behind it

- `state` is `run`, `wait`, `stop` or `off`, worked out from the machine's status code. `GET /twin/machines?site=SITE-A&state=stop&q=MC-&limit=200` returns the full rows with the day's run, wait and error seconds, number of stops, utilization and yield.
- The place comes from the subnet workbook, and the factory and area from the aggregator name, so neither is the station.
- `GET /twin/warnings?site=SITE-A` lists slower cycles, yield drops and machine problems against each line's own history. It stays empty until three days are kept.

---

## 5. MES gateway and the MES REST API

Two kinds of API sit around MES. The gateway is the front door used by test programs and machines to check and update the routing of a product. The MES REST API (ASP.NET Core) serves reports and tools to the web apps and to other systems.

### 5.1 Gateway: check and update a routing

A test PC asks whether a serial number may enter a station, then records the result. Both are the same endpoint with a different `testType`.

Request

```bash
curl -X POST "https://api.example.internal/tdc/test-data" \
  -H "tokenID: <token>" \
  -H "sign: <sign>" \
  -H "Content-Type: application/json" \
  -d '{
    "factory": "F-01",
    "testType": "ROUTING_CHECK",
    "routingData": "SN-000123}MO-1001}MODEL-100}L-01}SECTION-1}GROUP-AOI}ST-AOI}}}",
    "testData": []
  }'

curl -X POST "https://api.example.internal/tdc/test-data" \
  -H "tokenID: <token>" \
  -H "sign: <sign>" \
  -H "Content-Type: application/json" \
  -d '{
    "factory": "F-01",
    "testType": "ROUTING_UPDATE",
    "routingData": "SN-000123}MO-1001}MODEL-100}L-01}SECTION-1}GROUP-AOI}ST-AOI}}PASS}<employee-no>}MC-0001}prog-1}}}}}}}}}",
    "testData": [["Item-A", "2026-11-20 09:14:03", "", "Ls", "mH", "3.0", "2.5", "0", "2.73", "", "2026-11-20 09:14:04", "0"]]
  }'
```

Response

```json
{"result": "OK", "description": "OK"}
```

```json
{"result": "FAIL", "description": "THE NEXT GROUP CONTAIN [GROUP-FUNC]"}
```

What happens behind it

- `routingData` is one string with fields separated by `}`, and the order of the fields depends on `testType`. Empty fields keep their `}`. ROUTING_CHECK has 9 fields (serial number, MO, model, line, section, group, station, sub-program, sub-program version) and ROUTING_UPDATE adds the error code, `PASS` or `FAIL`, employee, machine, test program and more.
- The caller identifies itself with the `tokenID` header and signs the call with `sign`, a signature made from a per-client secret, the sorted parameters and the body. A wrong signature is refused by the gateway before MES sees the call.
- The usual order is: read the work orders, read the line layout, `ROUTING_CHECK`, test, `ROUTING_UPDATE`. The MO, line, section, group and station sent must be the values read from MES, not typed or hard-coded. Typical `FAIL` descriptions are "STATION NOT EXIST OR INVALID", "MO NOT EXIST", "ROUTE END", "SN_NOT_INPUT [MES]" and "SN_REPEAT".
- The same endpoint serves about 55 test types, for example `GET_STATION_QTY` (the pass count of a station, with no serial number) and `GET_SN_INFO`.
- A caller that calls the same API faster than the configured interval gets refused with "No Frequent Access" and that call is not processed. The portal's log platform reads these gateway logs, which is how a client that skips the check or floods the gateway is found.

### 5.2 Gateway: read the MO list and the line layout

Read-only lookups on the same gateway that give a client the values for the routing calls.

Request

```bash
curl "https://api.example.internal/QueryData/MOList?FACTORY=F-01&GETDATA_TYPE=1&MO_TYPE=0&EMP_NO=<employee-no>&LINE_NAME=L-01&sign=<sign>" \
  -H "tokenID: <token>"

curl "https://api.example.internal/QueryData/LineInfo?FACTORY=F-01&LINE_NAME=L-01&EMP_NO=<employee-no>&sign=<sign>" \
  -H "tokenID: <token>"
```

Response

```json
{
  "Result": "OK",
  "Message": [
    {"MO_NUMBER": "MO-1001", "MODEL_NAME": "MODEL-100", "LINE_NAME": "L-01"}
  ]
}
```

```json
{
  "Result": "OK",
  "Message": [
    {"LINE_NAME": "L-01", "SECTION_NAME": "SECTION-1", "GROUP_NAME": "GROUP-AOI", "STATION_NAME": "ST-AOI"},
    {"LINE_NAME": "L-01", "SECTION_NAME": "SECTION-1", "GROUP_NAME": "GROUP-FUNC", "STATION_NAME": "ST-FUNCTION"}
  ]
}
```

What happens behind it

- `GETDATA_TYPE` 0 means work orders created in the last 180 days, 1 means planned from 7 days back to 8 days ahead. `MO_TYPE` 0 is mainline and 1 is SMT. Passing `LINE_NAME=ALL` to `LineInfo` returns every line.
- The sign is made over the sorted parameters. A failure comes back as `{"Result": "FAIL", "Message": "Fail Message"}`.

### 5.3 MES REST API: yield report

The yield tracker reads yield by model and station from the factory schemas. Routes live under `/api/yield-report` and a second set under `/api/v2/yield-report`.

Request

```bash
curl "https://api.example.internal/api/yield-report?from=20261101&to=20261107&factory=SCHEMA_A&model=MODEL-100&line=L-01" \
  -H "Authorization: Bearer <token>"
```

Response

```json
{
  "rows": [
    {
      "PERIOD_TYPE": "DAY",
      "PERIOD_LABEL": "20261101",
      "MODEL_NAME": "MODEL-100",
      "GROUP_NAME": "GROUP-AOI",
      "INPUT": 1200,
      "FAIL": 36,
      "YIELD": 97.0,
      "CUST_CODE": "CUST-01",
      "SCHEMA": "SCHEMA_A",
      "SUB_MODEL": null,
      "LINE_NAME": "L-01",
      "MO_NUMBER": "MO-1001",
      "FACTORY": "F-01"
    },
    "..."
  ],
  "notFoundModels": []
}
```

What happens behind it

- `from` and `to` are required as `YYYYMMDD`. `factory`, `model`, `custCode` and `line` take comma-separated lists. A bad date, `to` before `from`, an unknown factory or a search that resolves to too many models is a 400 with a plain sentence.
- If none of the models exist in any schema the answer is a 404. Models that were not found are reported in `notFoundModels` when others were found.
- Lookup lists such as `/cust-codes`, `/lines`, `/factories` and `/station-sequence` fill the filters. Answers are cached for a short time so repeated report views never reach the live database again.
- When the server is busy the call answers 429 `{"success": false, "message": "..."}` with `Retry-After: 30`. Any other failure is a 500 with `{"success": false, "message": "..."}`.

### 5.4 MES REST API: quality blocks

Read-only access to blocked and unblocked quality events, built so it can never load the live database heavily.

Request

```bash
curl "https://api.example.internal/api/QualityBlock?schema=SCHEMA_A&from=2026-11-20T00:00&to=2026-11-21T00:00&blockStatus=Blocked&limit=2" \
  -H "Authorization: Bearer <token>"
```

Response

```json
{
  "Schema": "SCHEMA_A",
  "Area": "SITE-A",
  "From": "2026-11-20T00:00:00",
  "To": "2026-11-21T00:00:00",
  "Count": 2,
  "NextAfterId": 880002,
  "FromCache": false,
  "Rows": [
    {
      "ID": 880001,
      "FACTORY_AREA": "F-01",
      "PROD_PLANT": "PLANT-1",
      "LINE": "L-01",
      "MODEL_NAME": "MODEL-100",
      "MO_NUMBER": "MO-1001",
      "SERIAL_NUMBER": "SN-000123",
      "OCCURE_TIME": "2026-11-20T09:14:03",
      "BLOCK_STATUS": "Blocked",
      "BLOCK_TYPE": 3,
      "BLOCK_TYPE_TEXT": "Station consecutive failures",
      "GROUP_NAME": "GROUP-AOI",
      "STATION_NAME": "ST-AOI",
      "DEFECT_QTY": 4,
      "QUALITY_EVENT_ID": "DET_F-01_PLANT-1_2026-11-20_880001"
    },
    "..."
  ]
}
```

```json
{"Error": "INVALID_PARAMETER", "Message": "blockType 12 is not known. Use 0 to 8", "Field": "blockType", "RetryAfterSeconds": null}
```

What happens behind it

- Paging uses a cursor. Send `afterId` with the `NextAfterId` of the previous answer. `limit` is 1 to 100 for the read call. A second call, `/api/QualityBlock/pull`, takes up to 500 rows and a 7 day window for system-to-system pulls, while the read call allows 30 days.
- Filters (`factory`, `prodPlant`, `lineName`, `modelName`, `moNumber`) are limited to letters, digits and a few symbols, 40 characters at most. An unknown parameter name is rejected with `UNKNOWN_PARAMETER`, so a typo is never silently ignored. `GET /api/QualityBlock/schemas` lists the schemas, parameters, block types and the limits.
- The table has no time index, so the service finds the starting row by probing ids and then reads by id. It checks that an id index exists, and answers 503 `NOT_AVAILABLE` if a schema cannot be read safely.
- Limits per caller: 30 reads a minute and 10 pulls a minute, one request at a time. A breach is a 429 with `Retry-After`, with codes such as `TOO_MANY_REQUESTS`, `ONE_AT_A_TIME` and `BUSY`. A database failure is 502 `DATABASE_ERROR` with the note that it is not caused by the request.

### 5.5 MES REST API: shipping report and CTP check

Two more routes with the same style. The shipping report traces material by invoice, MO or pallet. The CTP check compares line, MO and equipment code between two systems.

Request

```bash
curl "https://api.example.internal/api/dni-shipping/pallet?pallets=PALLET-0001,PALLET-0002&page=1&pageSize=200" \
  -H "Authorization: Bearer <token>"

curl "https://api.example.internal/api/CTP/check-ctp?mesSource=SCHEMA_A&lineName=L-01" \
  -H "Authorization: Bearer <token>"
```

Response

```json
{
  "Search": "pallet",
  "Total": 2,
  "Truncated": false,
  "Page": 1,
  "PageSize": 200,
  "Count": 2,
  "FromCache": false,
  "Columns": ["PALLET_NO", "CARTON_NO", "SHIPPING_SN", "MO_NUMBER", "MODEL_NAME", "ROUTE_NAME", "LINE_NAME", "SECTION_NAME", "GROUP_NAME", "STATION_NAME", "IN_STATION_TIME"],
  "Rows": [
    {"PALLET_NO": "PALLET-0001", "CARTON_NO": "CARTON-001", "SHIPPING_SN": "SHIP-000123", "MO_NUMBER": "MO-1001", "MODEL_NAME": "MODEL-100", "LINE_NAME": "L-01", "STATION_NAME": "ST-PACK", "IN_STATION_TIME": "2026-11-20T10:02:00"},
    "..."
  ]
}
```

```json
[
  {
    "cfxLineName": "L-01-CFX",
    "scLineName": "L-01",
    "scStatus": "RUN",
    "moNumber": "MO-1001",
    "flag": "OK",
    "equipmentCode": "MC-0001",
    "routeCode": "ROUTE-1",
    "mesStatus": "RUN"
  }
]
```

What happens behind it

- The shipping search has three routes (`/invoice`, `/mo`, `/pallet`) and `GET /api/dni-shipping/info` lists the parameters, examples and limits. It is read only, returns at most 20,000 rows, pages of at most 1,000, and one caller may run 20 searches a minute.
- A search that takes more than 30 seconds is cut and answered with 504 `TIMEOUT`. The error body has the same shape as the quality block one: `Error`, `Message`, `Field` and `RetryAfterSeconds`.
- The CTP check needs `mesSource` and at least one of `lineName`, `moNumber` or `equipmentCode`. Otherwise it is a 400 `{"error": "..."}`. The SQL is kept in a table, not in code, and the schema names are used only after they are checked.

---

## Conventions

Authentication

- The portal sends the single sign-on token as `Authorization: Bearer <token>` and the employee number as `X-Emp-No` (or `X-Actor` for the Digital Twin edits). The edge in front of the services checks the token and adds the employee id. Services behind it also check roles themselves, for example an admin role for the log platform's write and database pool calls, `admin` for AI Monitor routes and `finance`, `it` or `admin` for AI Finance.
- AI Finance also accepts service tokens with a scope (`upload`, `knowledge`, `review`) for automation, and a session cookie with `X-AIFinance: 1` on changes.
- Gateway calls use `tokenID` and `sign` headers instead. The AI backend can also require an `X-API-Key` header and an allow-list of callers, and it tags every call with an `x-request-id` that comes back in the response headers.
- Signed document links (`exp` and `sig` in the query) open a kept file without a login and stop working when they expire.

Error shape

- FastAPI services answer `{"detail": "plain sentence"}` with 400, 401, 403, 404, 409, 413, 422, 502, 503 or 504. The AI chat answers `{"error": true, "message": "..."}`.
- The Go Digital Twin answers `{"error": "..."}`.
- The MES REST API answers `{"Error": "CODE", "Message": "sentence", "Field": "name", "RetryAfterSeconds": 10}` for the newer routes, `{"success": false, "message": "..."}` for the yield report and `{"error": "..."}` for the CTP check. The gateway answers `{"result": "FAIL", "description": "..."}` or `{"Result": "FAIL", "Message": "..."}`.
- A failed read is never shown as an empty result. Search failures are 502 or 504 with a message, and only a few read-only dashboards fall back to an empty answer while logging the cause.

Paging

- The log search uses `top_k` (up to 200) and `offset`. The quality block API uses a cursor, `afterId` with the `NextAfterId` of the previous answer. The shipping report uses `page` and `pageSize`. AI Finance tables use `page` with 100 rows a page and return `pages` and `total`. Digital Twin lists take `limit`.

Time ranges

- The log platform takes `time_range` as `today`, `yesterday`, `Nh`, `Nd` or `YYYY-MM-DD HH:MM-YYYY-MM-DD HH:MM`. The quality block API takes `from` and `to` as ISO dates or times, with a default window of 24 hours and a maximum of 30 days (7 for pulls). The yield report takes `YYYYMMDD`. Times in answers carry the local offset.

Rate limits and load protection

- The gateway refuses calls faster than the configured interval ("No Frequent Access").
- The quality block API allows 30 reads or 10 pulls a minute per caller, and the shipping report 20 searches a minute. A breach is a 429 with a `Retry-After` header and a code in the body. The yield report answers 429 with `Retry-After: 30` when the server is busy.
- The log platform allows only a few live channels at a time: the WebSocket takes six and then closes with code 1013, and the event stream answers 429. The page then reads again on its own.
- AI calls from every service go through one gateway proxy that shares the per-minute quota and queues calls instead of failing them. AI Finance has its own setting for AI calls per minute.
- Heavy reads are capped, cached for a short time and given timeouts, so a dashboard can never load the live database.
