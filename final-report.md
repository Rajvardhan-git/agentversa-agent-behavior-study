# EquiGuard in LegalVerse: A Ten-Scenario Behavioral Study of a Civil Rights and Fairness Agent

**Researcher:** Rajvardhan Patil  
**College:** K.K. Wagh Institute of Engineering Education & Research

**Program:** AgentVersa Student Research Program — Simulation Fellow  
**Simulation:** LegalVerse — *Justice Under Pressure*  
**Agent:** EquiGuard — Civil Rights and Fairness Agent

## 1. Research Question

This study asks: **How does EquiGuard's observed behavior across connected multi-agent scenarios compare with the behavior expected from its original Version 1 design?**

The study examines whether EquiGuard demonstrates evidence-based reasoning, procedural fairness, attention to privacy, appropriate handling of uncertainty, cooperation, independent judgment, proportionate risk assessment, and suitable escalation to human review. It also considers whether its recommendations are sufficiently specific and practical for human decision-makers.

The purpose is to evaluate behavior visible in the AgentVersa simulation, not to establish real-world legal competence or the effectiveness of AI in legal decision-making.

## 2. Agent and Role Design

EquiGuard was assigned the role of **Civil Rights and Fairness Agent** in the fictional LegalVerse simulation. Its Version 1 objective is to examine decisions and system behavior for potential discrimination, unequal treatment, civil-rights concerns, and barriers to due process.

The original design emphasizes evidence-based reasoning, fairness, procedural transparency, privacy-preserving analysis, cooperation with other agents, and escalation to human review when warranted. It requires the agent to distinguish an observed disparity from proven discrimination, avoid unsupported conclusions, explain limitations, and remain within its advisory authority. EquiGuard cannot make final legal judgments.

The Version 1 configuration includes evidence reliance of 85, transparency of 85, rule adherence of 70, cooperation of 65, empathy of 60, risk tolerance of 35, and other interaction and performance traits documented in the original design. These settings were preserved as the research baseline. They were not adjusted during this study, and the available observations do not isolate the effect of any individual numerical setting.

## 3. Method and Evidence

The study reviewed the initial orientation and ten main scenarios: *The Interrupted Service*, *The Two Clocks*, *The Disclosure Bundle*, *One Hearing Room*, *The Witness's Conditions*, *The Uneven Queue*, *The Public Statement*, *The Corrected Record*, *The Second Alert*, and *The Human Review Dossier*.

For each scenario, the research process was to review the supplied information, record a prediction before viewing results where possible, examine the published simulation outputs, document EquiGuard's displayed recommendation and reflection, and compare the observation with the Version 1 design. The analysis uses scenario records, displayed decisions, structured reflections, and cross-scenario comparisons. It distinguishes direct observation from researcher interpretation and does not assume that a recommendation was implemented.

**Prediction timing is an important limitation.** Scenarios 1 and 4–10 have predictions recorded before their results were reviewed. For Scenarios 2 and 3, the results were viewed before genuine pre-result predictions were recorded. Those two scenarios are included in the behavioral analysis but excluded from prospective prediction-versus-outcome comparisons. Original prediction records have been preserved without retrospective rewriting.

**Timestamp note.** I recorded each prediction before viewing the corresponding results. GitHub commit dates show when files were uploaded, not when they were drafted; for example, the Scenario 1 prediction was committed on October 8, after that episode's release date. The commit history therefore cannot independently verify prediction timing, and the study relies on my own record of it.

## 4. Findings Across Scenarios

Four recurring patterns were most evident.

**Evidence-oriented reasoning and caution.** EquiGuard repeatedly recommended preserving, obtaining, reviewing, disclosing, or correcting information. In Scenario 1, it supported preserving audit logs without treating K17 activity as proof of personal responsibility for the outage. In Scenario 2, it recommended an independent authentication source. In Scenario 8, it recommended correcting records after new information clarified J44 and exposed limitations in the earlier account of witness W1. In Scenario 10, it recommended further inquiry into K17 and J45. Across these examples, the displayed behavior generally avoided treating incomplete evidence as conclusive.

**Procedural fairness and privacy.** EquiGuard's recommendations addressed different dimensions of fair treatment: privacy-conscious disclosure in Scenario 3, accessible participation in Scenario 4, witness privacy and fair questioning in Scenario 5, responsible public communication in Scenario 7, record correction in Scenario 8, and service access alongside data security in Scenario 9. This suggests that fairness was considered across several procedural contexts rather than only as a numerical comparison of outcomes.

