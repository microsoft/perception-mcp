# Perception MCP Server

Connect MCP-compatible AI clients to Perception to run security playbooks and inspect sessions, agent activity, and outputs.

This repository contains documentation and connection guidance for the Microsoft-hosted Perception MCP server. It does not contain the service implementation.

## Remote endpoint

| Setting | Value |
| --- | --- |
| Endpoint | `https://perception.microsoft.com/mcp/` |
| Transport | Streamable HTTP |
| Official MCP Registry name | `com.microsoft/perception` |

Perception runs as a remote service. No local server installation is required.

## Capabilities

- Discover available security playbooks.
- Start and stop playbook sessions.
- Inspect session status and summaries.
- List agent runs and read their messages.
- Discover and read session outputs.

Available operations depend on your access to Perception.

## Connect

Add the following remote MCP server URL to your client's MCP configuration:

```text
https://perception.microsoft.com/mcp/
```

Complete any authentication steps requested by the client. Configuring the endpoint does not itself grant access to Perception.

### Visual Studio Code

Add this server entry to `.vscode/mcp.json` in your workspace, merging it with any existing server configuration:

```json
{
  "servers": {
    "perception": {
      "type": "http",
      "url": "https://perception.microsoft.com/mcp/"
    }
  }
}
```

Start the server from Visual Studio Code's MCP controls and complete any sign-in prompts.

### Other MCP clients

Use a client that supports remote MCP servers over Streamable HTTP. Follow your client's instructions to add the endpoint above.

## Example requests

Once connected, try requests such as:

- "List the available Perception playbooks."
- "Show my recent Perception sessions."
- "Summarize this Perception session."
- "Show the agent activity and outputs for this session."

Starting a playbook creates a session and initiates work. Review the selected playbook and its required inputs before starting it.

## Learn more

- [Perception](https://perception.microsoft.com/)
- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/com.microsoft%2Fperception/versions/latest)
- [Model Context Protocol](https://modelcontextprotocol.io/)
