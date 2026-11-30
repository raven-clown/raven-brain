# DET-AI-Center

The web portal that brings together every AI project my team built for the factory IT group: an AI assistant that answers from company documents, an admin console for all the AIs, a log analysis platform, a finance matching tool and a digital twin of production lines. I built the portal from the first page to every system behind it.

Everything on this page uses sample data. No screen, number or name comes from a live system.

## At a glance

| | |
|---|---|
| Portal | React 19, TypeScript, Vite 6, Tailwind 3, Redux Toolkit, React Router 7, three.js, Recharts. About 970 TypeScript files, 173 of them tests |
| AI backend | Python 3.12 (FastAPI, SQLAlchemy, Alembic) and Go 1.23 services, PostgreSQL with pgvector, MinIO, NATS JetStream, Gotenberg |
| Log platform | Python (FastAPI, parsers, alert watcher) and Go (collector, workers, importer, ops), OpenSearch |
| Finance tool | Python (pandas, FastAPI workers), Go services, PostgreSQL, NATS JetStream |
| Digital Twin | Go service and an AI Center page |
| Delivery | Docker, Docker Compose, GitLab CI/CD, Harbor registry, nginx, rolling deploys with health checks |
| Languages in the product | English interface, answers in Thai, English, Simplified and Traditional Chinese |

## What it is

DET-AI-Center started as the shell split out of the older MES web app: single sign-on, access checks, layout, sidebar and header. Every project was then added as one folder, and one small declaration per project creates its card on the Home page, its About entry, its route, its sidebar item with an icon, its search entry and its access check.

```mermaid
flowchart LR
    Folder["One folder per project\nproject.tsx declaration"] --> Registry["Project registry\n(auto-discovered)"]
    Registry --> Card["Home and About cards"]
    Registry --> Route["Lazy-loaded route"]
    Registry --> Menu["Sidebar item and icon"]
    Registry --> Access["Access check per project\nand per view"]
    DB[("Project list in the database\nedited in AI Monitor")] <--> Registry
```

## Architecture

```mermaid
flowchart LR
    User["Browser\nSSO login"] --> Nginx["nginx\nstatic portal + reverse proxy"]
    Nginx --> Portal["Portal (React 19)\nlazy pages, error boundaries"]
    Nginx --> Edge["Edge (Go, 2 copies)\ntoken check, routing,\nrate limits, request ids"]
    Edge --> Chat["Chat service (Python)\nretrieval and answers"]
    Edge --> Know["Knowledge service (Python)\nsources, prepared docs, tables"]
    Edge --> Media["Media service\nWebP photos and signed links"]
    Edge --> Ident["Identity (Go)\nroles and app access"]
    Edge --> Ana["Analytics (Go)\nusage numbers, audit log"]
    Edge --> LogAPI["Log platform API (FastAPI)\nsearch, issues, assistant"]
    Chat --> AIGW["AI gateway proxy (Go)\nquota share, queue instead of 429"]
    Know --> AIGW
    LogAPI --> AIGW
    AIGW --> Corp["Company AI gateway\nchat, embedding, vision, rerank"]
    Chat --> PG[("PostgreSQL + pgvector")]
    Know --> PG
    Know --> Work["Document workers\nconvert, render, embed"]
    Work --> Store[("MinIO\noriginals, previews, images")]
    Work --> Gotenberg["Gotenberg\nOffice to PDF"]
    Sync["Connectors\nConfluence, SharePoint"] --> Know
    LogAPI --> OS[("OpenSearch")]
    Ops["Ops (Go)\nstart, stop, scale copies"] -.-> Chat
```

How a request flows: the browser goes through nginx to the edge, which checks the single sign-on token, adds the employee id and routes to the right service. Slow work such as a large sync or a document conversion runs as a job in a worker, so chat stays fast. Services only talk to the AI gateway through one proxy that shares the per-minute quota between projects and queues calls instead of failing with a 429.

Sign-in uses the company's single sign-on. The portal keeps the token in session storage, checks it every minute and sends the user back to login when it expires. Roles come from an access endpoint into a typed role list, so a typo in a role name is a compile error. A user without access sees neither the card nor the menu entry, and a typed URL bounces them home. Admin pages check the role in the browser and again on the server.

## The systems

### AI Deltron: the assistant that answers from company documents

An assistant for MES, SAP and general questions that answers from the company's own Confluence and SharePoint documents, with the page image and the source next to every answer.

