# Security

## Reporting a vulnerability

Please report security issues privately by email to **support@testflair.ai**, not in a public GitHub issue. Include what you found, the steps to reproduce it, and the impact you expect.

## Scope

- The hosted MCP server at `https://mcp.testflair.ai/mcp`
- Its OAuth sign-in flow
- The documentation and configuration files in this repository

## How the server protects your data

- You sign in in your browser. There is no API key to create, and nothing secret goes into your editor's configuration. Your editor stores an access token that is valid for a few minutes and works only for the TestFlair MCP server.
- Every tool call runs as you and is checked against your TestFlair role and project permissions.
- Tools are labelled read-only, changes data, deletes or generates, so MCP clients can ask before running anything that changes your data.

## Staying safe

From [Signing In from Your Editor](https://docs.testflair.ai/mcp-sign-in):

- Only add the server address `https://mcp.testflair.ai/mcp`.
- Only complete a TestFlair sign-in that you started from your own editor. If a TestFlair sign-in page opens when you didn't just connect an editor, close it.
- Never paste a token from the web app into an editor configuration. It isn't accepted, and it isn't needed.
