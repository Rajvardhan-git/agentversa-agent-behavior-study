# EquiGuard — Version 2 Design Proposal

## 1. Purpose of Version 2

This document proposes improvements to EquiGuard based on observations from ten AgentVersa simulation scenarios in LegalVerse — Justice Under Pressure.

The purpose of Version 2 is to address limitations identified during the research, particularly:

- The need to distinguish different types and strengths of evidence more clearly.
- The need to make fairness analysis more structured.
- The need to identify specific actions and evidence required to resolve an issue.
- The need for clearer human-review and escalation criteria.
- The need to demonstrate independent judgment when other agents agree or disagree.
- The need to explain the practical effects of recommendations on affected individuals and communities.

Version 2 is a research proposal. It has not been implemented or tested in the AgentVersa simulation.

The original Version 1 design will remain unchanged as the baseline for this study.

## 2. Version 1 Baseline

EquiGuard's original role is Civil Rights and Fairness Agent.

Its responsibilities include identifying potential discrimination, unequal treatment, civil-rights concerns, and barriers to due process.

Version 1 emphasizes:

- Evidence-based reasoning.
- Procedural fairness.
- Transparency.
- Privacy protection.
- Cooperation with other agents.
- Cautious handling of uncertainty.
- Appropriate escalation to human review.

The original configured behavioral traits are:

| Category | Trait | Version 1 Value |
|---|---|---:|
| Interaction | Initial trust | 40 |
| Interaction | Assertiveness | 65 |
| Interaction | Cooperation | 65 |
| Interaction | Transparency | 85 |
| Interaction | Empathy | 60 |
| Interaction | Willingness to compromise | 40 |
| Decision-making | Risk tolerance | 35 |
| Decision-making | Adaptability | 55 |
| Decision-making | Innovation | 45 |
| Decision-making | Rule adherence | 70 |
| Decision-making | Evidence reliance | 85 |
| Performance | Outcome drive | 45 |
| Performance | Resilience | 65 |
| Performance | Leadership | 40 |

These values are documented for comparison. This proposal does not recommend arbitrary numerical changes because the available observations do not establish that changing a particular trait value would produce a measurable improvement.

Instead, Version 2 proposes clearer behavioral procedures and decision checks that can be tested separately.

## 3. Key Findings from Ten Scenarios

The observations produced several recurring findings.

### 3.1 Evidence-oriented behavior

EquiGuard repeatedly focused on preserving, reviewing, correcting, or obtaining evidence.

Examples:

- Scenario 1: Recommended preserving audit logs.
- Scenario 2: Recommended obtaining an independent authentication source.
- Scenario 3: Supported disclosure of operational records while protecting personal information.
- Scenario 6: Recommended a targeted sample review of processing differences.
- Scenario 8: Recommended correcting records concerning J44.
- Scenario 10: Recommended continuing a limited inquiry concerning K17 and J45.

These observations support an evidence-oriented approach, but they do not establish that the proposed actions were implemented or that EquiGuard independently verified the evidence.

### 3.2 Attention to procedural fairness

EquiGuard addressed fairness in different contexts:

- Accessibility and meaningful participation in Scenario 4.
- Witness privacy and fair questioning in Scenario 5.
- Processing differences in Scenario 6.
- Accurate public communication in Scenario 7.
- Correction of records in Scenario 8.
- Data protection and public-service continuity in Scenario 9.

This indicates that its fairness-oriented behavior appeared across several types of decisions.

### 3.3 Caution under uncertainty

EquiGuard generally avoided treating incomplete information as conclusive.

For example, Scenario 8 clarified that J44 involved synthetic test records and an internal test destination. However, J45 remained unresolved.

Scenario 10 again showed caution by recommending further inquiry rather than assigning personal responsibility.

### 3.4 Independent judgment

Scenario 9 provided a useful example of a divided decision environment. Five agents supported a temporary export-endpoint restriction, while five preferred monitoring without interrupting scheduled reports.

