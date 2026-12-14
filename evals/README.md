# Skill evals

These are pressure scenarios, not unit tests. Run each one with a fresh subagent.

1. Run the prompt in "Setup" without the skill. Record the failure.
2. Run it again with the skill loaded.
3. If the agent finds a new shortcut, add a rule to the skill and rerun.

Keep one scenario per skill. Add a scenario only when a real failure appears.

## Routing regression set

`routing-cases.jsonl` holds 23 query-to-skill cases. Run:

```bash
python3 scripts/eval-routing.py --verbose
```

It reports Hit@1, MRR, inject precision, false-positive rate, decision accuracy, p50/p95 latency, and average injected context tokens. This is a regression set, not a held-out benchmark. Add a case when a real miss appears; do not tune only to the file.

`routing-heldout.jsonl` is a 13-case unseen probe. Run it with body measurement:

```bash
python3 scripts/eval-routing.py --cases evals/routing-heldout.jsonl --body --verbose
```

Do not tune on the held-out file. Use it to measure generalization, then add only genuinely new failures to the regression set.

Use `routing-development.jsonl` for 48 labeled development prompts. Pass its path with `--cases` to report results by prompt group.