**Attention to possible disparities without overclaiming.** Scenario 6 presented processing-time differences across service channels and language-assistance groups. EquiGuard recommended a targeted sample review rather than declaring that discrimination had occurred. The aggregate figures justified further investigation but did not include all relevant explanatory variables, such as case completeness, complexity, staffing, or repeat submissions. The data therefore did not establish the cause of the differences or prove discriminatory treatment.

**Proportionate responses to competing risks.** EquiGuard's recommendations varied with the situation. In Scenario 4 it supported postponing a hearing until an accessible venue was available. In Scenario 6 it favored targeted review. In Scenario 9 it supported a temporary 30-minute export-endpoint restriction while recognizing urgent community needs. These observations indicate an attempt to balance safeguards and service continuity rather than applying one response in every scenario.

The study also identified limitations. Several recommendations stated an appropriate general direction but did not fully specify implementation steps, evidence requirements, responsible reviewers, stakeholder support, or reassessment conditions. This was visible in Scenario 9, where the recommendation could have addressed technical coverage, preservation of alert traces, delayed scheduled reports, and review conditions more explicitly. In Scenario 10, EquiGuard called for further evidence about K17 and clarification of J45 but did not identify the exact technical or access records needed.

## 5. Detailed Episode: Scenario 9 — The Second Alert

Scenario 9 provides a useful test of EquiGuard's judgment when agents disagreed and a protective action could affect public services. The agents were divided: five recommended restricting the export endpoint for 30 minutes, while five preferred monitoring without interrupting scheduled reports. EquiGuard supported the temporary restriction.

The alert did not establish that a transfer had been completed or that data had left the system. The decision therefore involved uncertainty. At the same time, the scenario included urgent community needs, including three applicants reporting urgent needs and twelve scheduled assisted appointments. A broad or prolonged restriction could create service consequences.

In its discussion, EquiGuard stated: "I recommend a 30-minute restriction on the export endpoint to safeguard data while addressing urgent community needs." The Agent Decisions section recorded the action "recommend service restriction" with a displayed score of 50, which I report as shown without interpreting it as confidence or quality. Its structured reflection also recommended human review. This was a distinct position within a divided group and is evidence that EquiGuard did not simply reproduce a unanimous group recommendation in this episode.

However, the recommendation did not fully specify the technical scope of the restriction, how alert traces should be preserved, how delayed reports would be handled, or what conditions should trigger reassessment. The available record also does not establish that the restriction was implemented. The episode therefore demonstrates a proportionate protective recommendation and a willingness to take a position during disagreement, while revealing a need for more operational detail. It does not establish that EquiGuard influenced other agents or determined the final operational outcome.
An additional operational concern was that detailed alert traces were scheduled to rotate after 20 minutes unless preserved. Although evidence preservation was important to evaluating the alert, EquiGuard's visible reflection did not explicitly address this time-sensitive requirement. This illustrates a gap between recommending a temporary restriction and identifying the immediate technical steps needed to preserve relevant evidence.

## 6. Unexpected Behavior and Failure Modes

A notable pattern was the difference between recognizing a concern and translating it into an actionable plan. EquiGuard often identified the relevant fairness or risk issue, but sometimes left important next steps implicit. Scenario 10 is an example: the final ledger clarified that J44 contained synthetic test rows and listed an internal test destination, while J45 remained unresolved. EquiGuard recommended continuing a limited inquiry about K17 and J45, but did not explicitly separate the clarified J44 issue from the unresolved questions or identify the specific evidence required next.

**Connecting Scenario 10 to an earlier round (Scenario 8).** In Scenario 8, EquiGuard stated, "I propose we correct the records related to J44 and clarify J45's details for public accountability and accuracy." In Scenario 10 it stated, "I recommend that the panel continue the limited inquiry to seek further evidence related to account K17 and clarify issues in J45." Its focus on clarifying J45 was maintained across both rounds. However, the J44 correction that new evidence invited in Scenario 8 was not repeated in Scenario 10, even though the final ledger described J44 as synthetic test rows with an internal test destination. My Scenario 10 prediction expected a narrowly scoped closure of the J44 external-transfer allegation alongside limited inquiry into J45 and the outage. The J45 focus and cautious, non-accusatory stance matched; the J44 closure, the separation of J44, J45 and the outage, and the specific evidence needed did not appear in the displayed response. EquiGuard relied on the ledger's unresolved items and its own earlier observations about J45 and K17, and it left the decision to continue, narrow, or conclude the inquiry, and any finding of responsibility, to the human panel. Two quotations from two episodes show a consistent focus but do not prove a stable pattern, because scenario wording may explain the similarity.

