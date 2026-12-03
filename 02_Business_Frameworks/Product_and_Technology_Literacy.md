# Product and Technology Literacy
*Choose technology by the customer outcome and operating constraint it improves, not novelty or vendor promises.*

---

## Start with the job

Describe the user, task, current workflow, failure cost, and desired measurable outcome. Observe real work and test a low-cost prototype or manual service before committing to a complex build. Define acceptance criteria: task success, time, error rate, accessibility, reliability, and support burden. Link product decisions to [[Customer_Discovery]] and retention evidence in [[Product_Market_Fit]].

## Evaluate build, buy, or defer

For each option, compare total cost over a realistic horizon: implementation, integration, licenses, compute, monitoring, security, maintenance, training, migration, and exit. Check data ownership/export, interoperability, uptime commitments, vendor solvency, lock-in, and who handles failures. A small prototype can reduce uncertainty; it does not prove production readiness.

## AI-specific due diligence

Use AI only where it improves a defined task against a non-AI baseline. Test representative and difficult cases, including edge cases and adversarial inputs. Measure task quality, error severity, latency, cost per successful outcome, escalation rate, and human review time. Evaluate by subgroup when outcomes affect people; protect personal or confidential data and verify retention/training terms. Keep humans accountable for consequential decisions, provide escalation or fallback, and monitor drift and incidents.

A fluent answer is not evidence of accuracy. Models can hallucinate, encode bias, expose sensitive information, change behavior across versions, or fail silently. Do not put an AI feature in a high-stakes workflow without domain review, appropriate controls, and a credible rollback path. Regulatory and privacy duties vary; obtain qualified advice for the relevant jurisdiction rather than treating this note as legal guidance.

## Decision gates

- **Prototype:** user can complete a narrow task better than the current workaround.
- **Pilot:** measured quality, failure handling, security, and total operating cost meet pre-set thresholds with real users.
- **Deploy:** owner, monitoring, incident response, access controls, and rollback are in place.
- **Scale:** repeated evidence justifies the added complexity; reassess vendor dependence and unit costs.

Stop or redesign if value depends on unverified model output, acceptable quality requires uneconomic review, or the team cannot explain how failures are detected and contained. Track actual cost and delivery impact in [[Unit_Economics]]; use [[Data_Literacy]] to question samples, denominators, and metrics.

## Questions

- What is the simplest non-AI solution that could test the value?
- Which error is most harmful, and who notices it?
- Can we export our data and continue operating if the vendor disappears?


Tags: #business #product #technology #AI #risk-management