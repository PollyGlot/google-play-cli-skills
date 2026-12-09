# Vitals-gated rollout (`releases gate`)

`releases gate` (`[experimental]`, gplay 2.9.0+) judges the release in
progress on `--track` exactly as `gplay vitals health` does (same thresholds,
`--min-users` and one-day window, see `gplay-vitals`), then acts on the
verdict along the ladder `--steps` declares:

| Verdict | Action | Exit |
|---|---|---|
| healthy | advance `userFraction` to the next step above the live one; a step of 100 completes the rollout | `0` |
| degraded | halt the release (it keeps its fraction) | `70` |
| insufficient data | hold, nothing written | `71` |

```bash
gplay releases rollout --track production --version-code 1042 --staged 0.01 --confirm   # the gate never starts a rollout
gplay releases gate --track production --steps 1,5,20,50,100 --dry-run                  # verdict and transition, writes nothing
gplay releases gate --track production --steps 1,5,20,50,100 --confirm --output json > gate.json
```

- The current step is the live `userFraction`, read from Play on every run
  (no state of its own). The gate never lowers a rollout; a fraction at or
  above the top step holds, so a ladder without `100` (`1,5,20,50`) leaves
  `releases complete` to a human.
- Run it **once a day** from a schedule: vitals refresh daily, and each run
  moves at most one step, so an hourly job climbs the whole ladder on one
  day of data.
- `--confirm` is required for every live run on production and form-factor
  production tracks (exit `3` without it). `--dry-run` needs no `--confirm`
  and runs under `GPLAY_READONLY`, which refuses the live run (exit `4`).
- Exit `30`: no release in progress, including one the gate already halted
  or completed, or a wrong `--package`/`--track`. Do not read it as success.
- Exit `60`: two releases in progress, a pinned Edit from `gplay edits begin`
  (refused under `--dry-run` too: commit or discard it first), or the release
  changed between verdict and write (re-run). Exit `2`: `--steps` missing,
  not increasing, or outside `(0, 100]`.
- After a halt (`70`) and a fix, resume with the versionCode from
  `.health.release.versionCodes` in `gate.json`; the next run picks the
  release up from its fraction:
  `gplay releases resume --track production --version-code <code> --confirm`.

`gate.json` carries `decision` (`action`, `fromUserFraction`,
`toUserFraction`, `reason`), `health` (the full `vitals health` report) and
`result` (the release as written). A ready-made GitHub Actions workflow is
at https://gplay.sh/docs/guides/vitals-gated-rollout/.
