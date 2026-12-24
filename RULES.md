# Kirksey

*agentic private sector intelligence*

Ledger Scoring Rules · Version 1.0 · Approved 24 December 2026

## Why these rules come first

Kirksey states probabilities about public events before they happen and scores every one in public. The rules are fixed before the first forecast, because a record whose rules can change afterwards proves nothing. They are a protected score under the SDLC Plan, so they change only with the founder's written approval, and a change never applies to a forecast already committed.

## What counts as a forecast

A forecast is a yes-or-no question about a public act by a government or an institution, with a written resolution rule, a deadline and a probability. It counts only if three conditions hold.

1. **A named source settles it.** The resolution rule points to a primary source, such as the Federal Register, and leaves no room for judgment.
2. **It is committed first.** The entry reaches the public ledger before the outcome is public. An entry committed less than 24 hours before the outcome is flagged, and the scoreboard shows results with and without flagged entries.
3. **The probability is a whole percent from 1 to 99.** Certainty is never claimed.

The ledger never forecasts about a private person, and it states no legal conclusions. A question asks whether a public document will exist, and never what the law requires.

## Three probabilities in every entry

| Probability | Where it comes from | Why it is recorded |
|---|---|---|
| **Base rate** | A fixed formula applied to past cases, as set out below | It is the bar the firm must clear. |
| **Agent** | The AI system's own estimate, with the model version | It shows whether the agents add anything to the base rate. |
| **Final** | A named person approves it after reading the evidence | It is the firm's forecast, and it shows whether people add anything to the agents. |

All three are scored on every question. The person writes a first number before seeing the agent's and may then revise it. The final number is the firm's forecast, and the first number stays in the entry for later study. Each entry also records the question, the resolution rule, the source, the deadline and links to the public evidence.

## The base-rate forecaster

Quit signal 3 in the Build Plan compares the firm with a base-rate forecaster, so that forecaster has to be mechanical. Each entry names a reference class: the narrowest set of at least three past cases of the same kind. The class is written down before the current evidence is reviewed. The base rate is then (yes cases + 1) ÷ (cases + 2), rounded to a whole percent. Three extensions out of three therefore give 80% and not 100%. Where no class of three exists, the base rate is 50%.

## Committing

Entries are published in plain text in a public Git repository. The ledger only grows: an entry is never edited or deleted, and a correction is a new entry that points to the old one. Git's own dates can be rewritten [1], so each commit also carries proof of its time from a party the firm does not control. OpenTimestamps proofs anchored in Bitcoin and RFC 3161 time-stamping authorities both provide this today, and the two can be combined [2]. The tool is a method and may change. The requirement may not.

**Sealed entries.** A forecast made for one client can be sealed. Only a SHA-256 fingerprint of the entry and a random salt is published when it is committed. The entry and the salt are published at resolution, and the forecast is scored like any other.

**No updates in this version.** One forecast per question is scored, and it is the first one committed. A later change of view can be added as a note, and the note is not scored.

## Resolving

A person resolves each question from the named source, links the source and saves an archived copy. The written rule decides, even when the result looks unfair to the forecast. A question is void in only three cases: the outcome was public before the commit, the named source no longer exists, or the rule cannot decide what happened. Void entries stay on the ledger with the reason, and the scoreboard counts them.

## Scoring

Each probability earns a Brier score: the square of the gap between the probability and what happened, where yes is 1 and no is 0. Zero is perfect, and a forecaster who always says 50% scores 0.25. A confident forecast that proves wrong is punished hardest.

| Probability of yes | Score if yes | Score if no |
|---|---|---|
| 99% | 0.0001 | 0.9801 |
| 90% | 0.01 | 0.81 |
| 80% | 0.04 | 0.64 |
| 50% | 0.25 | 0.25 |

The scoreboard shows the number resolved and the mean score for the final, agent and base-rate probabilities. It also shows a skill score: 1 − (the firm's mean score ÷ the base rate's mean score). A skill score above zero means the firm beat the base rate. From 20 resolved forecasts the scoreboard adds a calibration table, which checks whether events given 80% happened about 80% of the time. Easy questions can flatter any forecaster, so results are also shown for hard questions alone, meaning those with a base rate from 20% to 80%.

## Quit signal 3, defined

After 50 resolved forecasts, the mean score of the firm's final probabilities must be lower than the base-rate forecaster's mean score on the same questions. If it is not, the firm stops presenting its scores as evidence of skill and says so on the ledger. Fifty forecasts is a small sample, so the scoreboard also shows a 90% range for the difference. The decision uses the plain comparison, so that it cannot be reinterpreted afterwards.

## Choosing questions

Questions come from one place: public events with a dated deadline within 180 days that could trigger a rule a client has signed, or could sign, in an active pack. Each question is logged before it is forecast, and every logged question is forecast. This stops the firm from choosing only the questions it expects to get right.

## Approval

Dayn Kirksey, founder, approved these rules as version 1.0 on 24 December 2026, including the definition of quit signal 3 and the three probabilities in every entry. The rule text above is unchanged from the draft he approved. Each entry records which proof of time its commit carries.

## Sources

1. [git-ots, OpenTimestamps proofs for Git commits](https://pypi.org/project/git-ots/)
2. [IETF draft, Bitcoin-Anchored Temporal Proof for Transparency Services](https://datatracker.ietf.org/doc/html/draft-fassbender-scitt-time-anchor-05)
