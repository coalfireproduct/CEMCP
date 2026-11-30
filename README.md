# Compliance Essentials MCP

Coalfire hosts the Compliance Essentials (CE) MCP server for you. You do not need to download, install, or run any code.

MCP (Model Context Protocol) is a standard that lets an AI assistant use another system. The CE MCP server lets your MCP-compatible AI assistant like Claude, Cursor, ChatGPT or Copilot read and update your CE data. 

## Server address

```
https://cemcp.coalfire.com/mcp
```

## What you need

- A user account in Compliance Essentials.
- An AI agent, assistant, or tool that can connect to a remote MCP server over HTTP. Examples are Claude, Glean, VS Code, ChatGPT, Copilot, and more.

## Connect

The server uses OAuth sign-in. Your tool needs this client ID:

```
ce-mcp
```

1. Open the MCP or connector settings in your AI tool.
2. Add a new remote MCP server with the HTTP transport.
3. Enter the server address shown above.
4. Enter the client ID shown above, if your tool asks for one.
5. Sign in with your Compliance Essentials account when your tool opens the sign-in page.

If your tool reads a JSON configuration file, add an entry like this one:

```json
{
  "mcpServers": {
    "compliance-essentials": {
      "type": "http",
      "url": "https://cemcp.coalfire.com/mcp",
      "auth": {
        "CLIENT_ID": "ce-mcp"
      }
    }
  }
}
```

If you use Claude Code, run this command. Then type `/mcp`, select `compliance-essentials`, and choose Authenticate.

```
claude mcp add --transport http --client-id ce-mcp --callback-port 8765 --scope user compliance-essentials https://cemcp.coalfire.com/mcp
```

The exact steps differ in each tool. See your tool documentation for where to add a remote server.

## What you can do

- Instant integrations. Combine this MCP directly and with our API (https://app.swaggerhub.com/apis/CFO.Eng/CustomerAPI/2026.06.11) to automate importing evidence into Compliance Essentials from your source systems or GRC tools.
- Daily to-do dashboard. Check all of your active programs each morning. See requests that have not started, blocking issues, and items that need more information.
- Evidence for multiple systems. You may have several environments, such as AWS production, Azure staging, and a corporate office. Start from one baseline evidence list and copy the requests to each system tag in seconds.
- Audit progress tracking. Create a completion report on demand. Break the progress down by department, system, or control domain to find bottlenecks early.
- Framework expansion. See how you could widen your compliance program. Review the scope of an existing assessment and what it takes to add a framework such as ISO 27001, SOC 2, or HIPAA.
- Control testing. Look up a requirement and the evidence mapped to it. Review the evidence files and get a pass or exception preview result with the reasons.
- Evidence mapping. Give your assistant new files. It proposes which evidence requests each file supports. After you approve, it attaches the files.
- Team reminders. Find the evidence that is still open or requires more information and draft friendly reminder messages to the people who own it.
- Prior cycle scope review. Compare your last assessment with the next one. Find requests that were marked N/A, had no documents, or had many questions.

These are starting points, you can achieve many new compliance automatations with a modern agent and this MCP server.

## Safety and limits

- Your assistant can see only the programs and assessments that your CE account can see.
- Any change to CE needs your approval first. Examples are attaching a file, changing tags, changing scope, and submitting evidence for review. Keep your AI tool set to ask for approval before it runs these actions.
- File handling actions expect that your agent has a filesystem and shell available for file actions (i.e. a sandbox for handling download and upload actions). File transfers inside of the MCP calls is limited to 256kb files.  

## Get help

- CE help: select the Help button in Compliance Essentials.
- Questions, ideas, bugs, and connection problems: email support.ce@coalfire.com.
