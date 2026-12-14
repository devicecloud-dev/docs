# dcd retry

Run tests again that already ran, without uploading anything. A retry reuses the original test's app, flow, device and settings, and it's free.

```bash
dcd retry --upload-id <uuid> [flags]
dcd retry --upload-id <uuid> --flow <file-or-name> [flags]
dcd retry --result-id <id> [flags]
```

Pass `--upload-id` or `--result-id`, not both. To have failed tests retried automatically during a run, use `--retry` on [`dcd cloud`](dcd-cloud.md) instead (see [Retry Strategies](../advanced/retry-strategies.md)).

::: info
`dcd retry` was added in CLI 5.17.0. See [Upgrading](overview.md#upgrading) to update.
:::

## Flags

| Flag | Description |
|------|-------------|
| `--upload-id <uuid>` | Retry every failed test in this upload |
| `--flow <file-or-name>` | With `--upload-id`, retry only this flow, by its file path (`flows/login.yaml`), file name (`login.yaml`) or name (`login`) |
| `--result-id <id>` | Retry this one result |
| `--api-key <key>` | Your DeviceCloud API key. Defaults to `DEVICE_CLOUD_API_KEY` env var. Optional if you've run [`dcd login`](dcd-login.md) |
| `--api-url <url>` | API base URL. Defaults to the environment you logged in to with `dcd login`, otherwise `https://api.devicecloud.dev` |
| `--json` | Output the result as JSON (see [JSON Output](#json-output)) |

## What gets retried

- **`--upload-id`** retries each test in the upload whose latest attempt failed. Tests that passed, were cancelled or are still running are left alone. If nothing failed, the command says so and exits `0`.
- **`--flow`** narrows that to one flow. A flow that ran on more than one device, for example in a [device matrix](../configuration/device-matrix.md), is retried on each device where its latest attempt failed. If the name matches more than one flow file, the command lists them so you can pass a path instead. If the flow's latest attempt didn't fail, nothing is retried and the command exits `1`.
- **`--result-id`** retries exactly one result. The result ID is the `result=` number in a console URL, or a result's `id` from the [Results API](../api/results.md#get-results).

Each retry runs in the same upload as the original test, so [`dcd status`](dcd-status.md) and the console show it as the test's latest attempt. It joins the queue as a new test, with the original run's [priority](../configuration/run-priority.md), and counts towards your [concurrency limit](../getting-started/concurrency-and-parallel-runs.md) while it runs.

If the flow is part of an [`executionOrder`](../configuration/workspace-config.md#executionorder) sequence, the flows after it that failed or never started run again after it.

An AI agent can do the same through the [MCP server](../mcp/connect.md), with the [`dcd_retry_test`](../mcp/tools.md#dcd-retry-test) tool.

## When a test can't be retried

A test can't be retried when:

- its result is more than 6 months old
- its app binary was deleted (see [Retention](../configuration/app-management.md#retention))
- its device, OS version or Maestro version is no longer supported (see [Deprecations & Removals](../getting-started/deprecations.md))

Start a new run with `dcd cloud` instead.

With `--upload-id`, a test that can't be retried is skipped and the rest go ahead. With `--flow` on several devices, the retries are sent one at a time. If one is refused, the command stops and lists which retries went through and which weren't sent.

## Examples

Retry every failed test in a run:

```bash
dcd retry --upload-id 7e12345f-eb12-12ec-a30b-bb1234f1d12a
```

**Output:**
```
⏺ Retry
  ⎿ ✓ Retried 2 failed tests

Follow it with: dcd status --upload-id 7e12345f-eb12-12ec-a30b-bb1234f1d12a
```

Retry one flow:

```bash
dcd retry --upload-id 7e12345f-eb12-12ec-a30b-bb1234f1d12a --flow onboarding
```

**Output:**
```
⏺ Retry
  ⎿ ✓ Retried 1 test
  ⎿ ./login-test/onboarding.yaml   new result 4502

Follow it with: dcd status --upload-id 7e12345f-eb12-12ec-a30b-bb1234f1d12a
```

Retry one result:

```bash
dcd retry --result-id 4500
```

## JSON Output

```bash
dcd retry --upload-id 7e12345f-eb12-12ec-a30b-bb1234f1d12a --flow onboarding --json
```

```json
{
  "retried": [
    {
      "name": "./login-test/onboarding.yaml",
      "resultId": 4500,
      "retryResultId": 4502
    }
  ],
  "retriedCount": 1,
  "uploadId": "7e12345f-eb12-12ec-a30b-bb1234f1d12a"
}
```

| Field | Description |
|-------|-------------|
| `retried[]` | One entry per test retried: `resultId` is the attempt that was retried, and `retryResultId` is the new attempt. `name` is the flow file, and is left out with `--result-id`. Empty with `--upload-id` alone |
| `retriedCount` | How many tests were retried. `0` when there was nothing to retry |
| `uploadId` | The upload, when you passed `--upload-id` |

If the retry fails, `--json` prints `{"status": "FAILED", "error": "…"}` and exits `1`.