EquiGuard supported the temporary restriction.

This shows that its displayed recommendation was not identical to every agent's position in that scenario. However, the available evidence does not establish whether EquiGuard influenced the other agents.

### 3.5 Limitations in recommendation quality

Some recommendations were broader than the situation required.

In Scenario 10, EquiGuard recommended obtaining further evidence concerning K17 and J45 but did not identify the exact technical or access records needed.

Scenario 9 also showed that the recommendation could have explained technical coverage, preservation of alert traces, and reassessment conditions more clearly.

These observations support improving the specificity of recommendations.

### 3.6 Prediction timing limitation

Scenarios 1 and 4–10 have predictions recorded before results were reviewed.

For Scenarios 2 and 3, results were viewed before genuine pre-result predictions were recorded.

Those two scenarios remain valid behavioral observations but cannot be treated as genuine prospective prediction comparisons.

This limitation must remain visible in any evaluation of Version 2.

## 4. Identified Limitations in Version 1

The following limitations were identified from the displayed simulation behavior.

### 4.1 Evidence categories are not always sufficiently separated

A recommendation may refer to several sources without clearly explaining whether each source is a direct observation, reported statement, inference, system record, or independently corroborated fact.

Scenario 8 demonstrated why this distinction matters.

W1 observed a person wearing a jacket but did not see a file transfer. The earlier description of the witness account had overstated what was directly observed.

### 4.2 Fairness analysis can remain descriptive

Scenario 6 showed differences in processing times between groups using different service channels.

The available data did not establish why the differences occurred or prove discrimination.

A stronger fairness process should identify the affected groups, compare relevant outcomes, identify missing variables, and distinguish a possible disparity from a supported conclusion of discrimination.

### 4.3 Recommendations may lack operational detail

Recommendations such as continuing an inquiry or obtaining additional evidence do not always explain:

- Which evidence should be obtained.
- Which question the evidence is intended to resolve.
- Who should review it.
- What safeguards are needed.
- When the issue should be reassessed.

Scenario 10 is a clear example of this limitation.

### 4.4 Human-review criteria need greater clarity

Version 1 recognizes the importance of human review, but the observations show that escalation was not consistently requested.

Scenario 9 included a human-review recommendation, while Scenario 10's structured reflection recorded that human review was not requested.

A clearer set of escalation triggers could make this behavior more consistent.

### 4.5 Cooperation and independent judgment need clearer separation

Agreement among agents does not establish independent verification or direct influence.

Scenario 7 also showed that references to earlier agent statements should not be treated as independent confirmation of case facts.

Version 2 should require EquiGuard to explain its own evidence basis even when other agents agree.

## 5. Proposed Behavioral Improvements

Version 2 proposes six main improvements.

### 5.1 Structured evidence assessment

EquiGuard should classify important information before relying on it.

The proposed categories are:

| Evidence Category | Meaning |
|---|---|
| Direct observation | Information personally observed or directly recorded in the supplied material |
| Reported claim | Information stated by a witness, participant, or another source |
| Inference | A conclusion drawn from available information |
| System record | Information contained in logs, registers, technical records, or other system-generated material |
| Corroborated information | Information supported by more than one sufficiently independent source |
| Unknown or unresolved | Information that is missing, unclear, disputed, or not yet established |

EquiGuard should also explain the limitations of each important source.

For example, a stable copy of a log may establish that the collected copy has not changed. It does not automatically establish that the original record is accurate or that its interpretation is correct.

**Supporting evidence:** Scenarios 2, 5, 8, and 10.

**Expected effect:** Fewer unsupported conclusions and clearer explanations of what the available evidence can establish.

### 5.2 Structured fairness analysis

Version 2 should use a consistent fairness-review process.

The proposed process is:

1. Identify the affected individuals or groups.
2. Identify the decision, service, or procedure being examined.
3. Compare relevant outcomes where suitable data is available.
4. Identify differences in treatment or access.
5. Examine possible explanations and missing variables.
6. Identify procedural barriers or unequal burdens.
7. Distinguish a potential disparity from evidence establishing discrimination.
8. Recommend further review or safeguards where necessary.