**Principle:** answer only from knowledge a person has reviewed, show where every statement came from, and say "I don't know" instead of guessing. Questions with a fixed answer are never sent to the AI.

- Three modes (MES, SAP, General) and an Auto mode that picks one. Asked in the wrong mode, it retries once in the right one. Modes are rows in the database, editable in AI Monitor.
- Answers carry numbered source chips with thumbnails of the cited pages. A click opens the document at the right page, and the viewer lists related documents. Support notes with screenshots appear under the step they belong to.
- The waiting bubble shows the steps the bot is working on, and the answer lists only the documents it actually used.
- Fixed suggestion cards (key-user contacts, SAP account requests) give the same answer every time without calling the AI.
- Helpful and Not helpful buttons with a comment, attach files and paste images, convert, translate or summarise a file and download the result, and short chat titles written by the AI that never replace a name the person chose.
- Thai, English, Simplified and Traditional Chinese: the answer follows the asker.

### AI Monitor: the console behind every AI

The admin console for all the AI projects, built so that data is stored better, the AI is easier to tune and every answer is easy to check. A selector at the top of the menu picks the AI.

**Principle:** everything an AI knows or does is visible, reviewable and undoable. Nothing reaches an answer without a person's approval, every change is logged with its before and after, and the same console manages every AI project.

- **Conversations:** every chat with its rating and the documents each answer used.
- **Knowledge:** Sources (the Confluence and SharePoint spaces each team keeps in step), Prepared docs (approve, publish, fix or reject), Support notes (fixes from real support cases, with pictures), Data tables (key users, contacts, error codes, plants).
- **Answering:** Knowledge gaps (questions the AI could not answer or that got a thumbs-down, grouped, so answering one turns it into a support note and an Evaluation question), Evaluation, and Chat review (real chats checked against the documents, old and new answers side by side).
- **Changes, Tools and Modes:** what an update touches, the lookups the AI may call, and who may use which chat mode.
- **AI OpenSearch:** log sources, pulls, files, alerts, workers, notes, usage and audit.
- **Platform:** Projects, People, Roles, Sign-ins, Services (which parts run, copies, scaling), Gateway and health, Settings (answer behaviour and prompts, each change checked before saving) and the Audit log.

### AI OpenSearch: log dashboards, search and summaries

A log analysis platform for the factory's MES. It reads the logs of the API gateway, the routing service, the SMT machine service and the IoT data aggregators, finds what went wrong and explains it in plain words.

**Principle:** counting is done by the search engine and explaining is done by the AI. Only the new bytes of each log are read, every line becomes a structured record that is stored once, numbers come from plain queries, and the AI only explains them, always with the exact time, source and filters it used. Alerts are judged on the logs' own clock, so a catch-up never floods the channel.

```mermaid
flowchart LR
    Logs["Gateway, routing,\nSMT and IoT logs"] --> Collect["Collector and workers (Go)\nnew bytes only"]
    Collect --> Parse["Parsers (Python)\nerrors, failed tests,\nmeasurements"]
    Parse --> OS[("OpenSearch\ndaily indices")]
    OS --> Counts["Counts, time series,\ncrosstab (no AI call)"]
    OS --> Issues["Issues and incidents\nwhere, when, why"]
    Counts --> Pages["Dashboard pages"]
    Issues --> Pages
    OS --> Ask["Ask-the-logs assistant\nanswer plus exact scope"]
    Notes["Meanings from manuals\nand log notes"] --> Ask
    Issues --> Alerts["Teams alerts"]
```

- **Overview and Dashboard:** key numbers, records over time and breakdowns by source, factory and API.
- **Search:** by serial number, order, station, line, machine, API or any text, with filters, record detail and exports.
- **Crosstab:** two dimensions side by side, so the sender of a flood of calls shows up at once.
- **Issues:** every kind of problem counted once, with where, since when and the likely cause, plus the incidents of the period.
- **Database pools:** whether each MES database answers and when its connection pools ran out.
- **Delta IoT:** the machines with status names, and safety or quality stops treated like alarms.
- **Plant 3D:** a navigable 3D plant floor built from the logs, where a zone, a machine or a server turns amber or red when an issue names it.
- **Summaries:** the Ask-AI drawer answers questions over the logs in four languages and every answer carries its exact time, source and filters, so one click opens the records it talks about. Counts, time series and crosstab are plain OpenSearch queries with no AI call, so they stay fast even when the AI gateway is down.

### AI OpenSearch: teaching the log assistant

