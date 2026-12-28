[README.md](README.md)# Multi-Agent Harness

**CreateHQ Assistant** · AI system design learning journal by [MD Farid Khan](https://github.com/faridkhan02)

How does a chatbot know when to answer, when to use a calculator and when to wait for permission? This project explores those decisions through ten versions of an employee assistant for CreateHQ, a fictional company.

**✅ 12/12 branches run locally** · Windows 10 · Python 3.11.18 · PowerShell · uv

[Run locally](#run-locally) · [Branch guide](#branch-guide) · [Trace a request](#trace-a-request) · [Troubleshooting](#troubleshooting)

## Run locally

Use **Python 3.11+**, [Git](https://git-scm.com/) and [uv](https://docs.astral.sh/uv/getting-started/installation/). These commands use Windows PowerShell.

**New checkout** — Skip this block if the repository is already open in your terminal.

```powershell
git clone https://github.com/faridkhan02/multi-agent-harness.git
Set-Location multi-agent-harness
```

**Start with lesson 01** — Run these commands from the project folder. The setup keeps an existing `.env` file.

```powershell
git switch 01-mini-chatgpt
uv sync
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
uv run python scripts/check_setup.py
uv run streamlit run app.py
```

Open [localhost:8501](http://localhost:8501) or the local URL printed in the terminal. Press **Ctrl+C** to stop the app before switching lessons.

**Switch to another branch** — Save any unfinished changes first. To run another lesson, replace the branch name with one from the branch guide.

```powershell
git status --short
git switch 03-mcp-connections
uv sync
uv run pytest -q
uv run streamlit run app.py
```

### Choose a model

Start with `MODEL=fake` in `.env`. This scripted model lets you practice the workflow without paying for model calls. Its replies are limited. External tools such as web search may still need a network connection or credentials.

| Provider | MODEL value | Key variable |
| --- | --- | --- |
| Local demo | `fake` | None |
| OpenAI | `openai:<model-id>` | `OPENAI_API_KEY` |
| Anthropic | `anthropic:<model-id>` | `ANTHROPIC_API_KEY` |
| OpenRouter | `openrouter:<provider>/<model-id>` | `OPENROUTER_API_KEY` |

Replace placeholders with an ID from the provider. Keep real keys in your local `.env` and out of Git. Restart the app after changing settings.

## Branch guide

I ran all ten lesson branches, plus `00` and `main`, on my laptop. The checkmarks record local runs. Automated test results and AWS deployment are separate milestones.

| Local run | Branch | Topic | Practice task |
| --- | --- | --- | --- |
| ✅ Done | [00](https://github.com/faridkhan02/multi-agent-harness/tree/00) | Reference branch | Compare its files with the first lesson. |
| ✅ Done | [01-mini-chatgpt](https://github.com/faridkhan02/multi-agent-harness/tree/01-mini-chatgpt) | Streamlit chat | Send two messages. Watch the answer appear as it is generated. |
| ✅ Done | [02-agent-and-tools](https://github.com/faridkhan02/multi-agent-harness/tree/02-agent-and-tools) | Agent and tools | Compare a calculator request with a company policy question. |
| ✅ Done | [03-mcp-connections](https://github.com/faridkhan02/multi-agent-harness/tree/03-mcp-connections) | Model Context Protocol (MCP) | Check server status, then ask the assistant to find a colleague. |
| ✅ Done | [04-harness-middleware](https://github.com/faridkhan02/multi-agent-harness/tree/04-harness-middleware) | Middleware | Locate the call limit. Explain what stops a tool loop. |
| ✅ Done | [05-memory](https://github.com/faridkhan02/multi-agent-harness/tree/05-memory) | SQLite memory | Save a preference. Start a fresh chat and check what survives. |
| ✅ Done | [06-guardrails-and-approval](https://github.com/faridkhan02/multi-agent-harness/tree/06-guardrails-and-approval) | Guardrails and approval | Reject a sample email and check the demo outbox. |
| ✅ Done | [07-multi-agent](https://github.com/faridkhan02/multi-agent-harness/tree/07-multi-agent) | Specialist agents | Ask a question involving both people and policy. Check which agents respond. |
| ✅ Done | [08-tracing-and-evals](https://github.com/faridkhan02/multi-agent-harness/tree/08-tracing-and-evals) | Tracing and evaluation | Inspect a trace and compare the answer with its source. |
| ✅ Done | [09-advanced-harness](https://github.com/faridkhan02/multi-agent-harness/tree/09-advanced-harness) | Service API | Start the API below and check its health endpoint. |
| ✅ Done | [10-aws-ready](https://github.com/faridkhan02/multi-agent-harness/tree/10-aws-ready) | AWS architecture | Map the app to ECS Fargate, Bedrock, Aurora, S3 and CloudWatch. |
| ✅ Done | [main](https://github.com/faridkhan02/multi-agent-harness/tree/main) | Default branch | Explore the combined assistant and review the step guides. |

## Trace a request

### 01 · Mini ChatGPT

[app.py](https://github.com/faridkhan02/multi-agent-harness/blob/01-mini-chatgpt/app.py) displays the conversation. It passes the chat history to `stream_reply` and shows the response as it arrives. Look for where the app saves the user message and the assistant reply.

### 02 · Agent and tools

Ask **“What is 25 * 40?”** The expected answer is **1,000**. Expand the steps in the chat to check whether the calculator ran. Then ask **“What is the leave policy?”** and look for `search_docs`.

```mermaid
flowchart TD
    A[User question] --> B[Agent reads the conversation]
    B --> C{Need a tool?}
    C -->|Math| D[Calculator]
    C -->|Company policy| E[Document search]
    D --> F[Return result to agent]
    E --> F
    F --> B
    C -->|Ready to answer| G[Stream reply to chat]
```

The model requests a tool. Python runs it. The agent reads the result before answering. A correct number alone does not prove the calculator ran, which is why the tool steps matter.

**Follow the code** · [Chat UI](https://github.com/faridkhan02/multi-agent-harness/blob/02-agent-and-tools/app.py) → [Build the agent](https://github.com/faridkhan02/multi-agent-harness/blob/02-agent-and-tools/src/harness_demo/agent.py) → [Tool functions](https://github.com/faridkhan02/multi-agent-harness/blob/02-agent-and-tools/src/harness_demo/tools.py)

Run the two standalone examples on `main` to compare one manual tool call with an agent loop.

```powershell
git switch main
uv sync
uv run python learn/02_tool_by_hand.py
uv run python learn/03_agent_loop.py
```

Compare lessons 01 and 02 without changing branches. The first command lists changed files. The second shows how the chat code changed.

```powershell
git diff --stat origin/01-mini-chatgpt origin/02-agent-and-tools
git diff origin/01-mini-chatgpt origin/02-agent-and-tools -- app.py
```

### 03 · MCP connections

Open the [MCP integration](https://github.com/faridkhan02/multi-agent-harness/blob/03-mcp-connections/src/harness_demo/mcp_tools.py). Find the server configuration and the status check. Compare a local calculator call with a directory lookup. Which one needs another program, and what happens if that program is unavailable?

### 09 · Run the service API

```powershell
git switch 09-advanced-harness
uv sync
uv run uvicorn harness_demo.service.api:app --host 127.0.0.1 --port 8000
```

Open [the health check](http://127.0.0.1:8000/healthz) while the server runs. It checks whether the API is alive. Test chat separately to verify model and tool behavior.

### 10 · Explore the AWS design

Use the Streamlit sequence above with `10-aws-ready`. Trace where the design stores data, retrieves credentials and records logs. Switching branches does not deploy cloud resources.

## Troubleshooting

| Symptom | PowerShell fix |
| --- | --- |
| `Failed to spawn: streamlitrun` | Separate the words in `uv run streamlit run app.py`. |
| Streamlit rejects `app.y` | Use the full filename `app.py`. |
| Python cannot find `cheak_setup.py` | Run `uv run python scripts/check_setup.py` from the repository root. |
| uv falls back to copying files | If installation finishes, continue. To use copy mode for this session, run `$env:UV_LINK_MODE = "copy"` before `uv sync`. |
| A tool is missing after switching lessons | Check `git branch --show-current`, run `uv sync` and restart Streamlit. For external tools, inspect MCP server status. |

## Credits and license

Original implementation and course branches by [Mayank Aggarwal and contributors](https://github.com/mayank953/multi-agent-harness). This repository records [MD Farid Khan’s](https://www.linkedin.com/in/md-farid-khan-bb662b2b4/) learning progress and Windows setup notes.

[MIT License](LICENSE) · Copyright © 2026 Mayank Aggarwal
