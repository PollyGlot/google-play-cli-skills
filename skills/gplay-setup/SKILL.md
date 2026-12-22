---
name: gplay-setup
description: gplay authentication with `gplay auth`. Use when setting up gplay for the first time, switching, rotating or removing a stored service account, or diagnosing an auth failure (exit 10/11) on any gplay command.
---

# gplay setup (auth)

Covers the `auth` namespace. Shared conventions are in `gplay-cli-usage`.

## The credential

gplay authenticates as a **Google Cloud service account**, invited by its
email in Play Console under **Users and permissions** (the old Setup → API
access page no longer grants access). Supply its JSON key
via `gplay auth login` (a stored Account in the OS keystore, with a file
fallback in CI containers), `GPLAY_SERVICE_ACCOUNT`, or `--service-account`;
precedence in `gplay-cli-usage`.

## First-run flow

```bash
# 1. Register the service account as the active Account. --developer-id records
#    the Play Console developer account id that `gplay team` and `customapps` address.
gplay auth login --service-account ./service_account.json --developer-id <id>

# 2. Confirm what gplay will use, and where the credential lives.
gplay auth status

# 3. Ordered diagnostics; --package adds the "is the SA invited on this app" round-trip.
gplay auth doctor --package com.example.app
```

`auth doctor` is the first move when an authenticated command fails: it stops
at the first failing check, and the exit code says what failed (gplay 2.9.1+):

| Exit | Meaning |
|---|---|
| `10` | the credential is refused or unreadable |
| `11` | the key is valid but not invited on the app (tested only with `--package`) |
| `40` / `50` / `60` | Google 5xx / network failure or timeout / rate limit: says nothing about the key, retry (`--retry`, `--timeout`) |

Older builds exit `10` for a network failure too.

A private key cut short, as a badly pasted CI secret often is, exits `10` on
every command before any request (gplay 2.9.1+; older builds report a retryable
`50`). Copy the whole JSON file into the secret again.

Exit `11` has a second cause: the Google Play Android Developer API is
disabled on the service account's Cloud project. gplay 2.8.0+ tells them apart:
that case carries the diagnostic code `API_DISABLED` and says to enable the
API under APIs & Services in Google Cloud, not to grant access in Play
Console. Follow the hint the error names.

## In CI

Pass the key through `GPLAY_SERVICE_ACCOUNT` from a secret; no `auth login`.
On GitHub Actions, install gplay with the `PollyGlot/setup-gplay@v1` action
(Linux, macOS and Windows runners, checksum-verified, cached) rather than
piping the install script into `sh`; pin a release with its `version:` input:

```yaml
- uses: PollyGlot/setup-gplay@v1
  with:
    version: v2.9.1
- run: gplay auth doctor --package com.example.app
  env:
    GPLAY_SERVICE_ACCOUNT: ${{ secrets.GPLAY_SERVICE_ACCOUNT }}
```

## Managing stored accounts

```bash
gplay auth list                     # every registered Account
gplay auth logout <name> --confirm  # remove an Account from the config + keystore
```

Rotate or switch by running `gplay auth login` again (the new Account becomes
active; `--activate=false` only adds it), or target one per command with
`--account <name>`.

## Verify, then hand off

Once `auth doctor` is green, move to `gplay-apps`: `gplay apps add <package>`,
then `gplay init` to pin it.
