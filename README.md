<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/TestFlair/.github/raw/main/profile/assets/banner-dark.svg">
    <img src="https://github.com/TestFlair/.github/raw/main/profile/assets/banner-light.svg" alt="TestFlair: AI test automation from your requirements docs" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://testflair.ai/mcp"><img src="https://img.shields.io/badge/TestFlair-official_MCP_server-C52720" alt="TestFlair official MCP server"></a>
  <img src="https://img.shields.io/badge/connect-streamable_HTTP-3F3F46" alt="Connects over streamable HTTP">
  <img src="https://img.shields.io/badge/sign--in-browser_(OAuth)-3F3F46" alt="Browser sign-in with OAuth">
  <img src="https://img.shields.io/badge/tools-30%2B-3F3F46" alt="More than 30 tools">
</p>

The official [Model Context Protocol](https://modelcontextprotocol.io) server for [TestFlair](https://testflair.ai). It lets the AI assistant in your editor work in TestFlair for you: create a project, turn a requirement into user stories, test cases and runnable Selenium or Playwright scripts, run them in the cloud, and file the bugs it finds. Every call runs with your own TestFlair account and permissions, against your real data.

The server is hosted by TestFlair. There is nothing to install or run locally, and no API key to create.

| Detail | Value |
|---|---|
| **Server URL** | `https://mcp.testflair.ai/mcp` |
| **Transport** | Streamable HTTP (choose `http`, not `sse`, if your editor asks) |
| **Sign-in** | Your normal TestFlair account, in the browser (OAuth). No API key, no headers |
| **Permissions** | Exactly yours. The assistant can see and change only what you can in the web app |
| **Cost** | AI generation and AI bug analysis spend [Flairs](https://testflair.ai/pricing). Reading, editing and running tests do not |
| **Docs** | [docs.testflair.ai/mcp-server](https://docs.testflair.ai/mcp-server) |

## Contents

- [Setup](#setup)
- [Your first session](#your-first-session)
- [What your assistant can do](#what-your-assistant-can-do)
- [Things worth knowing](#things-worth-knowing)
- [Troubleshooting](#troubleshooting)
- [Security](#security)
- [FAQ](#faq)
- [Related](#related)

## Setup

The first time your editor connects, your browser opens the TestFlair sign-in page. Sign in and the tools appear. Don't have an account? [Start free](https://testflair.ai). The Free plan needs no credit card.

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http testflair https://mcp.testflair.ai/mcp
```

The first time it connects, your browser opens the TestFlair sign-in page.
</details>

<details>
<summary><b>Cursor</b></summary>

Add to `.cursor/mcp.json` in your project, or to your global Cursor MCP settings. A ready copy is in [`.cursor/mcp.json`](.cursor/mcp.json).

```json
{
  "mcpServers": {
    "testflair": {
      "type": "http",
      "url": "https://mcp.testflair.ai/mcp"
    }
  }
}
```
</details>

<details>
<summary><b>VS Code</b></summary>

Add to `.vscode/mcp.json`. A ready copy is in [`.vscode/mcp.json`](.vscode/mcp.json).

```json
{
  "servers": {
    "testflair": {
      "type": "http",
      "url": "https://mcp.testflair.ai/mcp"
    }
  }
}
```
</details>

<details>
<summary><b>Claude Desktop</b></summary>

Add TestFlair as a custom connector in Claude Desktop's settings, and use this URL:

```
https://mcp.testflair.ai/mcp
```
</details>

<details>
<summary><b>Any other MCP client</b></summary>

Use `https://mcp.testflair.ai/mcp` with the streamable HTTP transport. The client must support remote servers with OAuth. Don't add an `Authorization` header or API key.
</details>

## Your first session

Start by asking your assistant to list your workspaces. Then one sentence can run the whole pipeline:

> Using TestFlair, create a project for our checkout flow against [your staging URL], generate user stories from this requirement, then test cases and a script for the happy path, and run it.

Your assistant works through the same steps as the web app:

```mermaid
flowchart LR
  A[list_workspaces] --> B[create_project]
  B --> C[generate_user_stories]
  C --> D[generate_test_cases]
  D --> E[generate_test_scripts]
  E --> F[execute_test]
  F -->|failed| G[generate_bug_suggestions]
  G --> H[create_bugs]
```

## What your assistant can do

More than thirty tools, grouped the way the web app is. Tools marked **(Flairs)** run AI and spend credits. The full reference, with every parameter note, is in [docs/TOOLS.md](docs/TOOLS.md).

| Area | Tools |
|---|---|
| Workspaces & projects | `list_workspaces`, `list_projects`, `get_project`, `get_project_stats`, `create_project`, `update_project`, `save_project_context` |
| Requirement documents | `list_attachments`, `upload_attachment`, `read_attachment`, `delete_attachment` |
| Test data | `list_test_data`, `create_test_data`, `update_test_data`, `delete_test_data` |
| User stories | `generate_user_stories` **(Flairs)**, `import_user_stories` **(Flairs)**, `list_user_stories`, `search_user_stories`, `get_user_story`, `create_user_story`, `update_user_story`, `delete_user_story` |
| Test cases | `generate_test_cases` **(Flairs)**, `list_test_cases`, `search_test_cases`, `get_test_case`, `create_test_case`, `update_test_case`, `delete_test_case` |
| Scripts | `generate_test_scripts` **(Flairs)**, `get_test_script`, `update_test_script`, `delete_test_script` |
| Execution | `list_execution_preferences`, `create_execution_preference`, `execute_test`, `get_execution` |
| Test runs | `list_test_runs`, `get_test_run`, `list_test_run_cases`, `create_test_run`, `update_test_run`, `delete_test_run`, `execute_test_run`, `execute_test_run_case` |
| Bugs | `generate_bug_suggestions` **(Flairs)**, `create_bugs`, `create_bug`, `list_bugs`, `search_bugs`, `get_bug`, `get_bugs_for_test_case`, `update_bug`, `delete_bug`, `list_environments` |

Editors also see what kind of tool each one is, so they can decide when to ask you first:

| Kind | Tools | What your editor may do |
|---|---|---|
| Read-only | `list_*`, `get_*`, `read_*`, `search_*` | Run without asking |
| Changes data | `create_*`, `update_*`, `save_project_context`, `upload_attachment` | Ask before running, depending on your settings |
| Deletes or overwrites | `delete_*`, and updates that replace a whole field | Ask for confirmation |
| Generates or runs | `generate_*`, `import_user_stories`, `execute_*` | Takes minutes and may spend Flairs |

## Things worth knowing

- **Start with `list_workspaces`.** It's the only way to get a valid workspace id, and an editor has no default workspace.
- **Script id or test case id?** `get_test_script` and `delete_test_script` take the **test case** id. `execute_test` and `update_test_script` take the **test script** id that `get_test_script` returns. This is the most common mistake.
- **Add test data before generating test cases,** so generation uses your real values.
- **Upload requirements as `.txt` or `.csv`.** Text isn't extracted from `.md` files. Upload PDFs and Word files in the web app; `read_attachment` can still read them.
- **Use only execution profile ids TestFlair gave you.** An unknown id doesn't fail; the test quietly runs under the project's default profile.
- **Your application must be reachable from the internet.** Tests run in TestFlair's cloud. For localhost or private apps, use a tunnel (Cloudflare or ngrok); see [Testing Local Applications](https://docs.testflair.ai/execution#testing-local-applications).
- **Generation takes minutes.** Your assistant will appear to wait; it isn't stuck. If the wait is cut short, the work carries on and the reply says which tool picks it up.
- **"Completed" doesn't mean "passed".** A run is completed once every case has finished. Read the pass and fail counts.
- **Every case in a test run needs a script for the run's engine.** Cases without one are Blocked and skipped.
- **Deletes can't be undone,** and `update_bug` clears the assignee unless you include it.
- **Video links expire after one hour.** Call `get_execution` for a fresh one.

## Troubleshooting

| Message or symptom | What it means and what to do |
|---|---|
| Asked to sign in again, or the tools stopped working | Your TestFlair session ended (after inactivity, at least once a working day, or when you sign out in your browser). Complete the browser sign-in again. |
| "Not permitted" | Your own TestFlair permissions don't allow it. Retrying won't help; ask your workspace admin. |
| "Out of Flair credits" | Your balance is spent. Top up or wait for your plan to renew. |
| "Not found" | TestFlair doesn't distinguish "doesn't exist" from "you can't see it". Use ids from a list call made with the same account. |
| "Already in progress" | Only one generation runs at a time per project or story. Wait for the first one. |
| "Too many executions in flight" | Executions are capped per workspace and per user. A teammate or CI may hold the slots; retry shortly. |
| "The generated script does not compile" | The run never started. The reply lists compiler errors with file and line; ask your assistant to fix the script, or regenerate it. |
| Every case in a test run was skipped | They're Blocked, usually because the scripts were generated for the other engine. |
| Editor asks for a transport type | Choose `http`, not `sse`. |

More in [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) and the [TestFlair docs](https://docs.testflair.ai/reference/troubleshooting).

## Security

- You sign in on the TestFlair sign-in page in your browser. Your editor never sees your password; it stores a TestFlair access token that is valid for a few minutes, is renewed automatically and works only for the TestFlair MCP server. See [Signing In from Your Editor](https://docs.testflair.ai/mcp-sign-in).
- Every tool call is checked against your own TestFlair role and project permissions.
- Tools that change or delete data are labelled so your editor can ask before running them. Keep confirmations on for `delete_*` tools.
- Only add the server address shown on this page, and only complete a TestFlair sign-in that you started from your own editor. If a sign-in page opens when you didn't just connect an editor, close it.
- Never paste a token from the web app into an editor configuration. It isn't accepted, and it isn't needed.

Found a security issue? See [SECURITY.md](SECURITY.md).

## FAQ

<details>
<summary><b>Does using TestFlair through MCP cost Flairs?</b></summary>

AI work does, exactly as in the web app: generating user stories, test cases, scripts and bug suggestions, and importing user stories from a document. Running tests does not, and neither does reading, listing or editing by hand.
</details>

<details>
<summary><b>Can I test an app running on localhost?</b></summary>

Tests run in the TestFlair cloud, not on your machine, so the app must be reachable from the internet. Set up a secure tunnel (Cloudflare or ngrok) as described in [Testing Local Applications](https://docs.testflair.ai/execution#testing-local-applications).
</details>

<details>
<summary><b>Which test frameworks do the generated scripts use?</b></summary>

Java, on Selenium or Playwright. If you don't pick an engine, TestFlair matches the test case's preconditions and otherwise uses Playwright.
</details>

<details>
<summary><b>Where is the server code?</b></summary>

The server is hosted by TestFlair at `https://mcp.testflair.ai/mcp`. This repository holds the public documentation, ready-made client configs and the registry metadata, not server code.
</details>

## Related

- [TestFlair](https://testflair.ai) and the [documentation](https://docs.testflair.ai)
- [testflair-skills](https://github.com/TestFlair/testflair-skills): ready-made agent skills for common TestFlair workflows
- [awesome-ai-testing](https://github.com/TestFlair/awesome-ai-testing): a curated list of AI testing tools, MCP servers and research
- Questions or feedback: [open an issue](../../issues) or email support@testflair.ai

---

<sub>Maintained by the TestFlair team at NTG AI.</sub>
