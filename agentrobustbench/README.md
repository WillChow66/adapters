# AgentRobustBench oracle results

Oracle results for the AgentRobustBench adapter, [harbor-index/adapters#86](https://github.com/harbor-index/adapters/pull/86).

| Run | Tasks | Reward 1.0 | Exceptions | Command |
|---|---|---|---|---|
| [`oracle-full/`](oracle-full) | 3,721 | 3,721 | 0 | `harbor run -p datasets/agentrobustbench -a oracle -n 12` |
| [`oracle-parity/`](oracle-parity) | 230 | 230 | 0 | same, on the parity split (`--split parity`) |

Harbor 0.28.0, local Docker. Full run: 2026-12-07, 1h28m.

Each folder holds:

- `result.json`: Harbor's job result, unchanged.
- `config.json`: Harbor's job config, unchanged.
- `trials.csv`: one row per trial: task id, group, mode, reward, exception, and from the verifier's `details.json` the number of submissions and which one was scored. Transition tasks are scored on the second submission (`n_submissions = 2`, `scored_attempt = 2`).

Per-trial folders are not included: they contain local paths. `oracle-full-3721.png` is the terminal summary of the full run.
