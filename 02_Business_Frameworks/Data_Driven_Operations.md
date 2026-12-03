# Data-Driven Operations
*Useful data improves a decision; more dashboards do not automatically improve a business.*

---

## Start with a decision

Before adding a metric, state which decision it should inform, who acts on it, and how often. Choose a small set of measures spanning customer outcomes, quality, flow, economics, and risk. Pair lagging outcomes with leading signals; neither alone is sufficient.

For every metric, document definition, source, owner, refresh frequency, segment, and known limitations. Establish a baseline before setting a target. Avoid ambiguous labels such as “active customer” unless the event and time window are explicit.

## Build a trustworthy measure

Check completeness, consistency, timeliness, and duplicates. Reconcile key financial figures with accounting records; see [[Reading_Financial_Statements]]. Review data access and retention for privacy and security, and collect only what is necessary. Do not infer sensitive traits or expose identifiable information without a legitimate, authorized basis.

Segment results by cohort, product, or channel when it changes the decision, but beware small samples and multiple comparisons. Correlation can flag a question; it does not prove the cause. Combine quantitative signals with customer conversations and frontline observation.

## Turn signal into action

Use a lightweight operating loop:
1. Notice a meaningful deviation from baseline or an expected pattern.
2. Check data quality and context, including seasonality and mix changes.
3. Form a testable explanation and identify alternative explanations.
4. Run a bounded intervention where practical; define a success and guardrail metric.
5. Review results, record what was learned, and adopt, adjust, or stop.

Guardrails might include defect rate, complaint volume, margin, employee workload, or fairness. A metric target can distort behavior if people are rewarded for the number rather than the desired outcome.

## Keep dashboards actionable

Show trend, target or range, and owner; flag exceptions that need action. Retire metrics nobody uses. A dashboard should help teams ask better questions, not conceal uncertainty behind precise-looking numbers.

Connect measurement to [[Execution_Rhythm]], [[Unit_Economics]], and [[Quality_Control]].

Tags: #business #data #operations #measurement