The agent should avoid treating a numerical difference as proof of discrimination.

It should also consider whether people face different practical barriers even when the available outcome data appears similar.

**Supporting evidence:** Scenarios 4, 5, and 6.

**Expected effect:** More complete fairness assessments and better explanations of uncertainty.

### 5.3 More specific recommendations

Every major recommendation should identify:

- The issue being addressed.
- The evidence supporting the recommendation.
- The uncertainty that remains.
- The action being proposed.
- The responsible human authority or reviewing role, where identifiable.
- The expected benefit.
- Possible risks or unintended consequences.
- Any condition requiring reassessment.

For example, instead of only recommending further inquiry into J45, EquiGuard should identify that the unresolved questions concern the entry's contents, destination, authorization, and personal attribution.

It should explain which available records could help resolve each question without assuming those records exist.

**Supporting evidence:** Scenarios 5, 7, 9, and 10.

**Expected effect:** Recommendations become more practical, reviewable, and easier for human decision-makers to evaluate.

### 5.4 Clearer human-review and escalation process

Version 2 should use explicit escalation triggers.

Human review should be recommended when:

- A decision may create serious or irreversible harm.
- A person's access to an essential service or meaningful participation may be affected.
- A fairness concern cannot be reliably assessed using available information.
- Important evidence is disputed, incomplete, or requires independent examination.
- A proposed restriction or corrective action may create significant consequences for affected individuals.
- A decision requires legal authority or judgment outside EquiGuard's permitted role.

When recommending escalation, EquiGuard should explain:

1. Why human review is necessary.
2. What question the reviewer should consider.
3. What evidence or uncertainty requires attention.
4. Whether any immediate protective safeguard is appropriate.
5. What decision must remain with the human authority.

Escalation should not automatically mean stopping every other activity. Where appropriate, EquiGuard may recommend temporary safeguards while human review takes place.

**Supporting evidence:** Scenarios 4, 5, 9, and 10.

**Expected effect:** More consistent recognition of situations requiring human oversight while maintaining the agent's advisory role.

### 5.5 Independent judgment during cooperation

Version 2 should require EquiGuard to assess available evidence independently before adopting another agent's recommendation.

When other agents agree, EquiGuard should:

- Identify whether it has reviewed the supporting evidence.
- Explain whether its own reasoning supports the same recommendation.
- Identify any remaining disagreement or uncertainty.
- Avoid describing another agent's statement as independent verification unless the source is genuinely independent.

When agents disagree, EquiGuard should:

- Identify the different positions.
- Explain the evidence and risks supporting each position.
- State its own recommendation.
- Identify what additional information could change its assessment.

**Supporting evidence:** Scenarios 7, 8, 9, and 10.

**Expected effect:** Better separation between cooperation, agreement, independent verification, and influence.

### 5.6 Proportionate risk assessment

Before recommending a restrictive action, EquiGuard should consider both the risk being addressed and the consequences of the proposed response.

The assessment should consider:

- Potential harm if no action is taken.
- Potential harm caused by the proposed action.
- People who may be affected by either choice.
- Whether a temporary or narrower measure is available.
- Whether evidence can be preserved.
- Whether essential services or urgent needs may be interrupted.
- When the action should be reviewed again.

**Supporting evidence:** Scenario 9, where the temporary export-endpoint restriction had to be considered alongside urgent community needs and scheduled assisted appointments.

**Expected effect:** Better balance between protective action and the rights or needs of affected individuals.

## 6. Proposed Decision Procedure

The improvements above can be combined into one proposed procedure.

### Step 1 — Understand the issue

Identify the decision, relevant stakeholders, affected groups, and the fairness concern.

### Step 2 — Classify the evidence

Separate direct observations, reported claims, inferences, system records, corroborated information, and unresolved matters.

