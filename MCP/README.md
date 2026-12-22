# MCP (Model Context Protocol) – Hands-on Examples

This folder contains practical examples for learning how to build MCP servers and connect them to AI agents using LangChain.

The examples progress from basic Python tools to external API integrations and database operations.

## Folder Structure

```text
MCP/
│
├── Basic-Example-MCP/
│   ├── mcp_server.py
│   └── client.ipynb
│
├── Example-2-MCP/
│   ├── mcp_server.py
│   └── mcp_client.ipynb
│
├── Example-3-DB/
│   ├── app.py
│   ├── company.db
│   ├── db.ipynb
│   └── test.ipynb
│
└── readme.ipynb
```

## 1. Basic-Example-MCP

This example introduces the basic MCP server-and-client workflow.

### `mcp_server.py`

Creates a FastMCP server named **My 10 Tools Server** and exposes ten Python functions as MCP tools:

| Tool | Purpose |
|---|---|
| `add_numbers` | Adds two numbers |
| `subtract_numbers` | Subtracts one number from another |
| `multiply_numbers` | Multiplies two numbers |
| `divide_numbers` | Divides two numbers |
| `get_greeting` | Generates a greeting |
| `get_current_date` | Returns the current date |
| `count_words` | Counts words in a sentence |
| `uppercase_text` | Converts text to uppercase |
| `reverse_text` | Reverses a text string |
| `celsius_to_fahrenheit` | Converts Celsius to Fahrenheit |

The server is configured to run using the `streamable-http` transport.

### `client.ipynb`

Demonstrates how a LangChain client connects to the MCP server.

The notebook:
- Initializes a Groq chat model.
- Connects to the MCP server through `MultiServerMCPClient`.
- Retrieves the tools exposed by the server.
- Filters the tools to select addition, subtraction and multiplication.
- Creates a LangChain agent with the selected tools.
- Sends a natural-language maths question to the agent and displays its response.

**Learning outcome:** Understand how Python functions become MCP tools, how a client discovers them, and how an AI agent uses selected tools to answer a question.

## 2. Example-2-MCP – External API Integration

This example demonstrates how an MCP server can expose external services as tools.

### `mcp_server.py`

Creates a FastMCP server named **Enterprise External Services**.

It contains tools for the following integrations:

| Integration | MCP tool | Purpose |
|---|---|---|
| Open-Meteo | `get_weather` | Finds a city and retrieves current weather details |
| RailRadar | `get_live_train_status` | Retrieves live running status for an Indian train |
| RailRadar | `get_train_schedule` | Retrieves a train schedule |
| Frankfurter | `convert_currency` | Converts an amount using exchange-rate data |
| GitHub | `get_github_repository` | Retrieves repository information such as stars, forks and language |
| GitHub | `get_latest_github_release` | Retrieves the latest published release |
| NewsAPI | `search_news` | Searches for recent articles about a topic |

The server uses HTTP requests through `httpx`. It loads configuration from environment variables using `python-dotenv`.

### `mcp_client.ipynb`

Demonstrates connecting a LangChain agent to the external-services MCP server.

The notebook:
- Initializes a Groq chat model.
- Connects to the MCP server.
- Retrieves the available MCP tools.
- Filters the tools to a selected set.
- Creates a Travel AI Assistant agent.
- Sends a natural-language request and displays the response.

The current notebook question asks for information about a GitHub repository. The selected tool list also includes weather, train and currency tools.

**Learning outcome:** Understand how to expose external APIs through MCP and make those services available to an AI agent through a common MCP client connection.

## 3. Example-3-DB – SQLite and MongoDB Integration

This example demonstrates database operations through MCP tools.

### `app.py`

Creates a FastMCP server named **SQL and MongoDB Server**.

It connects to:
- **SQLite**, using the local `company.db` database file.
- **MongoDB**, using the connection URI supplied through the environment configuration, with a local MongoDB URI as the default.

The server exposes four database tools:

