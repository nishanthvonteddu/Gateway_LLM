# Gateway LLM

<p align="center">
  <img src="gateway_banner.png" alt="Gateway LLM Banner" width="100%">
</p>

A high-performance, local FastAPI gateway designed to route LLM calls across **7 free/local providers** with zero-config failovers, smart rate-limit queueing, exponential backoffs, and local SQLite analytics. 

---

## 🌟 Key Features

*   **⚡ Automatic Failover**: If a provider is down, overloaded, or rate-limited, requests are instantly routed to the next candidate in your priority list.
*   **⏳ Local Cooldowns & Rate-Limiting**: Enforces strict local cooldowns (e.g., requests-per-minute, requests-per-day, tokens-per-minute) on the client side to prevent upstream API blocking.
*   **🔄 Smart Backoff**: Automatically handles `429` (Quota/Rate Limits), `5xx` (Server Errors), timeouts, and auth errors by locking out the failing provider for a dynamic duration.
*   **📊 SQLite Telemetry**: Automatically logs latencies, token usage, success states, and failover chains into a local SQLite database (`gateway.db`).
*   **💻 Unified Python Client**: A drop-in, one-file Python SDK (`client.py`) that acts as a single interface to query any provider or failover route.
*   **🖥️ Live Dashboard**: A web-based status dashboard demonstrating RPM/TPM usage, cooldown states, and daily metrics.

---

## 🗺️ Routing & Failover Architecture

```mermaid
graph TD
    A[Client Request] --> B[Router resolves shortcuts]
    B --> C{Specific Provider requested?}
    C -->|Yes| D[Check provider limits & backoff]
    C -->|No| E[Walk prioritized LLM_ORDER list]
    E --> F{Provider Eligible?}
    F -->|No: In Cooldown/Backoff| G[Try next provider]
    F -->|Yes| H[Call Provider API]
    D --> H
    H --> I{Success?}
    I -->|Yes| J[Record metrics & Return Response]
    I -->|No: Error 429/5xx/Auth| K[Trigger Backoff & Cooldown]
    K --> L{Is Failover Allowed?}
    L -->|Yes| E
    L -->|No| M[Return Error Response]
```

---

## 📁 Repository Structure

*   📁 **`static/`**: Dashboard frontend assets.
    *   📄 [dashboard.html](file:///Users/work/Downloads/llm_gateway/static/dashboard.html): Live web dashboard.
    *   📄 [help.html](file:///Users/work/Downloads/llm_gateway/static/help.html): Comprehensive onboarding document with instructions on obtaining keys.
*   📄 [main.py](file:///Users/work/Downloads/llm_gateway/main.py): FastAPI server, API endpoints, request validation, and server-sent streaming configuration.
*   📄 [router.py](file:///Users/work/Downloads/llm_gateway/router.py): Evaluates provider candidacy, tracks rate limits (RPM/RPD/TPM), and manages backoff status.
*   📄 [providers.py](file:///Users/work/Downloads/llm_gateway/providers.py): Provider wrapper adapters translating native responses (Google, Ollama, OpenAICompat) to a single schema.
*   📄 [client.py](file:///Users/work/Downloads/llm_gateway/client.py): Python SDK containing the client logic for easy importing.
*   📄 [db.py](file:///Users/work/Downloads/llm_gateway/db.py): Implements database logs for telemetry using SQLite.
*   📄 [run.sh](file:///Users/work/Downloads/llm_gateway/run.sh): Script to build the virtual environment (`.venv`) and bootstrap the server.
*   📄 [API_GUIDE.md](file:///Users/work/Downloads/llm_gateway/API_GUIDE.md): Complete list of API endpoints, status schemas, and raw HTTP payloads.

---

## 🚀 Step-by-Step Setup

### 1. Configure Keys
Create a `.env` file in the root of the project (or in the parent directory) containing your API credentials:

```bash
# Provider API Keys
GEMINI_API_KEY=AIzaSy...
NVIDIA_API_KEY=nvapi-...
NVIDIA_MODEL=mistralai/mistral-nemotron
GROQ_API_KEY=gsk_...
CEREBRAS_API_KEY=csk-...
OPEN_ROUTER_API_KEY=sk-or-v1-...
GITHUB_ACCESS_TOKEN=github_pat_...

# Local Ollama Configuration (No key needed)
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=gemma4:31b

# Router Overrides
LLM_ORDER=ollama,gemini,nvidia,groq,cerebras,openrouter,github
GATEWAY_PORT=8099
```

### 2. Boot the Server
Run the bootstrap script to create the environment, install dependencies, and start uvicorn:
```bash
./run.sh
```

### 3. Open the Dashboard
Visit `http://localhost:8099` in your browser to view your live performance stats, logs, and provider statuses.

---

## 💻 Code Examples

Use the unified Python client [client.py](file:///Users/work/Downloads/llm_gateway/client.py) to integrate the gateway into your applications.

### Basic Prompt (Auto-Failover)
```python
from client import ask

# Routes query automatically to the first available provider
response = ask("Explain backpropagation in one sentence.")
print(response)
```

### Advanced Chat Configuration
```python
from client import LLM

llm = LLM()

response = llm.chat(
    prompt="What are the main components of a transformer block?",
    provider="n", # Specific provider: "g" (Gemini), "n" (NVIDIA), "gr" (Groq), etc.
    temperature=0.3,
    max_tokens=1024
)

print(f"Answer: {response['text']}")
print(f"Provider: {response['provider']} | Latency: {response['latency_ms']}ms")
```

### Streaming Outputs
```python
from client import LLM

llm = LLM()
for chunk in llm.stream("Write a short story about an AI learning to paint."):
    print(chunk, end="", flush=True)
```

---

## 📊 Detailed API Docs
For full documentation on raw HTTP request schemas, endpoints, and status metrics, please refer to the **[API Reference Guide](file:///Users/work/Downloads/llm_gateway/API_GUIDE.md)**.