The log assistant is a second, separate AI from AI Deltron. It learns from the logs themselves.

**Principle:** learn from what the system fails to understand. A line no rule recognizes is kept, shown to a person and turned into a rule, and every taught change is tested by asking the same questions again and comparing old and new answers.

- Lines that no parser rule matches are kept by shape and listed as Format unknown, then turned into parser rules, so a new kind of error never hides.
- Meanings for log codes, machine status names and error codes come from the MES manuals and the machine manuals and are shown beside the records.
- Question sets built from real chat logs are asked again after every change, and the new answers are compared with the old ones.
- A notes page records what the assistant was taught, a usage page counts its calls and an audit page lists every change, each undoable.

### AI Finance

A tool for the Finance team. Each month it finds the same company across SAP customer and vendor exports, puts each under its parent group and adds up sales and purchases per currency. Every number comes from code, and the AI only answers narrow questions such as whether two names are one legal entity.

**Principle:** code calculates, the AI only gives opinions. Its answers are claims that a reference file of known groups outranks and a person can overrule, every decision is stored with who made it and why, and a second run asks nothing new. Pages cover Months, Files, Run (seven steps with live progress), To check, Release, Summary, Groups and partners, Companies, Ranking, Charts, Export (Excel, PDF, Word and PowerPoint in four languages) and Manage for managers. A first Dashboard Finance page inside the MES web app opens only to the Finance role.

### Digital Twin

A first version of a digital twin of the pilot production lines.

**Principle:** build the model from what the factory really recorded and never invent a value. A person confirms or edits each station's spec, and the what-if uses measured cycle times, not assumptions.

A Go service builds a model of each line from the factory's own data, answers line metrics, test value statistics, machine health, warnings and a what-if (add one machine at a station and see the new output per hour), and a page draws each line from left to right with a machine map and a reading guide.

### Home page, Delta World and status page

**Principle:** the portal must stay fast and calm. 3D has a frame budget and stops when it is not visible, motion respects the user's setting, and a server outage is explained instead of showing a broken page.

The Home page is one long scrolling page: a greeting, a 3D factory campus with day and night and work shifts, the apps a person may open, an About section with a 3D character for each project, and a People section with credits. Behind it, Delta World is a three.js scene of a slowly turning planet with factory hubs, vacuum tubes and flying cars. Pieces with the same material are merged into a few dozen draw calls, it runs at most 30 frames a second, it stops while the tab is hidden and shows one still frame for people who ask for less motion. A status page watches for 502, 503, 504 or failed calls, shows a small animated "under maintenance" scene, retries by itself and returns when the server answers. It also tells a missing browser network apart from a server outage.

## How the AI learns from documents

```mermaid
flowchart LR
    Src["Confluence, SharePoint,\nuploads, Excel, old chats"] --> Kept["Kept\noriginals with versions"]
    Kept --> Prep["Prepared\nrewritten in English,\npictures described"]
    Prep --> Rev{"Reviewed\nby the IT team"}
    Rev -->|"approve"| Pub["Published\npassages with team,\nfolder and page"]
    Rev -->|"fix or reject"| Prep
    Pub --> Ans["Answered\ntables first,\nthen passages, with sources"]
    Kept -->|"original changes"| Out["Prepared doc marked outdated,\nlinked docs marked check"]
    Out --> Rev
```

- **Scale:** about 4,900 files, roughly 8 GB, are kept from 8 sources (4 SharePoint folders and 4 Confluence spaces), cut into passages, plus a few manual uploads. The first import from the old system brought in 1,045 documents as about 80,700 passages, which answered MES and SAP questions until the reviewed pipeline filled in. Most sources stay in step with their original every day, and a handful of files that cannot be read are listed so a person can fix them.
- **In use:** since launch the assistant has answered about 2,800 questions for about 340 people, 98.6 percent of them from documents, with a median answer time of about 6.6 seconds.
- **Preparation:** a worker, a person or a Qwen model rewrites each file for the AI and describes its pictures. Every result arrives as "review" and nothing reaches an answer until a person has read it. Publishing and undoing are one click each.
- **Data tables:** five tables were designed (key users, contacts, error codes, plants and MES parameters), filled from prepared documents or Excel sheets after a person confirms the columns. The AI can call lookup tools on them before it answers, at most four steps, with a fallback to plain retrieval.
- **Document graph:** attachments, links, versions, same content and prepared-from links join related passages into retrieval and power "related documents".
- **Change tracking:** a revision number for the knowledge. When an original changes, its prepared document is flagged outdated, linked documents are flagged for checking and an Impact view shows what is affected.
- **Answering:** hybrid search (vector similarity with pgvector plus keyword matching, with a Thai-aware keyword scheme), a rerank step, caps per document and in total, and an "I don't know" answer when nothing is good enough. Embeddings use a Qwen embedding model with 1,024 dimensions, and vision models read scanned pages and pictures.
- **Citations:** passages are labelled in the prompt, the model cites with labels and the service turns them into a list with file, page, snippet and a signed, time-limited link that opens the document at the cited page.
- **Evaluation:** question sets per mode, with expected answers, scored for correct answer, correct source and saying it does not know, run again after every change and every night without writing the chat log.
- **Records:** usage numbers (tokens, latency, throttle waits) are kept for good, and question and answer text is deleted after a set time.

