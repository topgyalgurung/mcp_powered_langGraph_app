# MCP-Powered LangGraph Agent

A Python learning project that connects a LangGraph ReAct agent to two MCP servers through one client. The agent is configured to use OpenAI for reasoning and external tools for library documentation and museum collection queries.

## What I Learned

- Configured **two different MCP servers** in a single client: Context7 via HTTP and Met Museum via STDIO.
- Used **`MultiServerMCPClient`** to handle different transport types and expose their tools through one interface.
- Built the setup for a **LangGraph ReAct agent**, combining reasoning with tool use.
- Added **conversation memory** with `InMemorySaver` and a shared thread ID to retain context across interactions within a running session.
- Designed the project around a **CLI conversation loop** for ongoing interaction; the loop still needs to be implemented.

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
6. Once the CLI loop is added, send user messages to the agent with the same thread configuration so follow-up questions retain context.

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

`main.py` defines the asynchronous setup function and creates the agent. It does **not yet include a CLI input loop, agent invocation, or an entry point that calls `main()`**. Running `python main.py` will therefore not start an interactive conversation.

Remaining work:

- Add an asynchronous startup entry point.
- Add a loop to read user messages and display agent responses.
- Pass the existing thread configuration to each agent invocation.
- Support an exit command and handle connection or model errors.
- Verify tool calls and conversation memory in a live session.

The commented Watsonx configuration is a manual alternative; automatic model fallback is not implemented.

## Example Prompts

After completing the CLI loop, try:

- “Find documentation for LangGraph checkpointing.”
- “Search the Met Museum collection for paintings by Monet.”
- “Tell me more about the second artwork you found.”

The last prompt provides a way to check whether the agent retains the previous exchange.

## Project Files

```text
main.py           MCP connections, model, memory, and agent setup
requirements.txt  Python dependencies
README.md         Project overview and setup notes
```