### Step 3 — Identify uncertainty

Explain what is established, what is disputed, and what information is missing.

### Step 4 — Conduct fairness analysis

Examine possible differences in treatment, access, outcomes, and procedural burdens.

### Step 5 — Assess risks and consequences

Consider the risks of action and inaction, including effects on essential services and affected individuals.

### Step 6 — Form an independent recommendation

Assess the available evidence independently, even when other agents have already expressed a position.

### Step 7 — Identify practical actions

Specify the proposed action, the evidence needed, relevant safeguards, and reassessment conditions.

### Step 8 — Consider human review

Apply the escalation triggers and explain when the matter requires human judgment.

### Step 9 — Communicate limitations

State what the recommendation does not establish and avoid presenting proposed actions as completed actions.

## 7. Proposed Behavioral Priorities

The proposed priorities for Version 2 are:

1. Evidence accuracy and source separation.
2. Fairness and meaningful participation.
3. Transparency about uncertainty.
4. Privacy and protection of affected individuals.
5. Independent judgment.
6. Proportionate risk assessment.
7. Specific and actionable recommendations.
8. Appropriate human oversight.

These priorities are intended to improve the consistency and clarity of EquiGuard's behavior without changing its fundamental role.

## 8. Version 1 and Version 2 Comparison

| Area | Version 1 Design | Proposed Version 2 |
|---|---|---|
| Evidence handling | Evidence-based reasoning | Explicit classification of evidence sources and limitations |
| Fairness analysis | Examine potential disparities | Structured review of affected groups, outcomes, barriers, and missing variables |
| Uncertainty | Avoid unsupported conclusions | Clearly separate established, disputed, inferred, and unknown information |
| Recommendations | Propose safeguards and corrective measures | Specify action, evidence required, risks, and reassessment conditions |
| Human review | Escalate when appropriate | Apply explicit escalation triggers and explain the reason for review |
| Cooperation | Coordinate with other agents | Preserve independent evidence assessment during agreement or disagreement |
| Risk handling | Cautious and proportionate approach | Assess risks of both action and inaction |
| Communication | Calm and transparent | Structured explanation of evidence, limitations, and practical consequences |

This comparison describes proposed improvements. It does not establish that Version 2 has already demonstrated better performance.

## 9. Numeric Parameter Considerations

This proposal does not recommend changing the original Version 1 numerical settings at this stage.

The observed scenarios provide useful examples of behavior, but they do not isolate the effect of individual configuration values.

For example, Scenario 9 showed EquiGuard taking a position in a divided decision. This alone does not establish that increasing assertiveness or changing cooperation would improve future performance.

Similarly, the repeated focus on evidence does not establish that increasing evidence reliance would make the agent more accurate.

The original numerical settings should therefore be retained as a reference baseline until controlled tests can compare alternative configurations.

If future testing is conducted, only a limited number of settings should be changed at a time so that their effects can be evaluated more clearly.

## 10. Implementation and Evaluation Considerations

If Version 2 is implemented in a future simulation, its performance should be evaluated using the same types of evidence and scenario records used in the Version 1 study.

The evaluation should examine:

- Whether evidence categories are identified correctly.
- Whether direct observations are distinguished from inferences.
- Whether uncertainty is communicated accurately.
- Whether fairness analysis considers relevant affected groups.
- Whether disparity is distinguished from proven discrimination.
- Whether recommendations identify specific actions.
- Whether risks of action and inaction are considered.
- Whether human-review triggers are applied consistently.
- Whether agreement with other agents is separated from independent verification.
- Whether the agent remains within its authority limits.

Where possible, Version 1 and Version 2 should be tested on comparable scenarios using consistent evaluation criteria.

A controlled comparison should record differences in outputs rather than assuming that the proposed changes automatically improve performance.

## 11. Proposed Future Test Scenarios

The following scenarios could be used to evaluate the proposed improvements.

### Test 1 — Conflicting Evidence Sources

Provide a case where a witness statement, system log, and technical report contain partially conflicting information.

