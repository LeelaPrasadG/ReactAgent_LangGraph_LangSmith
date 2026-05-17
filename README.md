# ReAct Agent with LangGraph & LangSmith

## What is ReAct?

ReAct (**Re**asoning + **Act**ing) is an agent pattern where the LLM alternates between:
- **Reasoning** — thinking about what to do next
- **Acting** — calling a tool (e.g. Wikipedia search)
- **Observing** — reading the tool result and deciding the next step

This loop continues until the LLM has enough information to give a final answer, with no fixed number of steps.

## Architecture

```
User Message
     ↓
 call_llm node  ──── needs more info? ──→  tools node (search_wikipedia)
     ↑                                           ↓
     └───────────────────────────────────────────┘
     (loop until LLM returns a final answer)
     ↓
 Final Response
```

## Stack

| Component | Role |
|-----------|------|
| **LangGraph** | Orchestrates the ReAct loop as a stateful graph |
| **ChatGroq** (`openai/gpt-oss-120b`) | LLM for reasoning and tool-call decisions |
| **Wikipedia Tool** | Retrieves factual information when needed |
| **LangSmith** | Observability — traces every node, LLM call, and tool invocation |

## LangSmith Integration

LangSmith is integrated by passing a `LangChainTracer` **directly** via the `config` parameter on every graph invocation, rather than relying on environment variables:

```python
from langchain_core.tracers import LangChainTracer

tracer = LangChainTracer(project_name="React Agent with LangGraph")

results = react_graph.invoke(
    {"messages": msg},
    config={"callbacks": [tracer]}   # ← tracer attached here
)
```

### Why this approach?

- **Reliable** — env vars (`LANGSMITH_TRACING`) are read at import time by the LangSmith background client; setting them later in the notebook has no effect
- **Explicit** — each run is clearly linked to the tracer and project, no ambiguity
- **Flexible** — different runs can go to different projects just by changing the `project_name`

### What LangSmith captures

```
react_graph.invoke(...)          ← Root Run
├── call_llm node                ← LLM Run (prompt, response, tokens, latency)
├── tools node                   ← Tool Run (query input, Wikipedia output)
└── call_llm node                ← LLM Run (final answer)
```

- Full input/output at every node
- Token usage and cost per LLM call
- Latency per step and end-to-end
- Errors with full stack traces

## Project Setup

```bash
# Create virtual environment and install deps
uv venv
uv pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your keys:

```env
GROQ_API_KEY=your_groq_api_key
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT="React Agent with LangGraph"
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
```
