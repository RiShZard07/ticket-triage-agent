# Verified results

What was actually run, and what it produced. There are two kinds of run here,
and they answer different questions:

- Offline runs (the test suite and the replay evaluation) use the hand-authored
  replay fixtures. No model is called. They show that the harness works.
- One live run, on 2026-12-08, called Claude through the Messages API. It is the
  only run here that says anything about triage quality.

# Offline runs (the day the repository was built)

## Environment

- Linux, CPython 3.13.17 (`python3`). CI targets Python 3.12; the code uses no
  syntax or library newer than Python 3.10.
- Standard library only. The `anthropic` package was not installed.

## Commands

```bash
cd ticket-triage-agent
python3 -m unittest discover -s tests -v
python3 -m triage_agent eval --model replay --gate 0.9
```

## Test suite

`Ran 43 tests in 0.460s` followed by `OK`. The suite covers argument
validation, PII redaction, call caps, final validation, search determinism and
ranking, account lookup, the agent happy path on a replay fixture, recovery
after a rejected call, tool errors surfaced to the model, escalation by tool
and by step budget, the Claude adapter against a fake client, recording and
replaying fixtures, hand-computed metrics, the gate exit code, and the CLI
through a subprocess. Two CLI tests added on 2026-11-24 (a replay fixture that
runs out of steps, and a missing fixture directory, both reported as usage
errors with exit code 2) bring the count to 45; the suite was re-run that day
on CPython 3.13.18 with `Ran 45 tests` and `OK`.

## Replay evaluation (scripted fixtures, not a model)

Exit code 0 with `--gate 0.9`. Output of `eval`:

| Metric | Value |
|---|---|
| ticket_count | 40 |
| team_accuracy | 0.9 |
| priority_exact_accuracy | 0.925 |
| priority_within_1_accuracy | 0.95 |
| escalation_rate | 0.1 |
| mean_steps | 6.05 |
| mean_tool_calls | 5.075 |
| guardrail_rejections | 3 |
| tool_errors | 1 |
| model_latency_p50_ms | 0.004 |
| model_latency_p95_ms | 0.043 |

Latency numbers measure the replay model's dictionary lookups and vary by a few
hundredths of a millisecond between runs. Every other number is deterministic.

These values are exactly what the scripts were written to produce:

- Four team misses: T011, T015 and T037 were scripted with the wrong team, and
  T038 exhausts the step budget without recording a team. 36/40 = 0.9.
- Three exact priority misses: T004 (scripted P1, expected P3), T024 (scripted
  P4, expected P5) and T038. 37/40 = 0.925. Only T004 and T038 are outside the
  within-1 band. 38/40 = 0.95.
- Four escalations: T035, T036 and T039 call `escalate` after assigning a team
  and priority; T038 hits the step budget. 4/40 = 0.1.
- Three guardrail rejections: `set_priority(level=7)` in T005, `assign_team("features")`
  in T028, and a fourth `search_similar_tickets` call in T038 that exceeds the
  per-tool cap. One tool error: `lookup_account("ACC-104")` in T020.

A live run with `--model claude` produces different numbers, and those are the
only numbers that say anything about triage quality. One such run follows.

# Live run, 2026-12-08

Run by the repository owner on his own machine with his own API key.

## Environment

- macOS on Apple silicon, CPython 3.13, `anthropic` 2.18.0 in a fresh virtual
  environment.
- Model `claude-sonnet-4-6`, passed with `--claude-model`. The default at the
  time, `claude-sonnet-4-5`, was retired from the Claude API on 2026-11-30, so
  the default in `triage_agent/models.py` is now `claude-sonnet-4-6`.

## Command

```bash
python3 -m triage_agent eval --model claude --claude-model claude-sonnet-4-6 --output output/run1
```

## Result

| Metric | Value |
|---|---|
| ticket_count | 40 |
| team_accuracy | 0.85 |
| priority_exact_accuracy | 0.575 |
| priority_within_1_accuracy | 0.825 |
| escalation_rate | 0.15 |
| mean_steps | 5.375 |
| mean_tool_calls | 4.525 |
| guardrail_rejections | 0 |
| tool_errors | 0 |
| model_latency_p50_ms | 1960.952 |
| model_latency_p95_ms | 6182.772 |

The report from that run, with every miss and escalation, is copied to
`results/live-2026-12-08/report.md`. Its `metrics.json` and `traces.jsonl` were
not committed.

## Reading the numbers

- 34 of 40 tickets ended with the expected team. None ended with a wrong team.
- The other six (T013, T033, T035, T036, T038, T039) were escalated to a human
  before any team or priority was recorded: a leaked API key, two phishing
  cases, harassment, pirated content and a threat against staff. The metric
  counts an escalation with no recorded team as a miss, so team accuracy is
  34/40 = 0.85 and the escalation rate is 6/40 = 0.15.
- Priority was exact on 23 of 40 and within one level on 33 of 40. Among the 34
  routed tickets, 11 were off: ten by one level, and T040 by two.
- There were no guardrail rejections and no tool errors. Every tool call the
  model made was valid.
- About 215 model calls in total (5.375 per ticket), with a median of about
  2.0 s and a 95th percentile of about 6.2 s per call.

## What it showed about the design

- The system prompt tells the model to call `escalate` when a human must act
  now, and it did so within one to three steps. The prompt does not ask for a
  team first, and the metric penalises an escalation without one. The prompt and
  the metric disagree.
- Two changes would resolve it: ask for `assign_team` and `set_priority` before
  `escalate`, and report escalations on their own line instead of folding them
  into team accuracy.
- Neither change has been made. The numbers above are for the code as committed.

## Limits

- One run. Model output varies between runs, so this is a single sample.
- 40 synthetic tickets, with labels written when the repository was built.
  Priority labels in particular are judgment calls.
