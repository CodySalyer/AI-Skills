# Planning and delivery

## Product requirements document (PRD)

Use the smallest document that enables engineering, design and stakeholders to understand the problem, propose the implementation and evaluate success. For significant initiatives, include:

| Section | Content |
|---|---|
| Summary and decision | Initiative, outcome, scope and current status |
| Problem and evidence | Affected users, existing journey, impact, source evidence, constraints |
| Target users and strategy | Segments, jobs, product objective and rationale |
| Proposed approach | Experience, key scenarios, options considered and key tradeoffs |
| Requirements | Prioritized functional behaviors, quality/security/privacy/accessibility, edge cases, acceptance |
| Success measures | Baseline, target, timeframe, metric definition, guardrails and owner |
| Exclusions | Deferred requirements and boundaries |
| Dependencies and risks | Assumptions, integrations, migration, operational constraints, mitigations |
| Delivery and learning | Sequenced increments, experiment/rollout plan, rollback criteria, review checkpoints |
| Questions and decisions | Open items, proposed owners, approval and revision status |

Tie requirements to user needs and measurable outcomes. Make ambiguous or conflicting source documents visible. Leave technical choices open where engineering judgment is needed; capture necessary implementation constraints from the actual workspace.

## Working-backwards narrative and storyboard

For concept alignment, draft a hypothetical future press release (customer-facing headline, problem, value, how it works, supporting proof still needed, and call to action), optionally with customer and internal FAQs. Keep fictional quotes and future claims explicitly marked as illustrative. Avoid representing a concept as shipped or publishing the document.

Use a storyboard when the proposed value needs to be seen in context. Create 4–6 frames showing the protagonist, situation, trigger, existing difficulty, interaction with the idea, result and changed behavior. Specify caption, action and visual description per frame. Use textual or locally available artifacts.

## User story mapping

Use Jeff Patton's story mapping approach to create a shared understanding of user behavior and meaningful outcomes.

1. Choose segment, persona, the user's goal, start/end and scenario. Clarify whether mapping current experience or a proposed one.
2. Establish a left-to-right backbone of user activities in story order. Break activities into meaningful steps, then tasks and variations. Include exceptions and alternate paths.
3. For each intended outcome, select the smallest coherent set of tasks needed to achieve it. Keep activities and steps in place in the map; slices add, remove or vary tasks in service of the named outcome.
4. Identify a first valuable product increment and subsequent improvements if the map is being used for product delivery. Different scenarios in an everyday/current-state map may need independent slices with different goals; they do not automatically form a release sequence.
5. Check the slice against the person's goal, handoffs, edge cases and measurable result. Name assumptions to test before committing.

Use this table or a local diagram:

| Journey backbone | Activity A / step 1 | Activity B / step 2 | Activity C / step 3 |
|---|---|---|---|
| Current tasks and variants | | | |
| First target outcome | | | |
| Subsequent or alternative outcome | | | |
| Deferred work | | | |

Keep empty cells when a given outcome bypasses a step. A walking skeleton tests technical connectivity of the selected software increment; it is an implementation strategy. Everyday experience maps can stop at the mapped outcomes.

## User stories and acceptance criteria

Write small, user-centered changes in behavior using Mike Cohn's classical form:

> As a [persona], I want [action or capability], so that [benefit].

Include a short title, context, goal, relevant constraints and testable acceptance examples using Given / When / Then. Keep each criterion observable, with specific trigger and result. Include permissions, invalid input, boundaries, error handling and recovery when relevant.

| Scenario | Given | When | Then |
|---|---|---|---|
| Happy path | [precondition] | [action] | [observable result] |
| Exception | [condition] | [action] | [observable safe failure/recovery] |

Check INVEST: independent where practical, negotiable, valuable, estimable, small and testable. Avoid dressing up technical implementation tasks as fake user needs; use an engineering task type for genuinely technical work.

## Epic and story splitting

Prefer thin vertical slices that produce observable value. Check the original epic's outcome and existing acceptance conditions, then identify complexity, variations and dependencies. Find a complete, simpler version and split additional value in priority order. Useful Humanizing Work-inspired patterns include:

