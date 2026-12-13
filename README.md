# Lab 10: Agentic AI Multi-Agent Research & Topic Research Lab

A two-part AI/ML engineering project demonstrating **pre-trained Large Language Model (LLM) orchestration via APIs**—no model training is performed. It combines a **CrewAI multi-agent workflow** in Google Colab with a **Node.js/Express Topic Research Lab** web application that compares Groq and Google Gemini side by side on live Google Search results.

---

## Project Overview

1. **CrewAI Multi-Agent System (`notebooks/Lab10_CrewAI.ipynb`)**
   - Uses **CrewAI** with **SerperDevTool** (Google Search), **Google Gemini** (with automatic model probing and fallback), and optional **Groq** chat models as backup.
   - Includes a fault-tolerant `run_safe` runner with error classification, retries, timeouts, model fallback, and four hands-on exercises on agent behavior.

2. **Topic Research Lab Web App (`web-app/`)**
   - A lightweight **Express** backend (`POST /api/research`) + single-page frontend (`public/index.html`) that searches Google via **Serper**, builds a grounded prompt with citations, and queries **Groq** and **Google Gemini** in parallel using `Promise.allSettled`.

---

## Architecture

### 1. CrewAI Multi-Agent Flow (Notebook)

```text
Topic
  │
  ▼
[Senior Researcher] ──(SerperDevTool web search)──► Grounded Research Report + Outline
  │
  ▼
[Senior Writer] ──────────────────────────────────► 4-Paragraph Markdown Article
  │
  ▼ (Exercise 4: optional 3-agent crew)
[Fact-Check Editor] ──(compares article vs report)─► Unsupported Claims + Corrected Article
```

- **Secret & Model Discovery**: Reads `GOOGLE_API_KEY`, `SERPER_API_KEY`, and optional `GROQ_API_KEY` from Colab Secrets (or environment variables), verifies Serper, probes available Gemini Flash models in parallel, and filters Groq models to chat-capable models (excluding audio/TTS/guard models such as `whisper-large-v3`).
- **Safe Runner (`run_safe`)**: Wraps `crew.kickoff_async` in `asyncio.wait_for`, classifies `401/403`, `404`, `429`, `503`, timeouts, and network errors, retries transient failures, and falls back across active models.

### 2. Web App API Flow (`web-app/`)

```text
Browser (public/index.html)
  │  POST /api/research { topic }
  ▼
Express Server (server.js)
  │
  ├──► 1. Serper API (https://google.serper.dev/search) -> top 6 organic sources
  │
  └──► 2. Promise.allSettled([askGroq(prompt), askGemini(prompt)])
            ├──► Groq Chat Completions API (llama-3.3-70b-versatile by default)
            └──► Gemini generateContent API (gemini-2.5-flash by default)
  │
  ▼
JSON Response: { topic, sources, groq, gemini }
```

Because Groq and Gemini run inside `Promise.allSettled`, if one provider fails (rate limit, invalid key, or outage), the other provider's output and the Serper sources are still returned and displayed in the UI.

---

## Project Structure

```text
.
├── notebooks/
│   └── Lab10_CrewAI.ipynb       # CrewAI multi-agent lab notebook + exercises
├── web-app/
│   ├── public/
│   │   └── index.html           # Topic Research Lab frontend UI
│   ├── .env.example             # Environment variable placeholders (no secrets)
│   ├── package.json
│   ├── package-lock.json
│   └── server.js                # Express backend with Serper + parallel Groq/Gemini
├── .gitignore
├── LICENSE                      # MIT License
└── README.md
```

---

## Features

- **Automatic Model Probing & Fallback**: Discovers working Gemini Flash models for your API key and ranks them by latency; falls back to chat-capable Groq models if Gemini is unavailable.
- **Fault-Tolerant Execution**: Timeouts, retry backoff, and error classification (`503`, `429`, `403`, `404`, timeout) in the notebook; `Promise.allSettled` partial-failure isolation and 30s fetch timeouts in the web app.
- **Grounded Generation with Citations**: Both the CrewAI Researcher and the Express backend inject live Google search results from Serper to reduce hallucinations.
- **Markdown Artifact Export**: Saves generated notebook articles to `output/<topic_slug>.md` with optional Colab zip download.

---

## Tech Stack

- **Notebook**: Python, CrewAI, `crewai_tools` (`SerperDevTool`), LiteLLM, `requests`, `asyncio` (Google Colab)
- **Web App**: Node.js (v18+ native `fetch`), Express (`^4.19.2`), `dotenv` (`^16.4.5`), HTML/CSS/Vanilla JS
- **External APIs**: Serper (Google Search), Google Gemini API, Groq API

---

## API Key Sources

Create free-tier API keys from the official portals below:

| Service | Environment / Secret Name | Where to Get It |
|---|---|---|
| **Serper (Google Search)** | `SERPER_API_KEY` | https://serper.dev |
| **Groq** | `GROQ_API_KEY` | https://console.groq.com |
| **Google Gemini** | `GOOGLE_API_KEY` (notebook) / `GEMINI_API_KEY` (web app) | https://aistudio.google.com/apikey |

