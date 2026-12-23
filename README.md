# MCP-Powered LangGraph Agent

A Python learning project that connects a LangGraph ReAct agent to two MCP servers through one client. The agent is configured to use OpenAI for reasoning and external tools for library documentation and museum collection queries.

## What I Learned

- Configured **two different MCP servers** in a single client: Context7 via HTTP and Met Museum via STDIO.
- Used **`MultiServerMCPClient`** to handle different transport types and expose their tools through one interface.
- Built the setup for a **LangGraph ReAct agent**, combining reasoning with tool use.
- Added **conversation memory** with `InMemorySaver` and a shared thread ID to retain context across interactions within a running session.
- Created a **CLI conversation loop** to ask questions, display agent responses, and continue the conversation.

## MCP Servers

| Server | Transport | Purpose |
| --- | --- | --- |
| Context7 | Streamable HTTP | Retrieve library documentation |
| Met Museum | STDIO, launched with `npx` | Explore museum collection data |

`MultiServerMCPClient` loads tools from both servers using `await client.get_tools()`. These tools are passed to the ReAct agent alongside the language model and memory checkpointer.

## How It Works

1. Configure both MCP server connections.
2. Initialize `ChatOpenAI` with the model ID configured in `main.py`: `gpt-6-luna`.
3. Load the available MCP tools.
4. Create an `InMemorySaver` checkpointer and a conversation thread ID.
5. Build the agent with `create_react_agent`.
6. Send user messages through the CLI loop with the same thread configuration so follow-up questions retain context.

Memory is held in the Python process and is lost when the application stops.

## Local Setup

Prerequisites: Python, Node.js with `npx`, an OpenAI API key, and network access to the model provider and MCP services.

From the project directory, create and activate a virtual environment, then install the dependencies:

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
```

Set your API key in your shell:

```bash
export OPENAI_API_KEY="your-api-key"
```

The current code also imports `ChatWatsonx`, although its example configuration is commented out. The `langchain-ibm` package is absent from `requirements.txt`; install it if keeping that import, or remove the unused import before running:

```bash
python -m pip install langchain-ibm
```

Confirm that your OpenAI account can access the model ID configured in `main.py`, or update it to a model available to your account.

## Current Status

`main.py` includes asynchronous agent setup, an introductory response, a CLI menu, and an entry point that calls `main()`. After completing the setup above, start it with:

```bash
python main.py
```

Choose `1` to ask a question or `2` to quit.

Remaining work:

- Handle invalid menu choices and connection or model errors.
- Verify tool calls and conversation memory in a live session.

The commented Watsonx configuration is a manual alternative; automatic model fallback is not implemented.

## Example Prompts

In the CLI, try:

- “Find documentation for LangGraph checkpointing.”
- “Search the Met Museum collection for paintings by Monet.”
- “Tell me more about the second artwork you found.”

The last prompt provides a way to check whether the agent retains the previous exchange.

## Next Steps

- Try adding **more MCP servers** (for example, one that connects to own data or APIs).
- Experiment with **different LLMs** (for example, larger GPT-6 variants or open-source models).
- Extend the CLI into a **web app** or **chat interface** to interact with the agent more naturally.
- Explore **agent patterns** such as planning, multi-step reasoning, or chaining multiple MCP tools for more complex workflows.

## Project Files

```text
main.py           MCP connections, model, memory, and agent setup
requirements.txt  Python dependencies
README.md         Project overview and setup notes
```
