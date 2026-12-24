# Kirksey Forecast Ledger

Public, scored forecasts about trade-control decisions.

| # | Question | Deadline | Base rate | Agent | Final | Status |
|---|---|---|---|---|---|---|
| [001](forecasts/001-affiliates-rule-suspension.md) | Will BIS extend the suspension of the Affiliates Rule beyond 10 January 2027? | 10 Jan 2027 | 80% | 87% | 80% | Open |

**Scoreboard:** 1 open, 0 resolved, 0 void. [Scoring rules, version 1.0](RULES.md).

## Check it yourself

Every forecast is committed before its outcome is public, and no entry is ever edited or deleted. One command shows the full history of every entry:

```sh
git clone https://github.com/dinkycoder/kirksey-ledger && cd kirksey-ledger && git log --follow --format="%H %cI %s" -- forecasts/
```

## How to read an entry

Each entry carries three probabilities. The **base rate** comes from a fixed formula applied to past cases. The **agent** number is the AI system's own estimate. The **final** number is approved by a named person and is the firm's forecast. All three earn a Brier score when the question resolves. Lower is better, and a forecaster who always says 50% scores 0.25.

## What this is not

It is not legal, compliance or investment advice, and it states no legal conclusions. A question asks whether a public document will exist, and never what the law requires. Every question concerns a public act and rests on public sources.

## If you screen exports for a living

Read forecast 001, then open an issue and say which question you would have asked instead.

---

Kirksey · agentic private sector intelligence
