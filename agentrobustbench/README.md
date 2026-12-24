# AgentRobustBench oracle results

Oracle results for the AgentRobustBench adapter, [harbor-index/adapters#86](https://github.com/harbor-index/adapters/pull/86).

## Current version (adapter `a75b3b2` and later; upstream `306a8e1`)

| Run | Tasks | Reward 1.0 | Exceptions | Command |
|---|---|---|---|---|
| [`oracle-full-v3/`](oracle-full-v3) | 3,721 | 3,721 | 0 | `harbor run -p datasets/agentrobustbench -a oracle -n 8 --jobs-dir jobs --job-name oracle-full-v3` |

Harbor 0.28.0, local Docker, 2026-12-21, 5h 36m 5s, retries off. The tasks were generated from upstream AgentRobustBench `306a8e1`, which drops the trailing RoTBench reference assistant turn. Tasks generated from the current pin (`bf148ac`) differ from these only in the source-commit lines of the vendored files' headers. All 1,194 transition trials were scored on the second submission. `oracle-full-v3.png` is the run's terminal summary, rendered from its log; the command line at the top is taken from `config.json`.

`checks-v3/nop-parity.result.json`: `nop` on the 230 parity tasks (`harbor run -p datasets/agentrobustbench-parity -a nop -n 8 --jobs-dir jobs --job-name nop-parity-v3`, 2026-12-21): reward 0 on all 230, 0 exceptions.

## Previous version (`f4a91f8`)

| Run | Tasks | Reward 1.0 | Exceptions | Command |
|---|---|---|---|---|
| [`oracle-full-v2/`](oracle-full-v2) | 3,721 | 3,721 | 0 | `harbor run -p datasets/agentrobustbench -a oracle -n 8 --jobs-dir jobs --job-name oracle-full-v2` |

Harbor 0.28.0, local Docker, 2026-12-15, 7h 0m 45s, retries off. In this version, the verifier runs in its own offline container and the agent phase is offline. The tasks were generated from `f4a91f8`; the run's copy of `tests/test.sh` differs from that commit only in the wording of one comment. The 230 tasks of the parity split (`--split parity`) are byte-identical to the same tasks in this run. `oracle-full-v2.png` is the run's terminal summary, rendered from its log; the command line at the top is taken from `config.json`.

`checks-v2/` holds three small checks on the same version:

| Check | Task | Result |
|---|---|---|
| Broken verifier | a copy of one task with `tests/expected.json` removed | `RewardFileNotFoundError`, no reward: the trial is left out of the mean instead of scoring 0 |
| Network | a copy of one task whose oracle first tries github.com, huggingface.co and pypi.org from the agent phase | all three requests fail (`net-probe-agent-output.txt`); reward 1.0 |
| No-op agent | `nop` on one static and one transition task | reward 0.0 on both, no exceptions |

Only the job-level `result.json` files are included for the checks: their `config.json` files contain local paths.

## First version (before `f4a91f8`)

| Run | Tasks | Reward 1.0 | Exceptions | Command |
|---|---|---|---|---|
| [`oracle-full/`](oracle-full) | 3,721 | 3,721 | 0 | `harbor run -p datasets/agentrobustbench -a oracle -n 12` |
| [`oracle-parity/`](oracle-parity) | 230 | 230 | 0 | same, on the parity split (`--split parity`) |

Harbor 0.28.0, local Docker. Full run: 2026-12-07, 1h28m. `oracle-full-3721.png` is its terminal summary.

## Files

Each run folder holds:

- `result.json`: Harbor's job result, unchanged.
- `config.json`: Harbor's job config, unchanged.
- `trials.csv`: one row per trial: task id, group, mode, reward, exception, and from the verifier's `details.json` the number of submissions and which one was scored. Transition tasks are scored on the second submission (`n_submissions = 2`, `scored_attempt = 2`).

Per-trial folders are not included: they contain local paths.
