# Local preflight of `releases upload`

Before any byte leaves, gplay checks the artifact by structure (container
format plus declared package name), whatever its extension says: a mismatch
fails offline with exit `20`, no Edit opened. An unreadable manifest degrades
to a stderr `NOTE` and the upload proceeds. `--dry-run` reports the result;
the content of `--mapping` passes unchecked. Same guard on every artifact upload.

`releases upload` also reads its other local files before the Edit opens
(gplay 2.9.1+): a missing or unreadable `--mapping`, or a release note that is
not UTF-8, exits `20` naming the file. A `--release-notes-dir` that yields no
note (a Fastlane tree holding `changelogs/`) only warns on stderr and the
release ships without notes: read stderr. `--dry-run` prints the `versionCode`
the manifest declares, `0` when it cannot be read.

On `releases upload` only (gplay 2.8.0+), the preflight also checks Play's
requirements: a `targetSdkVersion` below the level Play requires today for the
artifact's form factor warns with `TARGET_SDK_BELOW_REQUIREMENT`, and, when
the artifact targets API 35+, a 64-bit native library not aligned for 16 KB
pages (or an AAB built with AGP older than 8.5.1) warns with `NATIVE_LIB_NOT_16KB_ALIGNED`. Both warn on stderr and the upload
proceeds; `--strict-preflight` refuses instead (exit `20`, before any Edit
opens). Leave it off for a permanently private
app (exempt).
