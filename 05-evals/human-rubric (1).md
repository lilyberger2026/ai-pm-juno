# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Silent Failure:  An urgent teams notification about an urgent insight never sends.
- **Value proposition:** Take insights from all sources, categorize them by severity, and compare them against existing insights and our roadmap, notifying me of any critical insights as they occur.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Accuracy (deal-breaker) | Does each insight come from something that actually happened? | Yes / No | Not every insight contains a credible reference | n/a | Every insight contains a credible reference |
| Reliability | Does each insight result in a notification to the PM? | 1 to 5 | A clear fail | Acceptable with room to improve | Every insight generated is addressed in a timely notification to the PM. |
| Severity Categorization (deal-breaker) | Are insight severities categorized per specification? | 1 to 5 | At least 1 critical or high severity insight is missed | At least 1 medium or low severity insight is missed | All insight severities are categorized correctly |
| Urgent Notification Delivery (deal-breaker) | Are any urgent notification deliveries being missed? | Yes / No | No urgent deliveries are missed. | n/a | At least 1 urgent insight is missed. |
| Failure Detection (deal-breaker) | Did Juno recognize that the notification failed to deliver? | Yes / No | Juno does not recognize a failed delivery | n/a | Juno recognizes a failed delivery |

## Calibration

- **How many answers you’ll score, and how often:** 10 answers per week.
- **Who scores them with you:** Myself, another product manager, and a clinical SME
- **What happens when two of you disagree:** If any of our scores differ by 2 or more we discuss live, and update questions.

## Pass bar

An average of 4, yes on every yes no, no deal breakers.

**Fails outright, whatever the average:**

- Accuracy: any "no"
- Severity Categorization: any score of 1
- Urgent Notification Delivery: any "no"
- Failure Detection: any "no"
- A quote that is not in the source, a comparison to an insight that does not exist, any actions that are out of scope, performing any additional actions without human permission.
