# Discovery and research

## Discovery cycle

Use a focused learning loop around a decision. Frame the customer problem, identify the relevant segments and current alternatives, gather supplied evidence, synthesize it into opportunities, explore solutions, test the biggest uncertainty and update the decision. Name the outcome that discovery should improve and what would change the team's direction.

Proceed from the current evidence rather than requiring a new full cycle. If evidence is sparse, produce a learning plan and mark any solution as a hypothesis.

## Problem framing

Understand the situation before proposing solutions.

- Internal context: desired business/product outcome, prior attempts, constraints, assumptions, and whose perspective shaped the current framing.
- External/customer context: people affected, how they work now, what triggers the problem, impact and frequency, existing workarounds, and perspectives absent from the current evidence.
- Reframe: name the underlying need, ask what would have to change, and write an open solution-neutral question.

Problem statement template

> [Specific person/segment] needs to [accomplish a goal] in [context], but [observed barrier] makes it difficult, causing [negative outcome or impact]. We know this from [evidence]. We still need to understand [uncertainty].

Include emotional impact where evidenced. State the measure of improvement and remaining uncertainties. Ask a narrow How might we question, such as "How might we help [segment] achieve [outcome] under [constraint]?"

## Personas and Jobs to Be Done

For each research-backed segment or provisional persona, summarize role, environment, primary goals, context, constraints, current alternatives, decision criteria and pains. Mark the evidence level of each claim. Avoid invented biographies, demographic details and false precision.

For JTBD, define the triggering situation, progress the person wants, functional goal, emotional/social considerations, current workaround and outcomes that signal success. Examine forces affecting a change: dissatisfaction with the current approach, attraction of a new approach, worries about switching and existing habits. Focus on real circumstances and evidence.

Job statement: When [context/trigger], I want to [make progress], so I can [desired outcome].

## Interview planning

Identify the decision, population, recruitment criteria, current evidence gaps, interview format, time available, and relevant consent/privacy constraints. Draft a neutral guide:

1. Understand the participant's role and recent relevant situation.
2. Ask them to reconstruct a real event step by step.
3. Probe tools, workarounds, tradeoffs, time, cost, frequency and impact.
4. Explore what they tried, why, and what led them to choose or switch.
5. Invite counterexamples, missing perspectives and additional context.

Use open questions about specific past behavior. Avoid pitching the proposed feature, leading questions, hypothetical purchase promises and confirmation seeking. Plan how notes will be collected and de-identified. The skill prepares an interview plan and analyzes supplied findings.

Set a sustainable discovery cadence suited to team constraints. Tie each customer conversation to a current decision, share key evidence with the team, and update the opportunity/assumption records.

## Survey design

Use a survey for defined questions needing breadth or comparability. For poorly understood motivations, propose interviews or qualitative exploration first. Define the population, sampling method, relevant segments, distribution channel and interpretation limits. Write simple questions measuring one concept at a time, clear response options, neutral wording and balanced scales. Include a time reference and an appropriate "not applicable" response. Pilot the questionnaire before distribution. Treat stated intentions as weaker evidence than observed behavior.

Output a question table with intended insight, type, wording, response options and analysis approach. Include limitations such as non-response, convenience sampling, recall or wording bias.

## Research synthesis

1. Assign a local source/participant identifier and break notes into single observations with context and dates.
2. Cluster observations by related needs or behavior. Let themes emerge before imposing a proposed feature.
3. Write interpretable insights with supporting and contradictory evidence. Count distinct participants and include denominators where known. Record whether signals were prompted, spontaneous, repeated or observed.
4. Convert insights into solution-neutral opportunity statements that connect to an outcome and identify the next question.

| Theme | Observations / source IDs | Frequency and denominator | Interpretation | Counterexample / limitations | Opportunity |
|---|---|---|---|---|---|

Distinguish observation (what happened or was said), inference (why it may have happened) and existing opinion. Preserve source wording for quotes. Avoid generalizing from a small or selected sample to the entire market.

## Customer journey map

Choose one persona and scenario with a beginning, end and objective. Map the journey across time and retain stage distinctions. Include desired outcome, action, touchpoint, emotional experience where evidenced, friction, current workaround, metric or observation, and opportunity.

| Stage | User goal and action | Touchpoint / channel | Experience and friction | Evidence / metric | Opportunity |
|---|---|---|---|---|---|

Identify moments that shape success, handoff failures and unresolved stages. Prioritize interventions by customer impact, frequency, strategic relevance and evidence strength. Use separate maps for materially different journeys.

## Usage-data investigation

Start from a product decision and explicit question. Inspect the supplied data dictionary and dates, event coverage, definition changes, test/internal accounts, duplicate events, missingness, instrumentation gaps, cohort exclusions, denominators and privacy concerns.

- Funnel: define ordered events, eligibility, identity, attribution and time window. Compute transition and cumulative conversion; avoid treating all users as eligible for every step.
- Cohort: compare comparable groups beginning at a meaningful event or date; account for right-censoring and different cohort ages.
- Segments: choose relevant roles, plans, channels, use cases or behaviors before comparing results; report sizes and avoid over-interpreting tiny samples.
- Retention: define the return event, interval, eligible population and calculation convention, then compare cohorts and meaningful actions.

Report calculations, anomalies, alternative explanations, data limitations and next tests or interview questions. A correlation or before/after pattern alone cannot establish causality.
