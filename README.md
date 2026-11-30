# TestFlair MCP Server

Use [TestFlair](https://testflair.ai) from Claude Code, Cursor, VS Code or Claude Desktop.
Your AI assistant can turn a requirement into user stories, test cases and
Selenium or Playwright scripts, run them in the TestFlair cloud and file the bugs it finds.

- **Server URL:** `https://mcp.testflair.ai/mcp`
- **Transport:** streamable HTTP
- **Auth:** OAuth, browser sign-in on first connect, no API key
- **Docs:** https://testflair.ai/mcp

## Setup

### Claude Code

```bash
claude mcp add --transport http testflair https://mcp.testflair.ai/mcp
```

### Cursor

Add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "testflair": { "type": "http", "url": "https://mcp.testflair.ai/mcp" }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "testflair": { "type": "http", "url": "https://mcp.testflair.ai/mcp" }
  }
}
```

### Claude Desktop

Add TestFlair as a custom connector and use `https://mcp.testflair.ai/mcp` as its URL.

## What your assistant can do

More than thirty tools covering the whole testing workflow:

| Area | Tools |
|---|---|
| Projects & requirements | Create and correct projects, store requirement text, attach documents |
| Test data | Add input values, update one entry everywhere it is used |
| User stories | Generate, import from a document, or edit by hand |
| Test cases | Generate per story, read step by step, correct in place |
| Scripts & execution | Generate Java scripts, fix a selector without regenerating, run in the cloud |
| Bugs | Turn failed runs into proposed bug reports, file the ones you keep |

## Example

> Using TestFlair, create a project for our checkout flow against our staging site,
> generate user stories from this requirement, then test cases and a script for the
> happy path, and run it.

## Pricing

Free accounts start with 500 Flairs, no card required. AI generation uses Flairs;
running tests and editing by hand do not. See [pricing](https://testflair.ai/pricing).

## Support

support@testflair.ai
