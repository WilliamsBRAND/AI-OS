# Connect your tools

Connections are optional and depend on your AI client, account and available connectors or MCP servers. This kit does not install or authorize them automatically.

| Tool | First useful test | Minimum access |
|---|---|---|
| Email | Summarize a selected thread | Read |
| Calendar | List tomorrow's meetings | Read |
| Files | Find a named document | Read |
| Tasks | List open tasks | Read |
| CRM | Summarize a selected account | Read |

1. Check your client's official connector or MCP documentation.
2. Choose a trusted provider and authorize only required permissions.
3. Record the connection in the original connections.md (never store tokens there).
4. Run the read-only test and compare with the source application.
5. Require approval for writes, sends, deletes and sharing changes.
6. Revoke unused access.

If a connector is unavailable, use a manual export. Do not pretend a connection exists.
