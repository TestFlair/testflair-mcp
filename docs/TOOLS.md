# Tool reference

Every tool the TestFlair MCP server exposes, grouped the way the web app is. Each tool also has a readable title (for example *Generate Test Cases*) that your editor may show when it asks to run it.

Tools marked **(Flairs)** run AI and spend credits. Everything else is free.

The source of truth is the [TestFlair MCP documentation](https://docs.testflair.ai/mcp-server). If this page and the docs ever disagree, the docs win.

## Workspaces & projects

| Tool | What it does |
|---|---|
| `list_workspaces` | Lists your workspaces. Call it first: every other tool needs a workspace id, and an editor has no default workspace. |
| `list_projects` | Lists projects in a workspace. Owners and Coordinators see all; others see projects they belong to, directly or through a team. |
| `get_project` | Reads a project's settings: application URL, stored requirement text, generation language. |
| `get_project_stats` | Counts and progress for one project: user stories, test cases, scripts and how execution is trending. Bug counts aren't included. |
| `create_project` | Creates a project. `name` is 30 characters at most; also takes a description, the `base_url` of the application under test and, optionally, the requirement text. |
| `update_project` | Corrects a project's settings, most often the base URL. Changing `base_url` also moves the test cases that still followed the old URL; regenerate their scripts afterwards. |
| `save_project_context` | Adds or corrects the business-requirement text that `generate_user_stories` reads. |

## Requirement documents

| Tool | What it does |
|---|---|
| `list_attachments` | Lists the documents attached to a project, with their ids. |
| `upload_attachment` | Attaches a document as text. Name it `.txt` or `.csv`: text isn't extracted from `.md` files. Upload PDFs and Word files in the web app. |
| `read_attachment` | Reads the text TestFlair extracted from a document, including PDFs and Word files uploaded in the web app. |
| `delete_attachment` | Permanently deletes one document. Stories already generated from it are kept. |

## Test data

| Tool | What it does |
|---|---|
| `list_test_data` | Lists the project's test data. Passwords are masked. |
| `create_test_data` | Adds test data, so generation uses real values. Add it before generating test cases. |
| `update_test_data` | Changes one entry and every existing test case step that uses it. |
| `delete_test_data` | Deletes one entry and removes it from existing test case steps. |

## User stories

| Tool | What it does |
|---|---|
| `generate_user_stories` **(Flairs)** | Generates stories from the project's requirement text or from text you pass. Waits and reports progress for up to 20 minutes. |
| `import_user_stories` **(Flairs)** | Reads user stories out of an attached document as written. Use it only for documents that already contain stories. |
| `list_user_stories` | Lists the stories in a project, with an optional text filter. |
| `search_user_stories` | Finds a story by code or title, for example `US-4` or `checkout`. |
| `get_user_story` | Reads one story in full, including acceptance criteria. |
| `create_user_story` | Writes one story by hand. |
| `update_user_story` | Corrects a story in place. Blank values are skipped, so an edit can't clear a field. |
| `delete_user_story` | Deletes one story. Its test cases are kept. |

## Test cases

| Tool | What it does |
|---|---|
| `generate_test_cases` **(Flairs)** | Generates test cases for one user story. Call it once per story. If the story already has cases, they're returned and nothing is spent unless you ask to regenerate. |
| `list_test_cases` | Lists a project's test cases with totals; filter by story, cases without a script, failed cases and more. |
| `search_test_cases` | Finds a test case by code or name. |
| `get_test_case` | Reads one test case with its ordered steps. |
| `create_test_case` | Writes one test case by hand. Only the name is required. |
| `update_test_case` | Corrects a test case. Sending `steps` replaces all steps, so send the full list. |
| `delete_test_case` | Deletes one test case with its steps and script. Linked bugs and the user story are kept. |

## Scripts

| Tool | What it does |
|---|---|
| `generate_test_scripts` **(Flairs)** | Generates Java automation scripts for one or more test cases. The engine (`selenium` or `playwright`) is optional: TestFlair matches the test case's preconditions, otherwise uses Playwright. Waits for up to 20 minutes. |
| `get_test_script` | Reads a script and its status. Takes the **test case id** and returns the test script id. |
| `update_test_script` | Edits a script's code, for example to fix one selector without regenerating. Takes the **test script id**. |
| `delete_test_script` | Deletes a test case's script and all its executions, keeping the test case. Takes the **test case id**. |

## Execution

| Tool | What it does |
|---|---|
| `list_execution_preferences` | Lists the project's execution profiles: window size, timeouts, cache and cookie clearing, video recording. |
| `create_execution_preference` | Creates a new profile. It can't edit or delete profiles or change the default; do that in the web app. |
| `execute_test` | Runs one script against your application and reports the result with a video of the browser. Takes the **test script id**. Waits for up to 15 minutes. |
| `get_execution` | Reads an earlier result without running again, or gets a fresh video link. |

## Test runs

A test run executes many test cases together and keeps the results.

| Tool | What it does |
|---|---|
| `list_test_runs` | Lists a project's test runs with status and latest counts. |
| `get_test_run` | Reads one run: settings, progress and a results breakdown. Can wait up to two minutes for a running run to finish. |
| `list_test_run_cases` | Lists the cases in a run with each result, and why a case is Blocked. |
| `create_test_run` | Creates a run with an engine (Selenium or Playwright), an optional execution profile and environment label. Nothing runs yet. |
| `update_test_run` | Renames a run, changes settings, or adds and removes cases; cases you don't mention stay. |
| `delete_test_run` | Deletes one run. Its test cases, scripts and bugs are kept. A running run can't be deleted. |
| `execute_test_run` | Starts a run, or reruns every case of a finished run as a new session. Returns as soon as it's queued. |
| `execute_test_run_case` | Retries one finished case in a run without rerunning the rest. |

## Bugs

| Tool | What it does |
|---|---|
| `generate_bug_suggestions` **(Flairs)** | Analyses a failed run and proposes bugs with reproduction steps and evidence. Files nothing. An earlier analysis is returned free. |
| `create_bugs` | Files several bugs at once, normally the suggestions you kept. |
| `create_bug` | Files one bug by hand. |
| `list_bugs` | Lists a project's bugs, paged and searchable. |
| `search_bugs` | Finds a bug by code or title. |
| `get_bug` | Reads one bug in full. |
| `get_bugs_for_test_case` | Lists the bugs linked to one test case. |
| `update_bug` | Changes a bug, most often its status. It clears the assignee whenever the call doesn't include it, and sending `test_case_ids` replaces all linked test cases. |
| `delete_bug` | Deletes one bug and its attachments. To retire a bug but keep its history, close it instead. |
| `list_environments` | Lists the platform and browser combinations a bug can be recorded against. |

## Which id goes where

| You have | Tool | Needs |
|---|---|---|
| A test case | `get_test_script`, `delete_test_script` | test case id |
| A script | `execute_test`, `update_test_script` | test script id (from `get_test_script`) |
| An execution profile | any tool that takes a profile id, such as `create_test_run` | an id from `list_execution_preferences` or `create_execution_preference` (unknown ids silently fall back to the default profile) |
