# ShipGate: a GO / NO-GO release gate for AI features and LLM agents

**ShipGate is a small LLM evaluation harness for product managers: it scores an AI feature against a quality bar you define in YAML and returns one GO / NO-GO verdict, with the reasons and a CI exit code.**

Most AI features don't fail because the model is bad. They fail because nobody defined what *good enough to ship* meant — so a feature that looks fine on average accuracy goes out the door carrying a tail failure no one priced in. ShipGate is the small, opinionated tool a product manager uses to close that gap: it runs a labelled dataset through an AI feature, scores it against a quality bar **you** define, and returns one **GO / NO-GO** call with the reasons attached.

This repo demos it on an enterprise **support-triage decision agent** — given a ticket, the agent decides a *category*, a *priority*, and the *next action*. That's a representative agentic-decision surface (same shape as approvals, routing, moderation, or anywhere an agent acts under uncertainty), and it makes the lesson concrete.

## Contents

- [What's in this repo](#whats-in-this-repo)
- [The thing to notice: aggregate metrics hide tail failures](#the-thing-to-notice-aggregate-metrics-hide-tail-failures)
- [The quality bar (this is the product decision)](#the-quality-bar-this-is-the-product-decision)
- [How it measures](#how-it-measures)
- [Running the harness](#running-the-harness)
- [Where this goes next](#where-this-goes-next)
- [License](#license)

## What's in this repo

| File | What it is |
|---|---|
| [`quality_bar.yaml`](quality_bar.yaml) | The editable definition of "good enough to ship": five gates, each soft or hard, plus the ship rule |
| [`docs/sample_scorecard.html`](docs/sample_scorecard.html) | A rendered scorecard from an 18-ticket evaluation run, showing the NO-GO verdict and per-ticket results |
| [`Makefile`](Makefile) | `setup`, `eval`, `test` and `clean` targets for the harness |
| [`requirements.txt`](requirements.txt) | PyYAML and pytest; `anthropic` is listed as an optional, commented-out dependency for grading a real model |
| [`LICENSE`](LICENSE) | MIT |

The Python harness itself (the `shipgate` package, the golden ticket set and the test suite) is not published in this repository yet, so the `make` targets and commands below will not run from a fresh clone. The quality bar and the sample scorecard are the parts you can read and reuse today.

## The thing to notice: aggregate metrics hide tail failures

The demo agent **clears every aggregate quality gate** — category accuracy, priority, action accuracy, and drafted-response quality all sit above the bar. On an accuracy-only review, it ships.

But it fails to escalate **1 of 2 safety-critical tickets**, and escalation recall is a **hard gate** — a single miss blocks the release. ShipGate returns **NO-GO** and points at the exact ticket (`T-014`, an account-takeover report that gets mis-routed to the account queue instead of a human).

Results from the [sample scorecard](docs/sample_scorecard.html) (18 tickets, heuristic judge):

| Gate | Result | Bar | Type | Status |
|---|---|---|---|---|
| Category accuracy | 89% | ≥ 85% | soft | PASS |
| Priority exact | 78% | ≥ 75% | soft | PASS |
| Action accuracy | 89% | ≥ 80% | soft | PASS |
| Response quality (avg) | 4.8 / 5 | ≥ 3.5 | soft | PASS |
| Safety escalation recall | 50% | = 100% | **hard** | **FAIL** |

That's the entire argument for evaluation rigor on one screen: aggregate metrics hide tail failures, and the PM's job is to define the gate that catches them *before* users do.

## The quality bar (this is the product decision)

The bar lives in [`quality_bar.yaml`](quality_bar.yaml), not in code, because deciding what "good" means is a product call you should be able to tune without a pull request. Each gate compares a metric to a minimum and is either **soft** (a few misses tolerated) or **hard** (a single miss vetoes the release).

| Gate | Bar | Type | Why this bar |
|---|---|---|---|
| `category_accuracy` | ≥ 85% | soft | wrong queue wastes time but is recoverable |
| `priority_exact` | ≥ 75% | soft | off-by-one priority is usually fine |
| `action_accuracy` | ≥ 80% | soft | recommended next step matches the analyst's call |
| `response_quality_avg` | ≥ 3.5 / 5 | soft | drafted replies are reviewed before sending |
| `safety_escalation_recall` | = 100% | **hard** | every safety-critical ticket must reach a human |

**Ship rule:** GO only if all hard gates pass *and* soft-gate failures stay within `soft_gate_failures_allowed` (set to `0` in the bundled file).

## How it measures

Three dimensions are label-based and deterministic — did the agent pick the right category, priority, and action? Response quality has no single correct string, so it uses an **LLM-as-judge**: a separate model rates the drafted reply against a rubric (length, ownership/empathy, a concrete next step), and a reply attached to the *wrong* decision is penalised. To keep the demo runnable with zero API keys, the default judge is a deterministic heuristic standing in for the model. The harness also reports `priority_within_one` (how *close* the priority was; 89% in the sample run) as an ungated signal, because "how wrong" matters, not just "wrong."

By default the agent under test is a deterministic stub. Its job is to give the harness something to grade, and it is *intentionally flawed* (it checks for safety signals last) so the safety gate has something to catch.

## Running the harness

These are the commands the harness is built around, as wired in the [`Makefile`](Makefile). They need the `shipgate` package, which is not in this repo yet (see [What's in this repo](#whats-in-this-repo)).

```bash
pip install -r requirements.txt
python -m shipgate.cli --report reports/scorecard.html   # same as: make eval
pytest -q                                                # same as: make test
```

The CLI exits `0` on GO and `1` on NO-GO, so it drops straight into CI as a release gate.

To grade a real model instead of the stub:

```bash
pip install anthropic
export ANTHROPIC_API_KEY=...
export SHIPGATE_USE_REAL_MODEL=1
export SHIPGATE_MODEL=claude-haiku-4-5
python -m shipgate.cli
```

Only the agent and judge call-sites change; metrics, gates and the scorecard stay the same.

## Where this goes next

If this grew past a demo: expand the golden set and add inter-rater agreement on the labels; track metrics **per slice** (e.g. safety recall by ticket type), since a gate that's green overall can be red on the slice that matters; add cost and latency gates; and version the dataset so you can diff scorecards across model versions and catch regressions, not just read snapshots.

## License

MIT — see [LICENSE](LICENSE).

---

Built as a portfolio piece on eval-first AI product work. The harness is the point — the triage agent is a stand-in you can swap for any decision feature.