| MCP tool | Database | Purpose |
|---|---|---|
| `insert_sql_employee` | SQLite | Inserts an employee record |
| `get_sql_employees` | SQLite | Retrieves employee records |
| `insert_mongodb_employee` | MongoDB | Inserts an employee document |
| `get_mongodb_employees` | MongoDB | Retrieves employee documents |

The employee records contain a name, role and salary.

When started, the application creates the SQLite employees table if it does not already exist, checks the MongoDB connection, and then starts the MCP server using `streamable-http`.

### `db.ipynb`

Demonstrates using the database MCP tools from a LangChain agent.

The notebook:
- Initializes a Groq chat model.
- Connects to the database MCP server.
- Retrieves and filters the employee database tools.
- Creates an agent for employee data management.
- Sends a natural-language request to retrieve employees from SQLite.

**Learning outcome:** Understand how database functions can be exposed as MCP tools and how an AI agent can use those tools to perform database operations.

### `company.db`

A SQLite database file used by `app.py`. The application creates an `employees` table with columns for employee ID, name, role and salary if the table does not already exist.

The database included in this repository currently contains the employees table but no employee records.

### `test.ipynb`

This notebook is present in the folder but is empty in the supplied repository ZIP.

## 4. `readme.ipynb`

This notebook contains a short comparison table covering MCP and non-MCP tool integration, including tool definition, discovery, communication and reusability.

## Setup and Requirements

The examples use Python and the following packages:

```bash
pip install mcp langchain langchain-groq langchain-mcp-adapters python-dotenv httpx pymongo
```

You also need:
- A Groq API key for the LangChain client notebooks.
- A RailRadar API key and the required live-status and schedule URL templates for the corresponding train tools.
- A NewsAPI key for the news-search tool.
- A MongoDB instance and connection URI for the MongoDB tools.

Create a `.env` file in the working directory used to run the examples. Add the configuration values required by the example you are running:

```env
GROQ_API_KEY=your_groq_api_key

RAILRADAR_API_KEY=your_railradar_api_key
RAILRADAR_LIVE_URL_TEMPLATE=your_live_status_url_template
RAILRADAR_SCHEDULE_URL_TEMPLATE=your_schedule_url_template

NEWS_API_KEY=your_news_api_key

MONGODB_URI=mongodb://localhost:27017/
```

Replace the sample values with your own credentials and valid URL templates. Do not commit real API keys or credentials to GitHub.

## Recommended Learning Sequence

1. **Basic-Example-MCP:** Start the basic MCP server and explore how the client discovers and uses selected tools.
2. **Example-2-MCP:** Explore how external APIs are wrapped as MCP tools and accessed through a LangChain agent.
3. **Example-3-DB:** Explore how SQLite and MongoDB operations are exposed through MCP and invoked by an agent.
4. **Review `readme.ipynb`:** Discuss the comparison between MCP-based and non-MCP tool integration.

## Important Notes

- Start the relevant MCP server before running its client notebook.
- The client notebooks connect to `http://127.0.0.1:8000/mcp`; run the server on the same machine and ensure the endpoint matches the server configuration.
- Keep the server running while the client notebook is executing.
- The examples use environment variables for credentials and service configuration. Never place real secrets directly in source code.
- External API availability, credentials, network access and local database services can affect whether a tool call succeeds.



## MCP vs Without MCP – Tool Integration Comparison

The following table explains the difference between traditional tool integration and MCP-based tool integration.

| Feature | Without MCP | With MCP |
|---|---|---|
| API Integration | Python | Python |
| Tool Definition | `@tool` | `@mcp.tool()` |
| Tool Discovery | LangChain-specific | Standard MCP Protocol |
| Tool Communication | Framework-specific | MCP Client/Server |
| Reusability | Depends on Integration | Multiple MCP-compatible Clients |
| API Code | Required | Required |

### Key Takeaway

MCP does not eliminate the need to write API integration code. We still need Python code to connect with external APIs.

The main advantage of MCP is that it standardizes how tools are exposed, discovered, and communicated with.

With traditional integration, tools are often tightly coupled to a particular framework. With MCP, the same MCP server can be accessed by multiple MCP-compatible clients, improving reusability and flexibility.



