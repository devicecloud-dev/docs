---
description: "Run e2e tests on DeviceCloud devices with dcd cloud --framework e2e: what your project needs, how a run works, and the current limits."
---

# e2e Tests

::: warning
`--framework e2e` is experimental. Its flags, output and limits may change.
:::

DeviceCloud runs [e2e](https://github.com/e2e-inc/e2e) tests as well as Maestro flows. Point `dcd cloud` at your app and your e2e project. Each test runs on a device of its own, in parallel, and the results show up the same way a flow's do.

```bash
dcd cloud --framework e2e app.apk ./my-e2e-project
```

This needs `dcd` 5.18.0 or later. Maestro runs are not affected: without `--framework`, `dcd cloud` runs Maestro flows as it always has.

## What your project needs

* **An e2e config** in the project's folder: `e2e.config.ts`, `e2e.config.mts`, `e2e.config.js` or `e2e.config.mjs`.
* **`package.json` and `package-lock.json`.** DeviceCloud installs the project with `npm ci`. A lockfile from another package manager is not read. `npm install --package-lock-only` writes one.
* **A supported version of e2e**, pinned exactly. See [Supported versions](#supported-versions).
* **Dependencies that all come from the public npm registry.** Workspace members, linked folders, local tarballs and private registries can't be installed on DeviceCloud.
* **Dependencies installed where you run `dcd cloud`** (`npm ci`). `dcd` lists the tests with your project's own e2e, which needs [Node.js](https://nodejs.org) 24 or later on your `PATH`.

## Set up the config

Give each target the DeviceCloud device, `deviceCloud()`, which ships in the `dcd` npm package:

```bash
npm install --save-exact e2e@0.26.1 @e2e-dev/mobile@0.13.1
npm install @devicecloud.dev/dcd
```

```ts
// e2e.config.ts
import type { E2EConfig } from 'e2e';
import { mobile } from '@e2e-dev/mobile';
import { deviceCloud } from '@devicecloud.dev/dcd/e2e';

const app = { bundleId: 'com.example.app' };

export default {
  targets: [
    { name: 'android', engine: mobile({ platform: 'android', device: deviceCloud() }), app },
    { name: 'ios', engine: mobile({ platform: 'ios', device: deviceCloud() }), app },
  ],
  // The first screen read after a launch can take a few seconds.
  assertionTimeout: 20_000,
} satisfies E2EConfig;
```

* **Name each target after its platform** (`android`, `ios`). `dcd` then picks the target that matches the app you pass. With other names, pass `--target <name>`. A target's name can hold letters, digits, `.`, `_` and `-`.
* **Set `app.bundleId`** to your app's bundle ID or package name. An `appPath` isn't used on DeviceCloud: the app you pass to `dcd cloud` is already installed on the device when the test starts. If the file it points to is in the project, keep it out of the upload with `.gitignore`.

::: info
The same config, run with `npx e2e run` on your own machine, starts DeviceCloud device sessions instead of a hosted run. That is a separate early-access feature and has to be turned on for your team first.
:::

## Run your tests

```bash
# Every test in the project, on Android
dcd cloud --framework e2e app.apk ./my-e2e-project \
  --android-device pixel-10 --android-api-level 36

# On iOS
dcd cloud --framework e2e MyApp.app ./my-e2e-project \
  --ios-device iphone-16 --ios-version 26

# One file, or one folder of tests
dcd cloud --framework e2e app.apk ./my-e2e-project/tests/login.e2e.ts

# Only tests with a tag
dcd cloud --framework e2e app.apk ./my-e2e-project --include-tags smoke

# See what would run and what would be uploaded, without running anything
dcd cloud --framework e2e app.apk ./my-e2e-project --dry-run
```

In place of the flows you give the project: its folder, or a test file or folder inside it.

Here is what happens:

1. `dcd` lists the project's tests with your installed e2e, and picks the target.
2. It uploads the project, without `node_modules`.
3. Each test becomes one test run on its own device. The tests of a serial group share one device and run in order, so a group is one test run.
4. On each device's runner, DeviceCloud installs the project with `npm ci --ignore-scripts` and runs that one test with e2e.
5. `dcd` waits for the results, as it does for flows. `--async`, `--json`, `--name`, `--retry`, `--priority`, `--runner-type`, `--download-artifacts` and the other run flags work the same way.

`--include-tags` and `--exclude-tags` select tests by their e2e tags.

## What is uploaded

The whole project folder is uploaded, because a test can import any file in it. These are always left out:

* `node_modules` and `.git`
* e2e's own output in `.e2e/`, except its replay cache in `.e2e/cache/`
* Files that usually hold secrets: `.env` and `.env.*`, `.envrc`, `.npmrc`, `.netrc`, SSH keys such as `id_rsa`, and files ending in `.pem`, `.key`, `.p8`, `.p12`, `.pfx`, `.jks`, `.keystore` or `.mobileprovision`
* Symbolic links

Inside a git repository, only files that git tracks or would add are uploaded, so anything in `.gitignore` stays on your machine.

`--dry-run` prints every file that would be uploaded and what was left out. The project is encrypted on your machine before upload, like flows are. It can be up to 50 MB zipped, and one upload can hold up to 1,000 tests.

## Environment variables and secrets

Pass values with `-e`, as for flows. Each one reaches your test code as an environment variable:

```bash
dcd cloud --framework e2e app.apk ./my-e2e-project -e API_URL=https://staging.example.com -e LOGIN_PASSWORD=secret
```

```ts
const apiUrl = process.env.API_URL;
```

* `.env` files are not uploaded, so pass what the tests need with `-e`.
* The values are also set while `dcd` lists your tests, in case your config reads them.
* A few names are not passed on, because the runner or its shell sets them: `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `TMPDIR`, `CI`, `NO_COLOR`, `E2E_TELEMETRY_DISABLED`, `DCD_E2E_HOSTED`, `DCD_E2E_LEASE`, and shell names such as `UID`. The test's log lists any that were left out.
* Values are masked as `***` in the test's log, reports and failure reason. A value needs 8 characters or more to be masked, or 5 when its name looks like a secret's (`PASSWORD`, `TOKEN` and so on). Videos and screenshots can't be masked, so don't type a secret into a visible field.

### Tests that use a model

Tests that use e2e's agent need a model, and DeviceCloud does not provide one. Set the model in your e2e config and pass your provider's key with `-e`. Without a model, the test fails with `MODEL_UNAVAILABLE` and is not retried.

## Results and artifacts

Each test is one result, named the way e2e prints it: `tests/login.e2e.ts › login › signs in`.

Each result keeps:

* The test's log, which is e2e's own output
* e2e's report (`report.json`) and a JUnit report
* A video of the device, recorded by DeviceCloud, and the device's log
* On a failure, e2e's trace, the screen's contents at the failure, and a screenshot

Download them the same way as a flow's, see [Artifacts & Downloads](../artifacts/artifacts.md). `--report junit` gives one JUnit report for the whole run. The HTML report isn't available for e2e runs.

[`dcd status`](../cli/dcd-status.md), [`dcd retry`](../cli/dcd-retry.md) and [`dcd artifacts`](../cli/dcd-artifacts.md) work on an e2e run as they do on a Maestro one.

## Retries and time limits

* **Retries** are DeviceCloud's, not e2e's. `--retry` works as it does for flows, see [Retry Strategies](../advanced/retry-strategies.md). The `retries` setting in your e2e config is not used. A failure that would be the same on any device, such as a missing model or an unsupported version, is not retried.
* **Each test has 10 minutes**, which also covers installing the project's dependencies. [Extended runtime](../configuration/extended-runtime.md) isn't available for e2e tests.
* **e2e's own video is off.** DeviceCloud records the device, and the video is on the result.
* **e2e's `workers` setting is not used.** Tests run in parallel on separate devices, up to your team's [concurrency](concurrency-and-parallel-runs.md).

## Billing

Each test, or serial group, is one test run. It is charged at the same rate as a flow on that device, see [Test Run Billing](../billing/test-run-billing.md).

## Supported versions

Each e2e release works with one exact version of `@e2e-dev/mobile`, so DeviceCloud supports exact pairs:

| `e2e` | `@e2e-dev/mobile` |
|-------|-------------------|
| 0.26.1 | 0.13.1 |
| 0.24.0 | 0.12.8 |

Pin one pair exactly in `package.json`, with no `^` or `~`, and run `npm install`. With any other versions, `dcd cloud` stops before anything is uploaded and names the pairs that work.

## Current limits

* npm only. pnpm and Yarn lockfiles are not read.
* No workspaces, linked or local packages, or private registries.
* Install scripts don't run (`npm ci --ignore-scripts`).
* Dependencies are installed for every test. There is no dependency cache yet.
* One target and one device per upload. `--ios-device-matrix` and `--android-device-matrix` are refused.
* These Maestro flags are refused with `--framework e2e`: `--maestro-version`, `--config`, `--exclude-flows`, `--maestro-chrome-onboarding`, `--html-path` and `--report html`.
* A running test has no live log. Its log appears when the test finishes.
* The GitHub Action, EAS, Bitrise and Bitbucket integrations don't take a framework yet. In CI, call `dcd cloud` directly, see [Any CI](../ci-cd/any-ci.md).

## From an AI agent

The MCP server's [`dcd_run_cloud_test`](../mcp/tools.md#running-e2e-tests) tool takes `framework: "e2e"`.
