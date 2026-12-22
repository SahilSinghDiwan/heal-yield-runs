# heal-yield-runs

Append-only run artifacts for [`heal-yield`](https://github.com/SahilSinghDiwan/heal-yield). Layout and rules: `POLICY.md`. One line per run: `INDEX.md`.

## Check a run (no API key, no Docker, no re-execution)

```
pip install git+https://github.com/SahilSinghDiwan/heal-yield@5b9edd8
heal-yield verify --run runs/2026-10-07-cachetools-4500e3d-r2
```

## What is here — read this before quoting any number

Six runs of one configuration: `cachetools` @ `4500e3d`, manifest v1.0.1, model `gpt-oss-120b` at temperature 0.0, k = 3, run on 2026-10-07 and 2026-10-12. Five completed; one failed.

| Run | N | First-pass green | Post-heal green | Heal yield |
|---|---|---|---|---|
| r1 | 26 | 26.9% | 38.5% | 15.8% (3 of 19) |
| r2 | 25 | 28.0% | 60.0% | 44.4% (8 of 18) |
| r3 | 30 | 30.0% | 36.7% | 9.5% (2 of 21) |
| r4 | 29 | 34.5% | 58.6% | 36.8% (7 of 19) |
| r5 | — | `generator-failed`, not eligible | | |
| r6 | 27 | 37.0% | 70.4% | 52.9% (9 of 17) |

**These are the figures as published. Four defects in the harness affect them: read [Known defects](#known-defects) before quoting any.**

As published, across the five complete runs: first-pass green 26.9%–37.0% (median 30.0%); post-heal green 36.7%–70.4% (median 58.6%); **heal yield 9.5%–52.9% (median 36.8%, mean 31.9%)**.

- **The claim this was published to support is a spread, not a rate** (the defects below undercut the spread too). First-pass green is fairly stable. Heal yield varies by more than 5x between repetitions of the same configuration. A single run's heal yield on this setup should not be read as the tool's heal yield.
- **One run failed and was replaced.** r5 ended `generator-failed` (a gateway 502, after 8 of 16 calls) and cannot be a headline repetition. r6 replaces it. The failure was a gateway fault, not a result, but the choice to replace it is disclosed here. r5 stays in the repository.
- **N differs between runs** (25–30). The generator did not produce the same candidates each time.
- **The model was reached through a free multi-provider gateway.** The harness records the model id the gateway reported. It cannot see which backend served each call or whether temperature 0.0 was honoured. A reader cannot reproduce the generation step without an equivalent endpoint. `verify` re-checks the stored artifacts, not the generation.
- **Cost is unmetered.** The endpoint reports no price. r1's report wrongly prints `$0.0000`; that was a tool defect, fixed afterwards and disclosed here rather than edited, per `POLICY.md`.
- **One target, 4 modules** (`__init__.py` is excluded by the selection rule). This says nothing about other repositories.
- **Run times varied from 3 to about 100 minutes** on the same configuration, which is the gateway's variability and not part of the tool's behaviour.
- Run artifacts contain absolute paths from the machine that produced them (`/Users/...`). Editing them would break the checksums.

## Known defects

Added 2026-12-22. All four are defects in the harness, not in the model. Per `POLICY.md` they are recorded here, in `INDEX.md` and in `index.json`; no run file or checksum has changed. They are fixed in `heal-yield`, and no corrected repetition has been run yet.

1. **The repair round discarded passing tests** (all runs). Passing candidates were sent back for repair with the failing ones. When the model's new file left one out, it was rejected as deleted: all 30 `weakened-rejected` candidates in the complete runs carry that reason, and 18 of them had passed at round 0. Passing tests that stayed were rewritten. Round-0 passes were 22, 13, 26, 21 and 16 in r1, r2, r3, r4 and r6, against published first-pass green counts of 7, 7, 9, 10 and 10.
2. **Parametrized tests were always read as failed** (r3). `test_cachetools_func.py::test_basic_caching_decorator` passed all five cases at round 0 and is recorded `failed`. Current versions of `heal-yield verify` report r3 as NOT VERIFIED on that one record. This repository's CI and the command above install older versions, which do not.
3. **A repair could replace the code under test** (r3; intermediate rounds of r1, r2, r4). The r3 round-3 file for `cachetools._cached` runs `cached._wrapper = _patched_wrapper` when imported. Eight of r3's 11 `passed` candidates ran against that replacement. All files shared one flake-gate process, so it also reached `test_cachetools_func.py`, whose six gate candidates failed all five executions and are published as `still-flaky`. Final coverage for r3 was measured with the replacement in place. In r1 (`cachetools.func`, round 1), r2 (`cachetools._cached`, round 2) and r4 (`cachetools._cached`, round 1) a later round replaced the file before the gate, but results and feedback from the patched round fed the rounds after it.
4. **Heal yield counted some first-pass passes as failures** (all runs). The denominator was every candidate that did not end as a round-0 `passed`. A test that passed at round 0 and was then dropped, broken by a repair, or found to add no coverage counted as a first-pass failure, and one restored by a later round counted as healed.

### What each figure is worth now

| Run | First-pass green | Post-heal green | Heal yield as published | Heal yield restated (defect 4 only) | Defects |
|---|---|---|---|---|---|
| r1 | affected, not recomputable | affected, not recomputable | 15.8% (3 of 19) | suppressed (1 of 4) | 1, 3, 4 |
| r2 | affected, not recomputable | affected, not recomputable | 44.4% (8 of 18) | 41.7% (5 of 12) | 1, 3, 4 |
| r3 | affected, not recomputable | affected, not recomputable | 9.5% (2 of 21) | suppressed (0 of 4) | 1, 2, 3, 4 |
| r4 | affected, not recomputable | affected, not recomputable | 36.8% (7 of 19) | suppressed (5 of 8) | 1, 3, 4 |
| r5 | not eligible | not eligible | suppressed (0 of 8) | suppressed (0 of 5) | 1, 4 |
| r6 | affected, not recomputable | affected, not recomputable | 52.9% (9 of 17) | 54.5% (6 of 11) | 1, 4 |

- **Restated** means: of the candidates that did not pass their stored round-0 execution, how many ended `passed`. Only the arithmetic is corrected. Defects 1 and 3 changed what the loop did, so the restated figures are not what a corrected harness would have measured.
- **Suppressed** means the denominator is below 10, the minimum `METRICS.md` allows.
- r3 uses the stored round-0 artifact for the test in defect 2. From `run.json` alone it is 0 of 5.
- **The published range, median and mean of heal yield (9.5%–52.9%, 36.8%, 31.9%) are not supported.** Only r2 and r6 have a heal yield under the current definition, and two runs do not make a spread.
- First-pass and post-heal green are not recomputed. The tests that passed at round 0 did not reach the flake gate unchanged, so no stored artifact says how they would have done there.

To restate a run yourself, with a `heal-yield` version that has the option: `heal-yield report --run runs/<dir> --metrics-version 2`.
