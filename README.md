# Trello API Test Automation

[English](README.md) · [한국어](README.ko.md)

Automated REST API tests for Trello Board, List, and Card workflows using Postman, JavaScript, and Newman. GitHub Actions provides automated execution, reports, and Slack notifications.

[Trello REST API documentation](https://developer.atlassian.com/cloud/trello/rest/) · [API base URL](https://api.trello.com)

## Tech Stack

| Category | Technologies |
| --- | --- |
| Test Automation | Postman, JavaScript |
| Runtime | Node.js, Newman |
| CI | GitHub Actions |
| Reporting | JUnit XML |
| Workflow Scripting | Python, JavaScript |
| Notifications | Slack Incoming Webhooks, Block Kit |
| Version Control | Git, GitHub |

## Test Coverage

| Group | Requests | Coverage |
| --- | --- | --- |
| Positive Flow — Board | 6 | Create, retrieve, update, verify update, delete, verify deletion |
| Positive Flow — List | 6 | Create, retrieve, update, verify update, archive, verify archived state |
| Positive Flow — Card | 6 | Create, retrieve, update, verify update, delete, verify deletion |
| Negative Cases | 10 | Invalid token, missing credentials, nonexistent resources, missing required parameters, malformed ID, repeated deletion |
| Negative setup and teardown | 2 | Create and delete a private fixture board |
| **Total** | **30** | **18 positive-flow requests, 10 negative cases, 2 fixture requests** |

Assertions cover status codes, response values, IDs, resource relationships, persisted updates, archived state, deletion checks, error messages, and response times below 2,000 ms.

### Verified Test Results

The updated collection completed one full Postman Collection Runner execution with the following results, reported on November 22, 2026.

| Metric | Result |
| --- | --- |
| Execution Environment | Postman Collection Runner |
| Iterations | 1 |
| API Requests | 30 |
| Passed Assertions | **118** |
| Failed Assertions | **0** |

The collection defines 81 assertions for Positive Flow and 37 for Negative Cases, including the shared response-time assertion. Execution duration was not recorded. These are Postman results; the updated collection has not yet been verified in Newman or GitHub Actions.

The latest checked [scheduled CI run on November 22, 2026](https://github.com/siyeon98/trello-api-automation/actions/runs/44961875331) succeeded on commit `6c08b64`, which contains the previous collection. It is not CI evidence for the updated 30-request, 118-assertion suite.

## Test Design & Implementation

- Requests and assertions use the official API documentation as a design reference. Negative-case status codes and error messages were confirmed through actual API calls; not every error condition is specified by the documentation.
- Positive Flow and Negative Cases use separate resource variables. Negative Cases creates its own private board for authentication checks and removes it during teardown.
- Pre-request scripts generate identifiable names and reset stored IDs before creation. Random name suffixes do not guarantee uniqueness; returned IDs identify the resources.
- Collection variables pass IDs and expected names between dependent requests.
- Ordered requests verify creation, persisted updates, resource relationships, archiving, and deletion through follow-up reads.
- Expected JSON responses are parsed once per request. Negative error responses are checked as text to handle both plain-text and JSON error bodies.
- The normal execution path deletes test boards and the positive-flow card. Interrupted or failed runs may require manual resource cleanup. Clearing a variable does not delete a resource.

## Project Structure

| Path | Purpose |
| --- | --- |
| `.github/workflows/api-tests.yml` | GitHub Actions |
| `postman/trello.postman_collection.json` | API requests and assertions |
| `postman/trello.postman_environment.json` | Environment template |
| `README.md` | English documentation |
| `README.ko.md` | 한국어 문서 |

## Getting Started

### Prerequisites

- Node.js and npm
- Trello account, a dedicated test workspace, API Key, and Token

### Installation

```bash
git clone https://github.com/siyeon98/trello-api-automation.git
cd trello-api-automation
npm install -g newman
```

### Environment Configuration

Copy the environment template and enter your API credentials.

```bash
cp postman/trello.postman_environment.json postman/trello.local.postman_environment.json
```

| Variable | Value |
| --- | --- |
| `base_url` | `https://api.trello.com` |
| `key` | Trello API Key |
| `token` | Trello API Token |

The collection creates, modifies, and deletes real resources. Use a dedicated test workspace.

The local environment file is ignored by Git. Keep credentials out of version control.

## Running Tests

```bash
newman run postman/trello.postman_collection.json -e postman/trello.local.postman_environment.json
```

Run the collection in its defined order because later requests depend on resources created by earlier requests.

## Continuous Integration

GitHub Actions executes the Newman collection on a GitHub-hosted Ubuntu runner.

| Setting | Value |
| --- | --- |
| Workflow | Trello API Tests |
| Job | API Tests |
| Node.js | `22` |

### Execution Triggers

| Trigger | Configuration |
| --- | --- |
| Push | Pushes to `main` |
| Manual | GitHub Actions → Trello API Tests → Run workflow |
| Scheduled | Configured daily at 03:23 Asia/Seoul on the default branch |

Scheduled runs may start after the configured time.

A [scheduled run on November 22, 2026](https://github.com/siyeon98/trello-api-automation/actions/runs/44961875331) completed successfully.

### Workflow Steps

1. Check out the repository and set up Node.js.
2. Install Newman and generate a temporary environment file from GitHub Actions Secrets.
3. Run the collection and export JUnit XML results.
4. Check the report for configured API credential values before artifact upload.
5. Upload the report and send the execution summary to Slack.

### Test Reporting

| Setting | Value |
| --- | --- |
| Report Format | JUnit XML |
| Artifact Name | `newman-test-results` |
| Retention Period | 30 days |
| Upload Condition | Upload attempted when the report credential check succeeds |

Download generated and uploaded reports from the **Artifacts** section of the corresponding GitHub Actions run.

### Slack Test Notifications

Notifications use Slack Incoming Webhooks and Block Kit. They include the job result, execution trigger, and a link to the run.

When JUnit XML results are available, notifications include request counts, assertion pass/fail/skip counts, duration when reported, and up to 10 failed assertions. The notification step uses `always()`.

If report data is unavailable, the notification includes the job result and run link. Slack delivery failures are recorded as warnings in GitHub Actions and do not fail the job. Test failures still fail the job.

Successful Slack delivery has been verified.

## Known Limitations

- **Test isolation** — requests rely on ordered execution and shared resource IDs.
- **Response times** — the 2,000 ms threshold is project-defined. Trello has not been established to provide this threshold as an SLA. Network latency affects results.
- **Coverage** — authentication, input-validation, and missing-resource cases are covered. Cross-user authorization and additional boundary scenarios remain outside the current scope.
- **Cleanup** — interrupted or partially failed runs can leave test resources requiring inspection and cleanup.

## Security

- Local environment files are ignored by Git.
- CI credentials and the Slack webhook are stored in GitHub Actions Secrets.
- Required Secrets: `TRELLO_API_KEY`, `TRELLO_API_TOKEN`, `SLACK_WEBHOOK_URL`.
- Real credentials are not hardcoded in test code.
- The CI environment file is generated in the runner temporary directory.
- The JUnit XML artifact is checked for configured API Key and Token values before upload. This check detects those specific values and has limited coverage.
- Slack messages contain summaries. Generated reports are excluded from version control.
