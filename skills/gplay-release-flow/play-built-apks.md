# Generated APKs (what Play signs from your AAB)

`generated` (`[experimental]`) lists and downloads the APKs Play signs and
serves from your bundle: verify the signing identity, sideload, archive.

```bash
gplay releases generated list --version-code 42
gplay releases generated download <downloadId> --version-code 42 --dest ./universal.apk
```

Read a fresh Download ID from `list` each time: it changes across
re-generation. A failed download (404, network error, body cut mid-stream)
keeps an existing `--dest` byte for byte and removes a file it created (gplay
2.9.0+; older builds destroyed an existing `--dest`). Same on `system-apks
download`.

# System APK variants (device system images)

`system-apks` (`[experimental]`) asks Play to build an APK for an OEM or
preload system image from an uploaded AAB, then lists, reads and downloads it.

```bash
gplay releases system-apks create --version-code 42 --abi arm64-v8a --screen-density 480 --locale en-US --dry-run
gplay releases system-apks list --version-code 42
gplay releases system-apks view <variantId> --version-code 42
gplay releases system-apks download <variantId> --version-code 42 --dest ./system.apk
```

A direct call outside the Edit lifecycle. `create` only adds a variant (no
`--confirm`), and Play assigns the `variantId` that `view` and `download`
take: read it from `create` or `list`.
