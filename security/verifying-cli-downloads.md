---
description: "How standalone dcd CLI releases are signed, what dcd upgrade and the install scripts check before installing, and how to verify a download yourself with openssl."
---

# Verifying CLI Downloads

Every standalone `dcd` release from 5.17.0 on is signed. `dcd upgrade` and the install scripts check the signature before they install anything, so they refuse a binary that was changed after we released it. This page explains what is signed, what is checked, and how to check a download yourself. If you install the CLI with npm, npm checks the package instead.

## What's signed

Each release publishes two files next to its binaries:

- `SHA256SUMS`: the SHA-256 hash of each binary.
- `SHA256SUMS.sig`: two signatures over `SHA256SUMS` and the release's version. One is ECDSA P-256. The other is ML-DSA-65, a post-quantum signature algorithm (FIPS 204).

Because the version is signed too, the files of one release can't be passed off as another release. Stable releases are signed with the `stable-*` keys. Betas are signed with the `beta-*` keys, which are only accepted for beta versions. See [Signing keys](#signing-keys).

## What's checked when you install or upgrade

| | Checks | If a check fails |
| --- | --- | --- |
| `dcd upgrade` | Both signatures, then the binary's SHA-256 | Stops. Your installed `dcd` isn't changed |
| `install.sh` (macOS, Linux) | The P-256 signature with `openssl`, then the binary's SHA-256 | Stops without installing |
| `install.ps1` (Windows) | The P-256 signature with .NET, then the binary's SHA-256 | Stops without installing |

The public keys are built into the CLI and the install scripts. After a successful check, the installer prints `Release signature verified (stable-p256-a)`, and `dcd upgrade` prints the names of both keys. `dcd upgrade --json` lists them in `signature.keyIds`.

`dcd upgrade` checks signatures from CLI 5.17.0 on. An older `dcd` checks only the SHA-256 when it upgrades, so to have the upgrade to 5.17.0 checked as well, run the install command again instead.

### When the installer can't check the signature

The installer can't check the signature when:

- `openssl` isn't installed (macOS and Linux), or
- you use `DCD_VERSION` to install a release from before 5.17.0.

It then prints a warning that starts `Release signature not checked`, checks the SHA-256 only, and installs. To make it stop instead, set `DCD_REQUIRE_SIGNATURE=1`, for example in CI:

::::tabs
== macOS / Linux
```bash
curl -fsSL https://get.devicecloud.dev/install.sh | DCD_REQUIRE_SIGNATURE=1 sh
```

== Windows
```powershell
$env:DCD_REQUIRE_SIGNATURE=1; irm https://get.devicecloud.dev/install.ps1 | iex
```
::::

Whatever `DCD_REQUIRE_SIGNATURE` is set to, the installer always refuses a signature that doesn't match, and a release from 5.17.0 on that has no `SHA256SUMS.sig`. A release published in the last few minutes may not have its signature file yet, so if the installer says it's missing, try again shortly.

## Check a download yourself

The install scripts carry their own copy of the public keys, and they are downloaded from get.devicecloud.dev like the binaries. To check a release against keys from a second source, take the public key from the [dcd-cli repository](https://github.com/devicecloud-dev/dcd-cli/tree/production/release-keys) on GitHub and check the signature with `openssl`.

These steps check the macOS Apple silicon binary of 5.17.0. Change `v` and the file name for another release or platform. On Windows, run them in WSL with `dcd-windows-x64.exe`.

```bash
v=5.17.0
base="https://get.devicecloud.dev/download/$v"
curl -fsSL -O "$base/SHA256SUMS" -O "$base/SHA256SUMS.sig" -O "$base/dcd-darwin-arm64"
curl -fsSL -O https://raw.githubusercontent.com/devicecloud-dev/dcd-cli/production/release-keys/stable-p256-a.pem
```

1. Rebuild the signed message from the version and the hash of `SHA256SUMS`:

   ```bash
   printf 'dcd-cli-release/v1\nversion=%s\nsha256sums=%s\n' "$v" \
     "$(openssl dgst -sha256 SHA256SUMS | awk '{print $NF}')" > message
   ```

2. Check the P-256 signature. It prints `Verified OK`:

   ```bash
   grep '^ecdsa-p256-sha256 stable-p256-a ' SHA256SUMS.sig | cut -d' ' -f3 | openssl base64 -d -A > signature
   openssl dgst -sha256 -verify stable-p256-a.pem -signature signature message
   ```

3. Check the binary against `SHA256SUMS`. It prints `dcd-darwin-arm64: OK`:

   ```bash
   grep '  dcd-darwin-arm64$' SHA256SUMS | shasum -a 256 -c
   ```

   On Linux and in WSL, use `sha256sum -c` in place of `shasum -a 256 -c`.

With OpenSSL 3.5 or later, you can check the ML-DSA-65 signature too. The `openssl` that comes with macOS can't, but one installed with Homebrew can. It prints `Signature Verified Successfully`:

```bash
curl -fsSL -O https://raw.githubusercontent.com/devicecloud-dev/dcd-cli/production/release-keys/stable-mldsa65-a.pem
grep '^ml-dsa-65 stable-mldsa65-a ' SHA256SUMS.sig | cut -d' ' -f3 | openssl base64 -d -A > signature-mldsa
openssl pkeyutl -verify -pubin -inkey stable-mldsa65-a.pem -rawin -in message -sigfile signature-mldsa
```

For a beta, use `beta-p256-a` and `beta-mldsa65-a` in place of the stable key names.

If a check fails, don't run the binary. Email [security@devicecloud.dev](mailto:security@devicecloud.dev) with the version and the platform.

## Signing keys

| Key | Algorithm | Signs |
| --- | --- | --- |
| `stable-p256-a` | ECDSA P-256 | Stable releases |
| `stable-mldsa65-a` | ML-DSA-65 | Stable releases |
| `beta-p256-a` | ECDSA P-256 | Betas only |
| `beta-mldsa65-a` | ML-DSA-65 | Betas only |

`stable-p256-b` and `stable-mldsa65-b` are standby keys. The CLI and the install scripts already trust them, so we can replace the `-a` keys without breaking installs or upgrades. All six public keys are in [`release-keys/`](https://github.com/devicecloud-dev/dcd-cli/tree/production/release-keys) in the dcd-cli repository.
