# Cloud Test Tools

The `dcd_*` tools run Maestro tests in the cloud and read their results. [`dcd mcp`](connect.md) serves them. This page lists each tool's parameters and return shape. The tools that drive a cloud device are in [Agent Devices Tools](agent-devices-tools.md).

All tools return pretty-printed JSON as their text payload. Failures come back as an error result the agent can read and react to — a failing tool never tears down the server, so an agent can recover and retry.

::: warning
The `dcd_*` tools are in beta, so they may change.
:::

## dcd_list_devices

Discover the devices, OS versions, and Maestro versions available on DeviceCloud. Agents should call this **before** `dcd_run_cloud_test` so they pass valid device values.

Takes no parameters.

Returns `{ ios, android, androidPlay, maestro }`. `ios`, `android` and `androidPlay` each map a device, such as `pixel-10`, to the OS versions it runs. `androidPlay` covers the [Google Play](../configuration/google-play-apis.md) images: a device with an empty list has none. `maestro` holds `supportedVersions`, `defaultVersion` and `latestVersion`. See [Devices & OS Versions](../getting-started/devices-configuration.md) and [Maestro Versions](../configuration/maestro-versions.md).

## dcd_list_runs

List recent flow uploads for your team, most recent first.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | string | Filter by upload name. Supports a `*` wildcard, e.g. `nightly-*` |
| `from` | string | Only uploads created on or after this ISO 8601 date, e.g. `2024-01-01` |
| `to` | string | Only uploads created on or before this ISO 8601 date |
| `limit` | integer | Maximum uploads to return, 1–100 (default `20`) |
| `offset` | integer | Uploads to skip, for pagination (default `0`) |

Returns `{ uploads: [{ id, name, created_at, consoleUrl }], total, limit, offset }`. Use a returned `id` with `dcd_get_status` or `dcd_download_artifacts`.

## dcd_get_status

Get the status and per-test results of a single upload. This is the polling primitive: after an async `dcd_run_cloud_test`, call this until `status` leaves `PENDING` / `QUEUED` / `RUNNING`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `uploadId` | string | UUID of the upload, as returned by `dcd_run_cloud_test` or `dcd_list_runs` |
| `name` | string | Name of the upload to look up |

Provide **exactly one** of `uploadId` or `name` — passing both, or neither, is an error.

Returns `{ status, name, createdAt, tests: [{ name, device, status, durationSeconds, failReason }] }`. Each test's `device` is the device and OS version it ran on, such as `iPhone 16 - 18` or `pixel-8-api-34`.

## dcd_download_artifacts

Download a completed run's artifacts zip (videos, logs and screenshots) to local disk, plus a formatted report if you ask for one. The artifacts zip is always downloaded; `report` adds a report on top of it. It reads cloud state and writes local files, so it stays available in [read-only mode](connect.md#read-only-mode).