## Languages, tools and delivery by project

| Project | Languages | Delivery and tools |
|---|---|---|
| DET-AI-Center portal | TypeScript, CSS | Vite build to static files behind nginx, Vitest, ESLint |
| AI backend | Python for the AI parts, Go for the shared services | Docker Compose, GitLab CI with a deploy runner, PostgreSQL + pgvector, MinIO, NATS JetStream |
| Log platform | Python for the API and parsers, Go for collecting and importing | Docker Compose, GitLab CI, blue/green API behind nginx, OpenSearch |
| MES web app (Yield Tracker, CTP check, DNI Shipping, API Dashboard pages) | TypeScript, CSS | GitLab CI |
| Finance matching | Python, TypeScript, Go | Docker Compose, GitLab CI, NATS JetStream, PostgreSQL |
| Digital Twin | Go | Docker, GitLab CI |
| Requirement tracking | Python | Docker Compose, SQL Server, MinIO |
| MES REST API | C# (ASP.NET Core) | GitLab CI/CD, Oracle and SQL Server |
| Factory yield, CTP and dashboard tools | TypeScript and C# (.NET 8) | Kubernetes on Rancher, Harbor, GitLab CI/CD, Docker Swarm |

The AI backend repository also receives changes from a teammate. The other repositories are mostly my own work.

## Design decisions worth explaining

- **No secrets in the browser.** Everything under the portal's source ships to every user, so passwords, keys and connection strings live only in the backend. The build fails if a server setting is named like a credential.
- **One place for each kind of setting.** Server addresses for localhost, QA and production live in one file chosen by the build command, and the build stops if a required value is blank. Every API path is in one file. Role names are typed. The old app had these spread across pages and toggled by commenting lines.
- **Layers in big pages.** Components only display, hooks hold the logic, one service class is the only code that calls the API, and the screen logic sits in classes with unit tests.
- **People stay in the loop.** Drafts wait for review, every fact shows its source and every admin change is logged and undoable. Company data stays inside the company, and the AI runs through the company's AI gateway.
- **Honest wording in the interface.** Finance pages never say that a token, a program or the AI did something. Actions are recorded under the employee who made them.
- **Rolling deploys.** Copies of the API move to the new image one at a time while the others stay healthy, and database changes stay backward-compatible for one release.

## Sample screens

All of these are drawn with sample data.

| | |
|---|---|
| ![AI Deltron](images/ai-deltron.png) | ![AI Monitor](images/ai-monitor.png) |
| ![AI OpenSearch Issues](images/ai-opensearch-issues.png) | ![AI OpenSearch Search](images/ai-opensearch-search.png) |
| ![AI Finance](images/ai-finance.png) | ![Digital Twin](images/digital-twin.png) |
| ![Home](images/home.png) | ![Plant 3D](images/plant-3d.png) |
| ![Yield Tracker Report](images/mesapp-yield-tracker.png) | ![CTP check](images/mesapp-ctp-check.png) |
| ![DNI Shipping Report](images/mesapp-dni-shipping.png) | ![AI Monitor Sources](images/ai-monitor-sources.png) |
| ![AI Monitor People](images/ai-monitor-users.png) | ![AI Monitor Overview](images/ai-monitor-overview.png) |

A slide deck of the whole portfolio is in [`portfolio-delta.pptx`](portfolio-delta.pptx), and sample requests and responses for each system are in [`api-examples.md`](api-examples.md).

## See also

[`experience/delta-electronics`](../delta-electronics) for the rest of the work at Delta, and [`experience/architecture.md`](../architecture.md) for more diagrams.
