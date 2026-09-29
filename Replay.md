<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Replay

**Regression testing for agents that never give the same answer twice.**

| | |
|---|---|
| **Status** | Works |
| **Package** | `merlin_replay` (Python, pytest plugin) |
| **Bundle size** | about 1.2 MiB at most, small enough to keep in git beside your tests |

***

## In plain words

You cannot test an agent the way you test normal software, because it gives a
different answer every time. So teams either do not test agents, or they write
tests so loose they catch nothing.

This records one run of your agent as a small file of fingerprints (kilobytes,
not gigabytes) and keeps it beside the test. Later the run is played back and
compared. If anything changed, it names **the exact step and the exact word**
where it changed.

### The everyday example

Someone edits one word in a prompt template. The test fails and says:

```
DIVERGENCE at step 3
  level:    tool call
  expected: query_db(args=revenue_2023)
  actual:   query_db(args=revenue)
  matched before: 3 steps
```

The mistake is caught before a customer sees it, and you are told where to look.

***

## Two modes, and you need both

| Mode | Compares | Use it for |
|---|---|---|
| **strict** | everything, bit for bit | catching an unintended change |
| **semantic** | the decisions: which tools, in what order, with which arguments, which branch, how many steps, the final answer | surviving a deliberate model upgrade |

**Why semantic mode exists.** Strict mode fails on **every** model upgrade.
That is correct, because everything changed. But a suite that goes red on every
upgrade is a suite people switch off. Semantic mode asks whether the agent
still *decided* the same things.

Semantic mode does **not** check whether two answers "mean the same", and it
does not check whether the answer is correct. Every check is an equality, so
the test itself stays deterministic.

***

## Recording and replaying

Turn on the plugin in `conftest.py`:

```python
pytest_plugins = ["merlin_replay.pytest"]
```

Use the `replay` fixture in a test:

```python
def test_research_agent(replay):
    with replay("research-basic"):
        result = my_agent.run("What was 2023 revenue?")
    assert result.answer          # your own assertions still run
```

Then run pytest:

```bash
pytest --record        # capture bundles; commit tests/replays/
pytest                 # replay and compare
pytest --semantic      # compare decisions only; survives a model upgrade
pytest --re-record     # accept an intentional change (refused in CI)
pytest --strict-only   # treat a scope mismatch as a failure
pytest --replay-dir D  # where bundles live (default: tests/replays)
```

**A missing bundle is a clear failure.** It is never recorded automatically,
because that would make a fresh checkout pass every test without checking
anything. Run `pytest --record` first.

**`--re-record` is refused when a CI variable is set.** Re-recording in CI would
turn every failure green. Re-record on your own machine, review the change,
and commit the bundle.

**Tracing is off by default.** With no trace active, nothing is recorded.
Recording costs about 1 µs per step.

Want to see it first? `python -m merlin_replay.demo` runs a short demo with no
GPU and no model download.

***

## Check scope before you trust a result

```python
from merlin_replay import check_scope

result = check_scope(recorded_manifest_json, gpu_model="...", gpu_arch="...")
print(result.verdict, result.report)
```

From C, the same check is `merlin_replay_check_scope(...)`.

**A scope mismatch is not a test failure.** Do not mix up the two. A bundle
recorded on different hardware tells you something different from a bundle
whose agent really changed. The plugin reports a scope mismatch as a warning,
not as a divergence (unless you pass `--strict-only`).

**The GPU boundary was measured:**

| | |
|---|---|
| CPU results, A40 vs H100 | **identical** |
| GPU results, A40 (sm_86) vs H100 (sm_90) | **different** |

So strict replay is limited to **one engine build on one GPU architecture**.
The checker also refuses a bundle recorded on CPU and replayed on GPU, even
when every other field matches.

**Passing the scope check does not guarantee a bit identical replay.** It is a
compatibility rule, not a proof.

***

## What is in a bundle, and what is not

**In:** a manifest, one line per step, one line per tool call, and your
assertions. Fingerprints only.

**Not stored:**

| | |
|---|---|
| tool responses | **hashes only**; you supply the mocks |
| KV cache data | never; it is far too large |
| model weights | never |

**Sharing a bundle with someone who may not see the content:** set
`GALAHAD_REPLAY_REDACT=1` when you record. The input and output token ids are
replaced with a digest, so the prompt and the answer cannot be read back.
Strict replay still works. Without it, a bundle contains raw token ids, which
can rebuild the prompt through the tokenizer, and the recorder warns you.

**A redacted bundle needs its stored memory to still be there.** If a block it
uses has been removed from the store, replay stops with an error that names the
step and the block. Keep those blocks, or record again without redaction.

**Side effects are not undone.** The email was still sent.

***

## What it does not do

| | |
|---|---|
| It does not say whether the answer is **correct** | that is evaluation, and is out of scope |
| No similarity scores, no model judging a model | a threshold nobody can defend is worse than no test |
| It does not replay runs with random sampling safely | a run with randomness may replay only by luck |

**Pin your sampling for runs you want to replay.** Set temperature to zero. With
temperature above zero, a recorded bundle may pass or fail for reasons that have
nothing to do with your change.

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| every replay fails after a hardware move | strict mode is per GPU architecture | check scope first; use semantic mode across hardware |
| every replay fails after a model upgrade | expected in strict mode | use `pytest --semantic` |
| flaky pass and fail on the same code | sampling is not pinned | set temperature to zero for replayed runs |
| `no bundle for 'name'` | the bundle was never recorded | run `pytest --record`, then commit `tests/replays/` |
| `--re-record` refused | a CI variable is set | re-record locally and commit the bundle |
| "the replay failed" with no detail | you read the status, not the report | read the full report; from C, `merlin_replay_last_report` names the step and token |

***

## Related

* [Inspector](Inspector): one moment rather than a whole run
* [Agent Connectors](Agent-Connectors): where the steps come from
* [Install](Install) · [API Reference](API-Reference)
