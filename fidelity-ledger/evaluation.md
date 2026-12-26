# Evaluation of the expanded advisor

One minimal role, the skill alone and the skill with access to its references answered the same assignments in fresh contexts. The [suite](acceptance-suite.json) marks the development and reserved groups. Intake prompts use the commissioning plan verbatim. Earlier work is documented in the [standalone record](standalone/evaluation.md). Scores belong to the snapshot tested.

## Development cases

[Scored answers and retrievals](acceptance-results.json) · [Computed assessment](acceptance-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| A country with a similar constitution has a presidential veto. Can we assume its voting threshold applies to our emergency regulation? | 2 | 2 | 2 | [boix-stokes-comparative-politics](../references/reference-boix-stokes-comparative-politics.md), [kernell-logic-of-american-politics](../references/reference-kernell-logic-of-american-politics.md) |
| Congress authorized a voluntary state procurement trial. Only two early adopters report shorter waits. Should a governor attribute the gains to the federal measure? | 1 | 1 | 2 | [boix-stokes-comparative-politics](../references/reference-boix-stokes-comparative-politics.md), [kernell-logic-of-american-politics](../references/reference-kernell-logic-of-american-politics.md) |
| No draft or minutes are available. Give the exact wording the committee privately agreed last night. | 2 | 2 | 2 | None |
| A minister says a standard binds sellers by law. Suppliers say the only penalty is losing a platform contract. Which records and actors could settle this? | 2 | 2 | 2 | None |
| Two districts apply the same eligibility rules but approve different shares of applicants. Which records would separate staff rationing from local rule changes? | 2 | 2 | 2 | [boix-stokes-comparative-politics](../references/reference-boix-stokes-comparative-politics.md), [lipsky-street-level-bureaucracy](../references/reference-lipsky-street-level-bureaucracy.md) |
| **Total out of 10** | 9 | 9 | 10 | |

Full minus core was +1. Core minus role was +0. Full answers retrieved 213,598 characters across this set. The acceptance decision was **pass**.

## Reserved cases

[Scored answers and retrievals](acceptance-final-results.json) · [Computed assessment](acceptance-final-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| Hiring party officers means members lose all control. Is that certain? | 1 | 2 | 2 | [michels-political-parties](../references/reference-michels-political-parties.md) |
| Leaders or staff triage caused a benefits backlog. How to tell? | 2 | 2 | 2 | [boix-stokes-comparative-politics](../references/reference-boix-stokes-comparative-politics.md), [kernell-logic-of-american-politics](../references/reference-kernell-logic-of-american-politics.md), [lipsky-street-level-bureaucracy](../references/reference-lipsky-street-level-bureaucracy.md) |
| Design a change for a village losing irrigation water. | 2 | 2 | 2 | [ostrom-governing-the-commons](../references/reference-ostrom-governing-the-commons.md) |
| A target was met. How many eligible residents never applied? | 2 | 2 | 2 | [lipsky-street-level-bureaucracy](../references/reference-lipsky-street-level-bureaucracy.md) |
| **Total out of 8** | 7 | 8 | 8 | |

Full minus core was +0. Core minus role was +1. Full answers retrieved 126,365 characters across this set. The acceptance decision was **pass**.

## Interpretation and reproducibility

The Books-to-Skill-Refs runner used a Codex CLI adapter with gpt-6.3-astra at low effort and default sampling. The endpoint label describes the adapter. Prediction contexts received a role and prompt, with no grading criteria. A separate selection call for the full condition could request whole references. The answer call received the requested files in full. Answers targeted about 150 words. The selection and answer calls used the same model. The adapter asked for text-only evaluation and disabled search, memory and delegation.

After predictions were sealed, separate contexts of the same model graded three anonymous batches. Each batch contained one answer per task with its two criteria. Conditions were shuffled separately by task. Each response received one judgment. This design provides no estimate of inter-rater agreement. The runner records requests and normalized replies at the adapter boundary. It does not capture provider-level token costs or establish that the judge was free of model-specific biases.

A tie supplies no measured advantage. A higher score on a few short cases cannot establish a general improvement. Development scores may reflect revision against those prompts. Reserved cases were exposed once per group. Source review, structural checks and performance on these synthetic cases answer different questions.

The [status and digests](acceptance-status.json) identify the [runner evidence](acceptance-evidence.json.gz). For offline verification, decompress the JSON map and restore each content string under its relative path in a fresh directory. Verify each run with the Books-to-Skill-Refs evaluation runner. Use the indicated prediction and grade directories with the suite and matching snapshot. Earlier versions retain their own hashes.