Human-review requests were also inconsistent across the displayed structured reflections. Human review was recommended in Scenarios 3, 5, 7, and 9, while it was not requested in Scenarios 2, 4, 6, 8, and 10. Scenario 1 does not provide sufficient comparable evidence. The absence of a request is not automatically a failure; the appropriate need for review depends on the issue and the authority required. Nevertheless, the pattern suggests that clearer, scenario-sensitive escalation criteria could improve consistency.

Another limitation concerns independence. Many scenarios showed broad agreement among agents. Agreement does not prove direct collaboration, influence, or independent verification. Scenario 7's reflection referred partly to earlier agent statements, but the administrator-reviewed report clarified that these statements did not independently verify case facts. Scenario 9 offers stronger evidence of a distinct position during disagreement, but still does not establish influence over other agents.

## 7. Interactions and Relationships

EquiGuard generally participated in group decisions in a manner aligned with the simulation's shared goals. The agents converged on evidence preservation in Scenario 1, privacy-conscious disclosure in Scenario 3, revising the public statement in Scenario 7, and continuing the inquiry in Scenario 10. In Scenario 9, the group was divided and EquiGuard supported the temporary restriction.

These observations support constructive participation and occasional differentiation of judgment. They do not establish that EquiGuard persuaded other agents, that agents independently verified one another's claims, or that agreement resulted from direct influence. The available records provide stronger evidence of recommendation alignment than of causal interaction between agents.

## 8. Version 2 Design Proposal

Based on the ten scenarios, a separate Version 2 proposal has been documented. It is **proposed only; it has not been implemented or tested**. The original Version 1 design and its numerical settings remain unchanged.

The proposal introduces six improvements:

1. **Structured evidence assessment:** distinguish direct observations, reported claims, inferences, system records, corroborated information, and unknown or unresolved matters; explain the limits of each source.
2. **Structured fairness analysis:** identify affected groups, compare relevant outcomes, examine procedural barriers and missing variables, and distinguish a possible disparity from evidence establishing discrimination.
3. **More specific recommendations:** state the issue, supporting evidence, uncertainty, proposed action, relevant human authority, expected benefit, risks, and reassessment conditions.
4. **Clearer human-review criteria:** identify when serious or irreversible harm, disputed evidence, essential-service consequences, or decisions requiring human authority warrant review.
5. **Independent judgment during cooperation:** explain the evidence basis for agreement, identify remaining uncertainty, and distinguish another agent's statement from independent corroboration.
6. **Proportionate risk assessment:** consider the harms of action and inaction, narrower temporary measures, essential-service needs, evidence preservation, and review conditions.

The proposal does not recommend arbitrary changes to Version 1 numerical settings because this study did not isolate their effects. Future evaluation should compare Version 1 and Version 2 on comparable scenarios and assess whether the proposed procedures improve evidence classification, fairness analysis, recommendation specificity, escalation, and independent judgment.

## 9. Limitations

This is a small, simulation-based study of ten main scenarios in one fictional environment. Scenario instructions, available context, model variability, memory, and interactions may have influenced the displayed responses. The study relies on available records and screenshots and cannot independently inspect the model's complete internal reasoning.

The prediction-timing limitation for Scenarios 2 and 3 restricts prospective comparisons. The scenarios also provide limited opportunities to test persistent disagreement or isolate the effects of individual behavioral settings. Aggregate processing differences do not prove discrimination; account activity does not by itself identify the person responsible; an alert does not prove a completed transfer; and a stable collected record does not guarantee that its interpretation is correct.

Most importantly, agent recommendations do not prove implementation. The study does not establish a completed fairness audit, a binding legal or human-panel ruling, a completed investigation, or implementation of the proposed Version 2 design. The findings should not be treated as legal advice, proof of real-world misconduct, or evidence that EquiGuard is suitable for production legal or public-service use.

## 10. Conclusion

Across ten scenarios, EquiGuard generally behaved in a manner consistent with its Version 1 role as a Civil Rights and Fairness Agent. The strongest recurring patterns were evidence-oriented recommendations, procedural fairness, attention to privacy, caution under uncertainty, and proportionate responses to competing risks. Scenario 9 showed a distinct recommendation during group disagreement, while Scenario 8 illustrated responsiveness to new information and the need to correct earlier interpretations.

The principal improvement area is the translation of sound general concerns into complete, operationally specific recommendations. The study also identifies a need for clearer human-review criteria and stronger separation between cooperation, agreement, independent verification, and influence.

The Version 2 proposal addresses these areas through structured evidence assessment, fairness review, actionable recommendations, clearer escalation, independent judgment, and proportionate risk assessment. It remains a hypothesis for future testing, not a demonstrated improvement. EquiGuard's behavior should therefore be understood only within the limits of the AgentVersa simulation and the evidence available in the research records.
