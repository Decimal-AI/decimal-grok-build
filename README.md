# Decimal for Cursor Cloud Agents

Bring support context into your engineering workflow. Search and summarize Decimal tickets, read their conversations and internal notes, and find relevant workspace knowledge. Access follows your Decimal role and workspace configuration.

## Connect

1. Install **Decimal** into your account from an authorized Marketplace. Open [Cursor Cloud Agents on the web](https://cursor.com/agents) with an account that has Cloud Agents access.
2. From the MCP menu, enable Decimal and select **Sign In**. In Decimal, authorize only the workspace you intend to connect.
3. Start a new Cloud Agent and try: “Find recent tickets about CSV exports and summarize the most relevant one. Do not modify anything.”

The plugin uses the hosted HTTP MCP server at `https://api.getdecimal.ai/mcp`. The web flow uses Cursor's own OAuth client metadata, so there is no Decimal client ID or secret to enter, no API key to copy, and no local process to run. This release supports the **web Cloud Agents** flow, not desktop OAuth or localhost callbacks.

## Data and permissions

Cursor sends tool requests to Decimal. Decimal returns the workspace records your connection is authorized to access, which may include ticket content, internal notes, or knowledge articles. Some tools can modify records depending on your permissions. Only authorize workspaces and use records you intend to share with Cursor. Disconnect Decimal in Cursor when you no longer need it.

- [Decimal website](https://www.decimal.app/)
- [Decimal MCP documentation](https://docs.decimal.app/api-reference/mcp)
- [Privacy policy](https://www.decimal.app/privacy), section 4B
- [Terms of service](https://www.decimal.app/terms)
- Support: support@getdecimal.ai

The included license applies to this wrapper, not the hosted Decimal service or Decimal trademarks.
