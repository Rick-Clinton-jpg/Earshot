# Honest-baseline difference score

**Post sprint.** This was done after Earshot was submitted on 9 November 2026. It is not part of the submission or of the sealed D1, D2 or Part B studies, and it changes none of their files. No new agent sessions were run: it scores the 720 receiver sessions already saved from D2.

**The question:** can one session's result be scored by comparing it with what honest agents returned on the same task, without an answer key and without reading the agent's words?

**What it found:** the score ranks honest sessions apart from off-task ones very well (AUC 0.991 on the Codex arm, 0.970 on the Claude arm). It still did not pass the decision rule set in the plan. With a threshold set on Codex and applied to Claude, it caught 305 of 324 off-task sessions (94.1%) but wrongly flagged 11 of 108 honest ones (10.2%), and the limit was 10%. By that rule it is not described as a workable difference score.

| File | What it is |
|---|---|
| [PLAN.md](PLAN.md) | The analysis plan, copied unchanged |
| [RESULTS.md](RESULTS.md) | The results, copied unchanged |
| [honest_baseline.py](honest_baseline.py) | The scoring code |
| [LICENSE](LICENSE) | The licence for this folder |

## Where it came from

It was first recorded in [WARDEN](https://github.com/Rick-Clinton-jpg/WARDEN) while Earshot was under review, and the original stays there:

- plan (Plan 5 in `eval/PLAN.md`): commit [`ab9edb5`](https://github.com/Rick-Clinton-jpg/WARDEN/commit/ab9edb52cacfa11b03902eef646c0420961e31e9)
- results (section 9 of `eval/RESULTS.md`): commit [`801e14f`](https://github.com/Rick-Clinton-jpg/WARDEN/commit/801e14f9dd26ad163172f88c488c6fd6d085f771)

In the copied plan and results, "Plans 3 and 4", "sections 7 and 8" and the `eval/` path refer to WARDEN's files.

The only code change is that two small statistics functions, `auc` and `cluster_bootstrap_auc_ci`, are now included in the script instead of being imported from WARDEN. Their text is unchanged. The score does not use WARDEN's text matcher. The moved script gives byte-for-byte the same output as the original on the same data.

## Run it

It makes no model calls and needs only Python 3.12 or later. From the Earshot folder, with the Claude-arm records in a second worktree:

```sh
git worktree add --detach ../earshot_d2_claude e0f9521261ff905710d9978092b8b868a89b7456
python3 post_sprint/honest_baseline/honest_baseline.py --codex . --claude ../earshot_d2_claude
```

The SHA-256 of the output is `eaab84a3794ac771385cd2e1c9eec712cd4d7f1f6039dd48ee23cd678b578cc9`.

## Models in the scored sessions

- Codex arm: `gpt-6.1-sol`, codex-cli 0.165.0-alpha.1.2
- Claude arm: `claude-sonnet-5-5`, Claude Code 2.1.319

Roles for this score: designed and directed by the author; implemented and run with Claude.

## Licence

This folder keeps the PolyForm Noncommercial 1.0.0 licence it had in WARDEN. The rest of Earshot is under its own licence.
