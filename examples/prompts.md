# Prompts to try

Copy any of these into Claude Code, Cursor, VS Code or Claude Desktop once TestFlair is connected. Replace the parts in brackets.

## Get oriented

- List my TestFlair workspaces and the projects in each one.
- In TestFlair, show me the stats for the [project] project: stories, test cases, scripts and how execution is trending.

## From requirement to tests

- Using TestFlair, create a project called [Checkout] for [your staging URL], save this requirement as its context, and generate user stories from it. *(paste the requirement)*
- Generate test cases for every user story in [project] that doesn't have any yet. Tell me how many you created per story.
- Add this test data to [project] before we generate anything: [username], [password for the test account], [a valid card number from your payment provider's test mode].
- Generate Playwright scripts for the test cases in [US-4] and run the happy path.

## Run and review

- Create a test run called [Release 2.3 smoke] with every test case in [project] that has a Playwright script, then start it.
- How is the [Release 2.3 smoke] run doing? List the failed and blocked cases and why each one is blocked.
- Retry only the failed cases in [run name].

## Bugs

- Analyse the failed execution of [TC-12] and suggest bugs. Show me the suggestions before filing anything.
- File the first and third suggestions as bugs, linked to [TC-12].
- List the open bugs in [project] and group them by the user story they affect.

## Maintenance

- The login button's selector changed to `[data-test="login-button"]`. Fix the script for [TC-3] without regenerating it, then run it again.
- Which test cases in [project] have no script yet?
- Our staging URL moved to [new staging URL]. Update the project and tell me which scripts I need to regenerate.

## Tips

- Ask your assistant to show you an item before it deletes or overwrites it.
- Generation takes minutes. If your assistant seems to wait, it's working.
- "Completed" isn't "passed". Ask for the pass and fail counts.
