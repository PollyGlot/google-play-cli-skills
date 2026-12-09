---
name: gplay-release-flow
description: Ship Android releases through Google Play with `gplay releases`. Use when uploading an AAB or APK to a track, promoting a build up the track ladder, steering a staged rollout or gating it on crash and ANR rates, inspecting or downloading what a track holds, building a system APK for a device image, attaching a ProGuard/R8 mapping, sharing a build via Internal App Sharing, or managing legacy OBB expansion files.
---

# gplay release flow

Shared conventions are in `gplay-cli-usage`; onboarding auth is `gplay-setup`.

## Mental model: the track ladder + the rollout state machine

A build is uploaded to one **track** (`internal`, `alpha`, `beta`,
`production`, or any custom closed-track name) and then **promoted** up the
ladder: the same `versionCode`, no AAB re-upload. On a track, the latest
release moves through a small state machine:

```
draft ──► inProgress (userFraction f, 0 < f < 1) ──► completed (no fraction)
               │  ▲
            halt│  │resume
               ▼  │
             halted (fraction preserved)
```

`rollout` sets the fraction, `halt` freezes it, `resume` un-freezes it, and
`complete` ramps to 100%. `--staged` takes a fraction strictly between 0 and
1: `--staged 1.0` exits `2` before any call; a full rollout is `--complete`
(on `upload`/`promote`) or `releases complete`. When a track holds two
releases (e.g. `inProgress` plus `halted`), every verb refuses to guess (exit `60`): pin one with
`--version-code` or `--release-name`.

## Upload a build to a track

```bash
gplay releases upload ./app.aab --track internal
gplay releases upload ./app.aab --track production --staged 0.1 --confirm
gplay releases upload ./app.aab --track production --complete --confirm
```

The track must already exist (see *Track must exist first*). Uploads resume
after a transient interruption.

`upload` also takes a legacy `.apk` (`[experimental]`, same pipeline;
`--format apk|bundle` overrides an ambiguous extension).

### Several artifacts, one release

```bash
gplay releases upload phone.aab wear.aab --track beta --retain-version-code 41
```

