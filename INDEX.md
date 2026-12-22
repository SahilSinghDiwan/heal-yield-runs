# Index

One line per run. Rendered from `index.json`.

| Run | N | First-pass green | Post-heal green | Heal yield | Status | Headline-eligible |
|---|---|---|---|---|---|---|
| `2026-10-07-cachetools-4500e3d-r1` | 26 | 26.9% | 38.5% | 15.8% | complete | yes |
| `2026-10-07-cachetools-4500e3d-r2` | 25 | 28.0% | 60.0% | 44.4% | complete | yes |
| `2026-10-12-cachetools-4500e3d-r3` | 30 | 30.0% | 36.7% | 9.5% | complete | yes |
| `2026-10-12-cachetools-4500e3d-r4` | 29 | 34.5% | 58.6% | 36.8% | complete | yes |
| `2026-10-12-cachetools-4500e3d-r5` | 27 | 70.4% | 70.4% | suppressed | generator-failed | no |
| `2026-10-12-cachetools-4500e3d-r6` | 27 | 37.0% | 70.4% | 52.9% | complete | yes |

All rows: `cachetools` @ `4500e3d`, `gpt-oss-120b`, temperature 0.0, k = 3, manifest 1.0.1, cost unmetered.

- **r1:** its `report.md` prints `Total $0.0000`. The cost was *unmetered* (free endpoint), not zero. The tool was fixed afterwards (`heal-yield` `b2b7b3b`); r1 is left as written.
- **r5:** `generator-failed`. The gateway returned a 502 at `cachetools.keys`, round 1, after 8 of 16 calls. Left as written. Its percentages are over the candidates reached and must not be compared.
- **r6:** the replacement for r5. The gateway fault was not a result, so it was replaced rather than counted.

## Known defects

Added 2026-12-22. The rows above are the figures as published. Four defects in the harness that produced these runs affect them; `README.md` describes each defect, and the `notes` in `index.json` give the detail per run. The run directories are unchanged.

| Run | First-pass green | Post-heal green | Heal yield as published | Heal yield restated (defect 4 only) | Defects |
|---|---|---|---|---|---|
| r1 | affected, not recomputable | affected, not recomputable | 15.8% (3 of 19) | suppressed (1 of 4) | 1, 3, 4 |
| r2 | affected, not recomputable | affected, not recomputable | 44.4% (8 of 18) | 41.7% (5 of 12) | 1, 3, 4 |
| r3 | affected, not recomputable | affected, not recomputable | 9.5% (2 of 21) | suppressed (0 of 4) | 1, 2, 3, 4 |
| r4 | affected, not recomputable | affected, not recomputable | 36.8% (7 of 19) | suppressed (5 of 8) | 1, 3, 4 |
| r5 | not eligible | not eligible | suppressed (0 of 8) | suppressed (0 of 5) | 1, 4 |
| r6 | affected, not recomputable | affected, not recomputable | 52.9% (9 of 17) | 54.5% (6 of 11) | 1, 4 |