---

## Setup & Usage

### Part 1: CrewAI Notebook (`notebooks/Lab10_CrewAI.ipynb`)

1. Open `notebooks/Lab10_CrewAI.ipynb` in **Google Colab**.
2. Open the **Secrets** panel (🔑 icon on the left sidebar) and add:
   - `GOOGLE_API_KEY` (required unless using Groq)
   - `SERPER_API_KEY` (required for web search)
   - `GROQ_API_KEY` (optional backup)
   Turn **Notebook access** **ON** for each secret.
   *(If running outside Colab, export the same names as environment variables.)*
3. Run all cells **in order from top to bottom**.
   - If Colab prompts you to **Restart runtime** after Step 1 (`!pip install`), restart the runtime and continue from **Step 2** without re-running Step 1.

### Part 2: Topic Research Lab Web App (`web-app/`)

1. Requires **Node.js v18+** (for built-in `fetch` and `AbortSignal.timeout`).
2. Install dependencies:
   ```powershell
   cd web-app
   npm install
   ```
3. Create `.env` from `.env.example` and add your keys:
   ```powershell
   Copy-Item .env.example .env
   ```
   Edit `web-app/.env`:
   ```env
   SERPER_API_KEY=your_serper_key
   GROQ_API_KEY=your_groq_key
   GEMINI_API_KEY=your_gemini_key
   ```
4. Start the server:
   ```powershell
   npm start
   ```
5. Open `http://localhost:3000` in your browser, enter a topic, and click **Search**.

---

## In-Lab Exercises & What They Demonstrate

1. **Exercise 1 — Verbose Trace**: Inspects the Researcher's `Using Tool` logs from Step 8 to count search calls and identify redundant queries—demonstrating agent tool-use efficiency and planning behavior.
2. **Exercise 2 — Temperature `0.0` vs `1.0`**: Runs the same prompt at `temperature=0.0` (deterministic, focused, consistent phrasing) vs `temperature=1.0` (higher lexical variety and creative framing)—demonstrating the accuracy vs creativity trade-off.
3. **Exercise 3 — Removing the Search Tool (Hallucination Test)**: Runs the Senior Researcher with `tools=[]` on a niche/recent comparison (`manus ai vs v0.app`) to observe ungrounded claims the model cannot verify—demonstrating why RAG / web search grounding is critical.
4. **Exercise 4 — Third Agent: Fact-Check Editor**: Adds a `Fact-Check Editor` agent (`context=[t1, t2]`) that audits the Senior Writer's draft against the Researcher's report, flags unsupported/subjective claims, and outputs a corrected article—demonstrating multi-agent verification loops.

---

## Troubleshooting

| Issue / Status | Likely Cause | Fix |
|---|---|---|
| **HTTP `403` (Gemini)** | Invalid/revoked key, API key restriction, Generative Language API disabled on the Google Cloud project, or region/billing block. | Generate a new key at https://aistudio.google.com/apikey, verify no restrictive HTTP/IP rules block it, and update `GOOGLE_API_KEY` / `GEMINI_API_KEY`. |
| **HTTP `429` (Rate Limit / Quota)** | Free-tier requests-per-minute or daily quota exhausted on Gemini, Groq, or Serper. | Wait a few minutes (notebook `run_safe` waits 10–20s and falls back to another model), switch to a lite model, or check usage in your provider dashboard. |
| **HTTP `503` (Service Unavailable)** | Temporary upstream model overload or high demand (common on preview Gemini models). | Retry after a short delay or let the notebook's fallback list switch to the next active model. |
| **Groq `BadRequestError` on `whisper-large-v3`** | Selecting a speech-to-text/audio model for chat completions. | Fixed in `Lab10_CrewAI.ipynb` Step 4 by filtering out `whisper`, `tts`, `guard`, and embedding models and prioritizing chat models like `llama-3.3-70b-versatile`. |
| **`SERPER_API_KEY` missing / no search tool** | Secret name mismatch (`Serper_API` vs `SERPER_API_KEY`) or Step 3 skipped in Colab. | Ensure the secret is named `SERPER_API_KEY` with Notebook access ON, and run Steps 2 and 3 before Step 6. |

---

## Limitations

- **API Quota & Latency**: Relies on third-party free-tier APIs; rate limits (`429`) and temporary outages (`503`) can interrupt runs.
- **No Persistent Memory or Fact Database**: The web app performs single-turn search-and-summarize without multi-turn chat history or caching.
- **Prompt Language in Web App**: `web-app/server.js` instructs the LLMs to write summaries in Roman Urdu (matching the course lab UI), while the CrewAI notebook generates English markdown articles.

---

## Future Work

- Add caching for Serper search results to save API quota during repeated queries.
- Stream Groq and Gemini responses via Server-Sent Events (SSE) in the web app.
- Support configurable output language (English / Urdu / Roman Urdu) in the UI.
- Add automated unit/integration tests with mocked HTTP providers in `web-app/`.
