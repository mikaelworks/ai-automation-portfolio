# Lead Scoring & Reporting Specification

## Qualification score (10 points)

| Dimension | Points | Review question |
|---|---:|---|
| Budget fit | 0–3 | Does the stated budget align with the property's likely price range? |
| Property/location fit | 0–3 | Does the enquiry match the agent's available property and target area? |
| Buying intent | 0–3 | Is there a clear request, timeline, or action indicating purchase interest? |
| Information completeness | 0–1 | Are enough details available to make a responsible assessment? |
| **Total** | **0–10** | Use as a prioritization aid, not a conversion prediction. |

## Output fields
Lead ID, score, priority, reasoning, uncertainty, information gaps, recommended action, pre-call brief, assessment timestamp, human override, override reason.

## Suggested reporting metrics
- Leads received by source and date
- High / medium / low priority mix
- Average score and completeness rate
- Time to first response
- Follow-up tasks completed on time
- Appointment rate and qualified-lead conversion rate
- Human override rate and reasons
- AI/API failure, validation, and routing error counts

## Review principles
1. Keep rubric criteria explicit and editable.
2. Never present missing details as known facts.
3. Flag conflicting or low-confidence inputs for human review.
4. Track recommendations separately from actual agent decisions.
5. Use synthetic data in public demos and avoid exposing real client information.

*Portfolio sample specification; metrics are recommendations, not claimed measured outcomes.*