| Parameter | Type | Description |
|-----------|------|-------------|
| `uploadId` | string | **Required.** UUID of the upload to download artifacts for |
| `type` | `ALL` \| `FAILED` | Which tests to include artifacts for (default `ALL`) |
| `artifactsPath` | string | Where to write the artifacts zip (default `./artifacts.zip`): a file path, or a folder to put `artifacts.zip` in. It must be inside the server's working directory, which your MCP client chooses. A relative path is from there. The server refuses a path outside it, such as `/tmp`, and never replaces a file it did not write |
| `resultId` | integer | Only this result's artifacts: its flow's first attempt and every retry, on that one device. Can't be combined with `flow` |
| `flow` | string | Only this flow's artifacts, by its file path (`flows/login.yaml`), file name or name (`login`). When it matches several results, for example one per device, the download fails with a warning that lists their IDs to pass as `resultId`. Can't be combined with `resultId` |
| `report` | `junit` \| `html` | Also download a formatted report of this type. `allure` was removed on 7 December 2026 and gives no report, see [Report formats](../artifacts/artifacts.md#report-formats) |
| `reportPath` | string | Where to write the report (defaults by type: `report.xml` for `junit`, `report.zip` for `html`). The `html` report is a ZIP. Like `artifactsPath`, it must be inside the working directory |

Returns `{ uploadId, artifactsPath, reportPath, warnings }`. A **non-empty `warnings` array means a download could not be produced** — most often because the run has no results yet. An empty array means success. See [Artifacts & Downloads](../artifacts/artifacts.md) and [Report formats](../artifacts/artifacts.md#report-formats).

## dcd_get_team_settings

Read how your team is set up: concurrency limits, test runtime, sign-in requirement, retry escalation, overage limit and connected integrations. It changes nothing, so it stays available in [read-only mode](connect.md#read-only-mode). An agent can use it to check limits before it plans a run.

Takes no parameters.

Returns `{ orgId, name, restricted, concurrency: { runners, pools }, testRuntime: { defaultMinutes, extendedMinutes }, integrations: { webhook, slack, github }, signInRequirement, retryEscalation, overage }`, the same object as [`GET /org/settings`](../api/team-settings.md#get-team-settings) and `dcd settings --json`. When `restricted` is `true` (a standard team member), `signInRequirement`, `retryEscalation` and `overage` are `null`. Owners, admins and API keys see them.

## dcd_run_cloud_test

Submit a Maestro flow, or a directory of flows, to run on DeviceCloud.

::: warning
This tool consumes test credits. It's annotated as destructive so clients can prompt before calling it, and it's hidden entirely in [read-only mode](connect.md#read-only-mode).
:::

| Parameter | Type | Description |
|-----------|------|-------------|
| `flowFile` | string | **Required.** Path to a Maestro `.yaml`/`.yml` flow, or a directory of flows |
| `appFile` | string | Path to a local app binary — `.apk`, `.app`, or `.zip`. Mutually exclusive with `appBinaryId` |
| `appBinaryId` | string | ID of a previously uploaded binary. Mutually exclusive with `appFile` |
| `iosVersion` | string | iOS version, e.g. `26` |
| `iosDevice` | string | iOS device, e.g. `iphone-16` |
| `androidApiLevel` | string | Android API level, e.g. `34` |
| `androidDevice` | string | Android device, e.g. `pixel-10` |
| `googlePlay` | boolean | Use a [Google Play-enabled](../configuration/google-play-apis.md) Android image |
| `name` | string | A name for this run |
| `env` | string[] | [Environment variables](../configuration/environment-variables.md) as `KEY=VALUE` strings |
| `includeTags` | string[] | Only run flows with these tags |
| `excludeTags` | string[] | Skip flows with these tags |
| `excludeFlows` | string[] | Flow paths/patterns to exclude |
| `maestroVersion` | string | Pin a specific [Maestro version](../configuration/maestro-versions.md) |
| `retry` | integer | Auto-[retry](../advanced/retry-strategies.md) failed tests, 0–2 |
| `runnerType` | `default` \| `m4` \| `m1` \| `cpu1` | [Runner type](../configuration/runner-type.md) (default `default`). |
| `priority` | `low` \| `normal` \| `high` | [Run priority](../configuration/run-priority.md) (default `normal`). Reorders only your team's own queued runs. |
| `configFile` | string | Path to a [workspace config](../configuration/workspace-config.md) |
| `ignoreShaCheck` | boolean | Force re-upload of the binary even if an identical one already exists |
| `dryRun` | boolean | Preview which flows would run, without submitting |
| `wait` | boolean | Block until the run completes instead of returning immediately (default `false`) |
| `waitTimeoutSeconds` | integer | Max seconds to wait when `wait` is true, 30–3600 (default `600`). A flow with [extended runtime](../configuration/extended-runtime.md) can run for up to 20 minutes, so raise this when the run includes one |

You must provide either `appFile` or `appBinaryId` — not both, and not neither. A `dryRun` needs neither. Use [`dcd upload`](../cli/dcd-upload.md) or a previous run to get a reusable `appBinaryId`.

### Async by default

By default the tool returns as soon as the run is submitted:

```json
{ "uploadId": "...", "consoleUrl": "...", "status": "PENDING", "tests": [ ... ] }
```

Poll `dcd_get_status` with that `uploadId` until the status is terminal. This is the recommended shape for agents — it keeps the tool call short and avoids a long-blocking request.

Set `wait: true` to block instead. The tool polls every 10 seconds up to `waitTimeoutSeconds`, then returns with `timedOut: true` if the run hasn't finished. **The run continues in the cloud regardless** — a timeout is not a cancellation, and you can resume by polling `dcd_get_status` with the returned `uploadId`.

### Previewing a run

`dryRun: true` resolves the flows and returns them without submitting anything or spending credits:

```json
{
  "dryRun": true,
  "flows": [{ "file": "...", "flowName": "...", "tags": [ ... ] }],
  "sequentialFlowCount": 0
}
```

This is a cheap way for an agent to confirm it's about to run the flows you expect before it calls the billable path for real.

## dcd_retry_test

Run failed tests again in the upload they ran in, without uploading anything. It does what [`dcd retry`](../cli/dcd-retry.md) does: a retry reuses the original test's app, flow, device and settings, and it's free.

::: info
`dcd_retry_test` was added in CLI 5.18.0. See [Upgrading](../cli/overview.md#upgrading) to update.
:::

A retry costs nothing, but it starts a test on a device. So the tool is annotated as not read-only, and it's hidden in [read-only mode](connect.md#read-only-mode).

| Parameter | Type | Description |
|-----------|------|-------------|
| `uploadId` | string | UUID of the upload whose failed tests to retry, as returned by `dcd_run_cloud_test` or `dcd_list_runs` |
| `flow` | string | With `uploadId`, retry only this flow, by its file path (`flows/login.yaml`), file name (`login.yaml`) or name (`login`). A flow that ran on more than one device is retried on each device where its latest attempt failed |
| `resultId` | integer | Retry this one result: the `result=` number in a console URL. It's retried whatever its status, and each call starts another run |

Provide `uploadId` or `resultId`, not both. Without `flow`, `uploadId` retries each test in the upload whose latest attempt failed. If `flow` matches more than one flow file, or the flow's latest attempt didn't fail, the tool returns an error and retries nothing.

Returns the same fields as [`dcd retry --json`](../cli/dcd-retry.md#json-output), plus `message` when nothing was retried:

```json
{
  "retried": [
    { "resultId": 106752, "retryResultId": 106758, "name": "flows/login.yaml", "device": "iPhone 16 - 26" }
  ],
  "retriedCount": 1,
  "uploadId": "..."
}
```

- `retried` lists each test retried. `resultId` is the attempt that was retried and `retryResultId` is the new one. `name` is the flow file and `device` is the device and OS version it ran on, as `dcd_get_status` names them in `tests`. A `resultId` retry leaves out `name`, `device` and `uploadId`. `retried` is empty for an `uploadId` retry without `flow`, which gives only `retriedCount`.
- `notRetried` lists each failed test the API skipped because it [can't be retried](../cli/dcd-retry.md#when-a-test-can-t-be-retried), with its `resultId`, `name`, `device` and `reason`. `notRetriedCount` counts them. If the API skipped every failed test, the tool returns an error that lists them instead.
- If nothing in the upload failed, `retriedCount` is `0` and `message` says so. `dcd retry --json` has no `message`.

### Following a retry

A retry runs in the same upload as the original test. Poll `dcd_get_status` with the `uploadId` and find each retried test in `tests` by its `name` and `device`. The upload's overall `status` stays `FAILED` while any other test in it is still failed, so don't wait on that alone. A `resultId` retry doesn't return the upload's ID: it's the upload the result belongs to.
