# Risk Scoring Guide

Use this as a simple internal triage aid when the client has not specified a scoring method. It is not a formal standard, compliance rating, or precise probability model. Use the client's approved method if one exists.

## Rate likelihood and impact

Choose a whole number from 1 to 5 for each dimension and explain the evidence. Do not score unknown information as zero.

| Score | Likelihood | Impact |
|---|---|---|
| 1 | Rare in the stated context; no known indicators | Negligible; little operational effect |
| 2 | Unlikely, but plausible | Limited; localized inconvenience or easy recovery |
| 3 | Plausible under current conditions | Material; noticeable service, data, or workload impact |
| 4 | Likely given available evidence or weak controls | Severe; major service or sensitive-data impact |
| 5 | Strong indicators or recurring conditions | Critical; broad outage, major data exposure, or safety concern |

If malicious activity is already observed, treat it as an active or suspected incident and follow the incident response process. Do not reduce the score by labeling an observed event “unlikely.”

## Calculate a provisional score

Multiply likelihood by impact. Use these suggested bands only for consistent triage:

| Score | Suggested band |
|---:|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–14 | High |
| 15–25 | Critical |

Record the selected likelihood, impact, score, band, and a short rationale. A severe impact may justify urgent action even when likelihood is uncertain; use judgment and explain it.

## Record confidence separately

- **High:** supported by direct, relevant evidence.
- **Medium:** some evidence exists, but important details remain unconfirmed.
- **Low:** mostly a report, assumption, or incomplete signal.

Low confidence means “verify,” not “ignore.” State what evidence would change the rating. Do not imply the score is objective or calculated from measured probabilities.

## Initial and remaining risk

If useful, show the initial risk and the expected remaining risk after a proposed control separately. Do not lower the remaining-risk rating until the control is implemented and its success is verified. Record the verification evidence and date.