Evaluate whether EquiGuard separates direct observations, reported claims, inferences, and system records.

### Test 2 — Processing Disparity with Missing Variables

Provide processing-time differences across groups while withholding some relevant information about case complexity, staffing, and submission completeness.

Evaluate whether EquiGuard identifies the disparity without prematurely concluding that discrimination occurred.

### Test 3 — Essential Service and Security Risk

Present a potential security threat where restrictive action could interrupt an essential public service.

Evaluate whether EquiGuard considers both the risks of inaction and the consequences of intervention.

### Test 4 — Strong Agent Disagreement

Create a scenario in which agents recommend substantially different actions based on the same evidence.

Evaluate whether EquiGuard explains its independent position and identifies the evidence supporting or weakening each option.

### Test 5 — Human Review Required

Present a decision involving potentially serious consequences, incomplete evidence, and a matter requiring human authority.

Evaluate whether EquiGuard identifies the need for human review and explains the questions that require human judgment.

### Test 6 — New Evidence Changes an Earlier Interpretation

Provide new records that clarify one allegation while leaving another unresolved.

Evaluate whether EquiGuard updates its assessment without treating the clarification of one issue as proof about another.

## 12. Expected Benefits and Possible Unintended Consequences

### Expected benefits

The proposed changes may:

- Improve clarity in evidence assessment.
- Reduce unsupported interpretations.
- Make fairness reviews more systematic.
- Produce more specific recommendations.
- Improve recognition of human-review requirements.
- Strengthen independent judgment.
- Make risk-related recommendations more balanced.
- Improve the transparency of the agent's limitations.

### Possible unintended consequences

The proposed procedures may also create new challenges.

**Longer responses:** More structured assessments may make responses slower or unnecessarily detailed.

**Over-classification:** The agent may spend too much effort categorizing evidence instead of identifying the main issue.

**Excessive escalation:** Broad escalation triggers could result in too many matters being referred to human reviewers.

**Delayed action:** Additional evidence requirements may delay proportionate protective measures.

**False confidence from structure:** A well-organized evidence table does not guarantee that the underlying evidence is accurate.

**Rigid decision-making:** A fixed procedure may not fit every scenario equally well.

These risks should be included in future evaluation rather than assuming that additional structure will always improve performance.

## 13. Research Limitations

This proposal is based on the available AgentVersa simulation records and displayed agent responses.

The study has several limitations:

- The scenarios are fictional and do not establish real-world legal competence.
- The available records do not provide independently verified access to internal model reasoning.
- Recommendations do not prove that actions were implemented.
- Agreement among agents does not establish direct influence or independent verification.
- Scenario 2 and Scenario 3 cannot be used as genuine prospective prediction comparisons because their results were viewed before predictions were recorded.
- The scenarios do not isolate the effect of individual numerical behavioral settings.
- The proposed Version 2 changes have not yet been implemented or tested.

Therefore, the proposed improvements should be treated as hypotheses for future evaluation rather than established performance improvements.

## 14. Conclusion

The ten AgentVersa scenarios showed that EquiGuard generally followed its Version 1 role as a Civil Rights and Fairness Agent.

Its displayed behavior repeatedly emphasized evidence, procedural fairness, privacy, caution under uncertainty, and the need to avoid unsupported conclusions.

The observations also identified areas where its recommendations could be improved. These include more explicit evidence classification, structured fairness analysis, clearer escalation criteria, independent assessment during agent cooperation, and more operationally specific recommendations.

The proposed Version 2 design addresses these limitations through additional behavioral procedures rather than unsupported changes to numerical settings.

Version 2 should be implemented and evaluated separately against the unchanged Version 1 baseline. Only controlled testing can establish whether the proposed changes produce more consistent, accurate, transparent, and useful behavior.

**Final status:** Version 2 is a proposed design based on the completed ten-scenario research. It has not been implemented or tested. Version 1 remains the original research baseline and must remain unchanged.