- Workflow scenario or one thin end-to-end path
- Operations or actions (such as view, create, update, delete)
- Business rule or permission variants
- Data or input variations
- Simpler interface/entry method
- One complete initial case before additional cases
- Basic behavior before optional complexity or performance enhancement
- Time-boxed discovery spike for blocking uncertainty

Technical dependencies, deployment and system layers can be planned as supporting tasks. For each proposed story, state the user value, acceptance examples, dependencies, scope and remaining uncertainty. Prefer splits that reveal deferrable work or reduce uncertainty; confirm each increment is usable or produces meaningful learning.

## Prioritization

Select the method suited to the decision, evidence, constraints and products involved.

| Method | When to use / calculation |
|---|---|
| Value vs effort | Lightweight sorting of alternatives and quick wins |
| RICE | Reach in specified period × impact rating × confidence fraction / effort in consistent units |
| ICE | Impact × confidence × ease, using a shared scale and stated convention |
| Weighted scoring | Sum criterion weight × rating, with transparent criteria, scales and effort/risk treatment |
| MoSCoW | Define Must, Should, Could and Won't in a bounded release; justify mandatory items |
| Kano | Categorize customer expectations as basic, performance or delight using available research |
| Opportunity scoring | Use measured importance and satisfaction (state scoring formula) to identify underserved outcomes |
| Cost of delay | Compare economic/customer consequence of waiting; where suitable divide delay cost by duration |
| Impact/story mapping | Sequence work by customer goal, narrative, learning and dependencies |

State candidate pool, outcome, must-have constraints, scales, evidence, scores, confidence, and assumptions. Show the table, ties and rank sensitivity. Flag low-confidence precision, dependencies, team capacity, contractual obligations and strategic exceptions. A score informs a choice that needs context and an owner.

## Roadmap

Choose an audience and horizon. Use an outcome-based Now / Next / Later view for uncertain work, and time-bound commitments where dates and capacity are actually known.

| Horizon | Product outcome | Initiative / epics | Evidence and measure | Dependency / risk | Confidence / owner |
|---|---|---|---|---|---|

Link each initiative to strategy and customer outcome. Now contains the current focus and realistic capacity. Next includes likely bets contingent on learning/capacity. Later holds lower-confidence possibilities or consciously deferred work. Mark promises, dates and delivery estimates accurately. Include review triggers and material exclusions.

If planning a full roadmap, gather strategy and existing commitments, prioritize initiatives, define epic hypotheses, align decisions with contributors and approvers, check dependencies/capacity, sequence work, and establish a review cadence. Translate story-map outcomes into sensible initiatives at roadmap granularity.

## Backlog refinement and sprint planning

Refine items with the team: establish outcome, clarify and test acceptance, estimate or split, and surface dependencies or unresolved decisions. Mark items that are sufficiently understood for planning. Revisit scope when estimates or assumptions change.

Sprint planning begins with a coherent sprint goal and real available capacity (team availability, support obligations, carryover and uncertainty). Select items supporting the goal and define the completion standard. Plan dependencies, risks, validation and necessary slack. Present the goal, proposed items, estimates if supplied, capacity, exclusions and contingency. Avoid promising capacity or deadlines for the team.

## Release readiness

Scale review by blast radius, reversibility, complexity and external commitments. Decide the go/hold criteria before release.

| Area | What to review |
|---|---|
| Scope and acceptance | Planned functionality, acceptance evidence, unresolved issues |
| Verification | Critical workflows, regressions, applicable quality/security/privacy/accessibility |
| Deployment and migration | Rollout, dependencies, data changes, compatibility |
| Observability | Baseline, alerts, customer/operational guardrails and owners |
| Recovery | Rollback method, data recovery, fallback, stop triggers |
| Enablement | Support, documentation, training, communications |
| Decision | Outstanding risks, evidence, accountable decision maker and plan |

List actual status, evidence, blockers and proposed mitigation. Conclude with go, conditional go, or hold as a recommendation. A go-live or production change requires separate authorization outside the planning artifact.
