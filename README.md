# OpsLevel Remote MCP Server

The official remote [Model Context Protocol](https://modelcontextprotocol.io)
server for [OpsLevel](https://www.opslevel.com). It securely connects your IDE,
LLM, or agent platform to your OpsLevel account, giving AI tools read-only access
to your software catalog and service maturity data.

> **Note:** This is a **remote, hosted service** — there is no code to run from
> this repository.

## What it does

Once connected, an AI agent can query your OpsLevel data (read-only) to answer
questions and assist with workflows, including:

- **Software catalog** — components/services, systems, and domains
- **Ownership** — teams, users, and contact methods
- **Service maturity** — checks, campaigns, and maturity levels
- **Dependencies** — what a component depends on, and what depends on it
- **Repositories & infrastructure** — git repos and cloud infrastructure resources
- **Documentation** — runbooks, API docs, and READMEs attached to components

## Configuration

The server is remote and hosted — no install or binary required. Connect your
client to:

```
https://app.opslevel.com/mcp
```

Authentication uses OAuth; your client will prompt you to sign in to OpsLevel on
first connection.

Example client configuration:

```json
{
  "servers": {
    "opslevel": {
      "type": "http",
      "url": "https://app.opslevel.com/mcp"
    }
  }
}
```

For step-by-step setup in specific clients (VS Code / Copilot, Claude, Cursor,
and others), see the documentation below.

## Usage

After connecting, ask your AI assistant natural-language questions about your
OpsLevel data — the catalog, ownership, maturity, dependencies, and more listed
above. See the documentation for detailed guides and examples.

## Documentation

Full setup, authentication, and capabilities:

**https://docs.opslevel.com/docs/mcp**
