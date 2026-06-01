# Integration Notes — Generic API

Guidance for integrating the portal-bulk-editor workflow into any OpenAI-compatible API, LangChain agent, or custom LLM system.

---

## Token limits

| Model tier | Context window | Recommended approach |
|---|---|---|
| 8K tokens (GPT-3.5-turbo etc.) | Tight | Use `system-prompt.md` only; omit workflow-spec; load audit trail template as a separate user message at run end |
| 32K tokens | Comfortable | Include `system-prompt.md` + `workflow-spec.md` in system message |
| 128K+ tokens (GPT-4o, Claude 3.x, Gemini 1.5+) | No constraint | Include all files; add full data file inline |

The `system-prompt.md` in this adapter is self-contained and does not depend on `workflow-spec.md` or `master-prompt.md` being present. For smaller context windows, `system-prompt.md` alone is sufficient.

---

## Memory handling

This workflow is stateful — it must track which entries have been processed and which have not. Implement one of the following approaches:

### Option A — File-based state (recommended)
After each successful entry, append the `idx` and `recordId` to a local state file (e.g. `run_state.json`). On resume, load this file and skip already-processed entries. This is the most resilient approach.

### Option B — In-context state
Pass a running list of completed `idx` values in each API call. Suitable for short runs (<50 entries) where the list stays within context limits.

### Option C — External database
For large-scale or production deployments, write state to a database (SQLite, Redis, Postgres). The agent writes a row per entry with status and timestamp. On resume, query for incomplete entries.

---

## Tool / function call hooks

For agents with tool-calling capability (OpenAI function calling, LangChain tools, etc.), define these tools:

```json
[
  {
    "name": "navigate_to_url",
    "description": "Navigate the browser to a given URL",
    "parameters": {
      "url": { "type": "string" }
    }
  },
  {
    "name": "execute_javascript",
    "description": "Execute JavaScript in the current browser page context",
    "parameters": {
      "code": { "type": "string" }
    }
  },
  {
    "name": "read_file",
    "description": "Read a file from the local filesystem",
    "parameters": {
      "path": { "type": "string" }
    }
  },
  {
    "name": "write_file",
    "description": "Write content to a file on the local filesystem",
    "parameters": {
      "path": { "type": "string" },
      "content": { "type": "string" }
    }
  }
]
```

The agent uses `navigate_to_url` + `execute_javascript` for each portal entry. `read_file` loads the data source. `write_file` saves the audit trail and run state.

---

## Batching and rate limits

- Process entries **sequentially**, not in parallel — most portals do not support concurrent sessions from the same user
- Add a configurable delay between entries (default: 0ms — the portal's own page load time is sufficient in most cases)
- If the portal enforces rate limits, add a 1–2 second delay between entries via a `sleep` call in the injection script

---

## LangChain integration example

```python
from langchain.chat_models import ChatOpenAI
from langchain.agents import initialize_agent, AgentType
from langchain.tools import Tool

# Load the system prompt
with open('platform-adapters/generic/system-prompt.md', 'r') as f:
    system_prompt = f.read()

# Define tools
tools = [
    Tool(name="navigate_to_url", func=browser.navigate, description="Navigate browser to URL"),
    Tool(name="execute_javascript", func=browser.execute_js, description="Execute JS in browser"),
    Tool(name="read_file", func=read_file, description="Read a local file"),
    Tool(name="write_file", func=write_file, description="Write to a local file"),
]

llm = ChatOpenAI(model="gpt-4o", temperature=0)

agent = initialize_agent(
    tools=tools,
    llm=llm,
    agent=AgentType.OPENAI_FUNCTIONS,
    system_message=system_prompt,
    verbose=True
)

agent.run("Bulk update my portal entries from entries.json. Edit URL: https://portal.example.com/edit/?id=<recordId>. Field: #description. Editor: plain. Save: #btnSave.")
```

---

## Headless browser options

The workflow requires a browser. Compatible options:

| Option | Notes |
|---|---|
| **Playwright** | Best choice — supports async, all major browsers, built-in wait utilities |
| **Selenium** | Mature, widely supported, slightly more verbose |
| **Puppeteer** | Node.js only, excellent Chrome support |
| **Pyppeteer** | Python Puppeteer port — adequate for most portals |
| **Browser-use** | LLM-native browser automation library, integrates well with LangChain agents |

For portals requiring login sessions, use Playwright or Selenium with persistent browser contexts to maintain cookies across navigations.

---

## Security notes

- Never store portal credentials in the data file or system prompt
- Use environment variables for any API keys or auth tokens
- If the portal uses OAuth, handle the token refresh cycle outside the agent loop
- Do not log the full content of injected text if it contains personal data
