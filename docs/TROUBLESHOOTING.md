# Troubleshooting

## Connecting and signing in

From [Signing In from Your Editor](https://docs.testflair.ai/mcp-sign-in):

**My browser doesn't open when I connect.**
Some editors print the sign-in link instead of opening it. Copy it into your browser. Check that the server address ends in `/mcp` and that the transport is `http`, not `sse`.

**I get "Unauthorized", and I added a token or API key to my configuration.**
Tokens and API keys in the configuration are not accepted. Remove the headers or Authorization entry and connect again so your editor can sign you in.

**I signed in, but my editor still isn't connected.**
Your browser hands the result back to your editor on your own computer. Security software that blocks local connections can interrupt this step. Disconnect and connect again, and if it keeps happening, check with your IT team.

**The sign-in page shows an error.**
Contact support@testflair.ai with the error text.

**I'm asked to sign in again, or the tools stopped working.**
Your TestFlair session ended: after a period of inactivity, at least once a working day, or when you sign out of TestFlair in your browser. Complete the browser sign-in again.

**I signed in with the wrong account.**
Sign out of TestFlair in your browser, then remove and re-add the server in your editor, and sign in with the other account.

**I'm signed in but see no workspaces.**
Your account isn't a member of any workspace yet. Ask a workspace admin to invite you, or create a workspace in the web app.

**My editor can't connect at all.**
Your editor may not support browser sign-in for MCP servers. It needs to support remote MCP servers over HTTP with OAuth.

## Errors from tools

| Message | What it means | What to do |
|---|---|---|
| Not permitted | Your own TestFlair permissions don't allow it. | Retrying won't help. Ask your workspace admin; see [Roles & Permissions](https://docs.testflair.ai/workspaces-teams/roles-permissions). |
| Out of Flair credits | Your balance is spent. | Top up or wait for your plan to renew. See [Billing](https://docs.testflair.ai/billing). |
| Not found | The item doesn't exist, or you can't see it. TestFlair doesn't tell these apart. | Use ids from a list call made with the same account. |
| Already in progress | Only one generation runs at a time per project or story. | Wait for the first one to finish. |
| Too many executions in flight | Executions are capped per workspace and per user. | A teammate's run or CI may hold the slots. Retry shortly. |
| The generated script does not compile | The run never started. The reply lists compiler errors with file names and line numbers. | Ask your assistant to fix the script with `update_test_script`, or regenerate it. |
| This test run is already running | It wasn't started again. | Wait for it to complete, then start it. |

## Test runs

**Every case in my test run was skipped.**
They're all Blocked. The usual cause is scripts generated for the other engine; a Playwright run can't execute Selenium scripts. Other causes: a case has no script yet, or its script is still generating. `list_test_run_cases` shows the reason for each case.

**The run says Completed but some cases failed.**
Completed means every case finished, not that they passed. Read the pass and fail counts with `get_test_run`.

## Execution

**My test can't reach my app.**
Tests run in TestFlair's cloud, so `localhost` and private addresses won't work. Expose the app with a tunnel (Cloudflare or ngrok). See [Execution](https://docs.testflair.ai/execution).

**The test ran with the wrong window size or timeouts.**
You may have passed an execution profile id that TestFlair didn't give you. Unknown ids silently fall back to the project's default profile. Use an id from `list_execution_preferences`.

**The video link doesn't open.**
Links expire after one hour. Call `get_execution` for a fresh one.

## Editing

**An update didn't clear a field.**
`update_user_story` and `update_test_case` skip blank values, so an edit through MCP can't clear a field.

**Updating a bug removed its assignee.**
`update_bug` clears the assignee whenever the call doesn't include it. Include the assignee every time.

Still stuck? Email support@testflair.ai or [open an issue](https://github.com/TestFlair/testflair-mcp/issues).