Several positional artifacts (per-ABI APKs, a phone plus a Wear bundle) land in
one Edit and one release listing every versionCode, all or nothing: any failure
discards the Edit. `--retain-version-code` keeps an already-uploaded build
serving alongside them (unchecked: a wrong code fails with Google's error).
`--mapping` takes a single artifact: for a multi-artifact release, attach
mappings afterwards with `releases mappings upload`.

`--externally-hosted <file.json>` (`[experimental]`) registers an APK served
from your own host instead of uploading one: Managed Play private apps only
(see `gplay-customapps`), shape in `gplay schema ExternallyHostedApk`.

### Local preflight

Before any byte leaves, gplay checks the artifact by structure (container
format plus declared package name), whatever its extension says: a mismatch
fails offline with exit `20`, no Edit opened. An unreadable manifest degrades
to a stderr `NOTE` and the upload proceeds. `--dry-run` reports the result;
`--mapping` passes unchecked. Same guard on every artifact upload.

On `releases upload` only (gplay 2.8.0+), the preflight also checks Play's
requirements: a `targetSdkVersion` below the level Play requires today for the
artifact's form factor warns with `TARGET_SDK_BELOW_REQUIREMENT`, and, when
the artifact targets API 35+, a 64-bit native library not aligned for 16 KB
pages (or an AAB built with AGP older than 8.5.1) warns with `NATIVE_LIB_NOT_16KB_ALIGNED`. Both warn on stderr and the upload
proceeds; `--strict-preflight` refuses instead (exit `20`, before any Edit
opens). Leave it off for a permanently private
app (exempt).

### Pick the next free versionCode

```bash
VERSION_CODE=$(gplay releases version-code next)
gplay releases version-code next --output json   # nextVersionCode, highestVersionCode, foundIn
```

`releases version-code next` (`[experimental]`, gplay 2.8.0+) prints the
highest versionCode across every uploaded bundle and APK and every release on
every track, plus one; `1` for an app with nothing uploaded. Without
`--output` it prints the bare integer, even under `CI=true` or a pipe; on
failure stdout stays empty and the exit code is kept, so the capture fails
loudly. A pinned Edit's uploads count.

Name release-notes files in BCP 47 (`en-US.txt`): an underscore form
(`en_US.txt`) exits `2` before auth, every offending file in one error.

## Promote a build up the ladder (no re-upload)

```bash
gplay releases promote --from internal --to alpha
gplay releases promote --from beta --to production --staged 0.1 --confirm
gplay releases promote --from alpha --to beta --plan    # read both tracks, write nothing
```

The copy **replaces every release already on `--to`**, a halted or draft one
included, and the ✓ line names the versionCodes it replaced (gplay 2.5.0+).
`--dry-run` reads no track: run `--plan` (`[experimental]`, rules below)
before promoting onto a track that may hold something. `--from` equal to
`--to` exits `2` before any call. The source's `countryTargeting` carries over
to a staged rollout on a production track only (`wear:production` too), the
one place Play accepts it.

Release notes are checked before the Edit opens, `--dry-run` included (also
on `releases upload`): an empty note or one over 500 Unicode characters exits
`20` and names the locale. A `--release-notes-dir` that lacks a locale the
source release carries would delete those notes on `--to`, so `promote`
refuses it with exit `2`, `--plan` included.

## Staged rollout: rollout / halt / resume / complete

These four act on the **latest** release of `--track`.

```bash
gplay releases rollout  --track production --staged 0.25 --confirm   # set fraction → inProgress
gplay releases halt     --track production                           # freeze at current fraction
gplay releases resume   --track production --confirm                 # un-freeze, continue
gplay releases complete --track production --confirm                 # ramp to 100% → completed
```

A track holds one `completed` release at most. `complete` therefore drops the
previous full rollout in the same update, as the Play Console does, and names
its versionCodes as `superseded` on the ✓ line (`--output json` stays the
verbatim `tracks.update` body). Halted, draft and other `inProgress` releases
stay untouched; `rollout`, `halt` and `resume` never drop a release.

### Let vitals drive the rollout

`gplay releases gate --track production --steps 1,5,20,50,100 --confirm`
(`[experimental]`, gplay 2.9.0+), run daily from CI, advances a staged rollout
one step when its crash and ANR rates are healthy (exit `0`), halts it when
degraded (`70`), holds when data is short (`71`). Read
[vitals-gated-rollout.md](vitals-gated-rollout.md) before wiring it.

### Read the live track first with `--plan`

`--dry-run` stays offline, so it cannot say which release a transition hits or
replaces. `--plan` (`[experimental]`, on the four verbs above and on
`promote`) reads the live track and writes nothing: run it before any
production transition, then re-run the same line with `--confirm` instead of
`--plan`.

```bash
gplay releases complete --track production --plan
gplay releases complete --track production --confirm
```

- It names the target release, the status and fraction it would end in, and
  the releases it would supersede or keep. `--output json` carries
  `"plan": true`, never a `tracks.update` body.
- No `--confirm` needed, but a credential: it reads inside the pinned Edit,
  else in a throwaway Edit it discards.
- An ambiguous track fails with exit `60`, as the live call would: add the
  `--version-code` or `--release-name` the plan should use, and keep it on the
  live call.
- `--plan` with `--dry-run` exits `2`; `GPLAY_READONLY` lets `--plan` run.

## Inspect what is on a track

```bash
gplay releases list --track production
gplay releases list --track production --output json
gplay releases list --track production --columns name,status,userFraction
```

`releases list` shows every release on one track; cross-track views are
`gplay-tracks`. Its `status` is the rollout configuration: a `completed`
release can still be in review. For the review and publication state, use
`releases lifecycle list` (`[experimental]`, gplay 2.7.0+, no Edit):

```bash
gplay releases lifecycle list --track production
```

`PUBLISHED` includes partial and halted rollouts. No rejection reasons.

`releases artifacts list` (`[experimental]`) lists every
APK/AAB attached to the app with the versionCode `promote` and `rollout`
accept:

```bash
gplay releases artifacts list --format bundle
```

## Generated and system APKs

`releases generated` (the APKs Play signs from your bundle) and
`releases system-apks` (OEM system images): read
[play-built-apks.md](play-built-apks.md).

## Deobfuscation mappings (symbolicate vitals crash stacks)

```bash
# With the artifact, in the same Edit (the common case):
gplay releases upload ./app.aab --track production --mapping ./mapping.txt --confirm

# After the fact, on an already-published versionCode:
gplay releases mappings upload ./mapping.txt --version-code 42
```

Symbolicated stacks are read in `gplay-vitals`.

## Internal App Sharing (private shareable build links)

```bash
gplay releases sharing upload ./app.aab            # prints a private downloadUrl
gplay releases sharing upload ./app.aab --dry-run
```

`releases sharing upload` (`[experimental]`) bypasses tracks and the Edit
lifecycle: a private QA link, not a release, no `--confirm`. An extension that
names neither format (`build.bin`) exits `2`: pass `--format apk|bundle`.

## Legacy OBB expansion files

APK-only, legacy. When the task touches `.obb` files, read [obb.md](obb.md).

## Production safety

Production defaults to a **draft** (ADR-0002): `--complete` / `--staged`
there, and `rollout`, `resume`, `complete` and `gate` on production, reach
real users, so each requires `--confirm`. `halt` is exempt: it reaches no new
user. Since gplay 2.9.0 a form-factor production track (`wear:production`,
`automotive:production`, `tv:production`, ...) gets the same draft default
and `--confirm` gates; older builds shipped to it `completed`, unconfirmed.

## Track must exist first (trackhint)

`upload`/`promote` to a missing custom track fails with exit `30` and names
the fix: `gplay tracks create <name>` (see `gplay-tracks`), then re-run. The
standard tracks always exist.
