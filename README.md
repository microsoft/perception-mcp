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

## Access prerequisites

Perception MCP requires an eligible organization that has completed
Microsoft Perception setup. Adding this server from the registry does
not grant access to Perception.

Before connecting:

- **Organization eligibility:** Your tenant needs at least one supported
  Microsoft Defender P2 workload. See the current
  [licensing and availability requirements](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-get-started#licensing-and-availability).
- **Organization setup:** Ask your organization's Security Administrator
  to complete
  [Perception onboarding](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-get-started),
  including pay-as-you-go billing, connecting security workloads, and
  setting up the agents you intend to use.
- **Account and permissions:** Sign in with your organization's Microsoft
  Entra account. You need the permissions required by the relevant agents,
  including run access to start sessions and view access to inspect their
  activity and outputs. Ask your administrator to confirm your access using
  [Permissions and access in Perception](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-permissions).
  The Security Administrator role is required for organization setup,
  not for every user running an agent.
- **Client sign-in:** Use a supported MCP client and complete its Microsoft
  authentication prompts with the account authorized for your organization.
  Follow the
  [Perception MCP client setup guides](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-mcp#add-microsoft-perception-mcp-tools)
  for client-specific instructions.

If your organization hasn't enabled Perception, contact your security
administrator to arrange onboarding before configuring the MCP connection.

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
- "Use Perception to investigate incident [incident ID] and summarize what happened and the recommended next steps."
- "Use Perception to triage alert [alert ID] and summarize what happened and the recommended next steps."
- "Use Perception to analyze this article: [The global socket: how threat actors are weaponizing GSocket for stealthy C2](https://www.microsoft.com/security/blog/2026/11/11/global-socket-how-threat-actors-weaponizing-gsocket-stealthy-c2/)"
- "Review my recent Perception investigations and summarize the most important findings."

Replace `[incident ID]` and `[alert ID]` with the identifiers you want to investigate.

For more examples, see [Test your added tools with sample prompts](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-mcp#test-your-added-tools-with-sample-prompts).

Starting a playbook creates a session and initiates work. Review the selected playbook and its required inputs before starting it.

## Learn more

- [Perception](https://perception.microsoft.com/)
- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/com.microsoft%2Fperception/versions/latest)
- [Model Context Protocol](https://modelcontextprotocol.io/)

## License

Microsoft and any contributors grant you a license to the documentation
and other content in this repository under the
[Creative Commons Attribution 4.0 International Public License](https://creativecommons.org/licenses/by/4.0/legalcode).
See [LICENSE](LICENSE).

## Trademarks

This project may contain trademarks or logos for projects, products, or services.
Authorized use of Microsoft trademarks or logos is subject to and must follow
[Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general).
Use of Microsoft trademarks or logos in modified versions of this project
must not cause confusion or imply Microsoft sponsorship.
Any use of third-party trademarks or logos are subject to those third-party's
policies.
