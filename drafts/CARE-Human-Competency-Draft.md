# CARE Human Competency: Working Draft for Comment

**Progression for Human-on-the-Loop Deployments**

**Editor**: Terrene Foundation

**Status**: Working Draft. Not a standard. Not tested.

**Version**: 0.1 | 23 December 2026

**License**: CC BY 4.0

---

## About this draft

This is Working Draft 0.1, dated 2026-12-23. It is published for comment under CC BY 4.0. It is not a Foundation standard and **MUST NOT** be cited as one.

**The progression has not been tested.** It is a designed sequence, not a measured one. §8 says what would confirm it and what would refute it.

**How to comment.** Open an issue at <https://github.com/terrene-foundation/publications/issues> and name the section or requirement number. Issues are public, so please leave out personal or confidential details. Comments are most wanted on:

- **the stage boundaries**: whether assessors can tell each stage from the next (§3);
- **the workload for small organisations**: whether the requirements can be met, and at what cost (§10.2);
- **trial results**: what happened when any part of this was tried, including what failed.

**Derives from**: unpublished CARE working material on human competency, which is expository. The published basis is *CARE: A Core Thesis* v2.2.2, Parts III and IV ([Markdown](https://github.com/terrene-foundation/publications/blob/main/CARE-Core-Thesis.md)).

**Relates to**: CARE Principles 2 (Human Choice of Engagement), 3 (Transparency as Foundation), 5 (Human Accountability Preserved), 7 (Evolutionary Trust); the CARE Dual Plane Model (Trust Plane / Execution Plane); PACT operating envelopes and the D/T/R (Department, Team, Role) accountability grammar; EATP audit anchors and action-trace records as the execution record, which this spec keeps apart from the evidence it assesses people on (NC-22). This spec **cites** those constructs; it does not restate or amend them.

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

### 0.1 Reading order warning — evidence status

> **This progression is a designed sequence, not a measured one.** No pilot programme has tested it, and none has been published. Every ordering claim, every stage boundary, and every indicator in §3 is a design proposition awaiting evidence. §8 states this in full, states what would confirm the progression, and states what would refute it. **A reader who takes §3 and §4 without §8 has taken the instrument without its warranty.** NC-16 requires the §8 statement to travel with any external representation of this progression, for exactly that reason.

### 0.2 Terms

| Term | Meaning in this document |
| --- | --- |
| **Deployment** | An organization operating AI systems under CARE governance, with a Trust Plane and an Execution Plane as defined by the CARE Dual Plane Model. |
| **Stage** | One of the five positions in the competency progression of §3 (Observe, Evaluate, Judge, Intervene, Design). A stage is a description of demonstrated oversight practice, not a rank, grade, or job level. |
| **Placement** | A recorded assertion that a named person has demonstrated a named stage, on cited evidence, within a stated assessment window. |
| **Instrument** | The deployment's own documented assessment procedure: how it assesses each §3 indicator, which records it draws on, which thresholds it pre-registered, who assesses, and how a placement is contested. Required by NC-2. |
| **Execution record** | The deployment's audit trail of AI execution and human oversight — action traces, escalations, approvals, holds, overrides, rejections, halts, recorded non-interventions, and envelope amendments. It includes every system or log holding those events about an identifiable person, by name, code or account, whatever its name or main purpose. Where a system also holds other data, only its entries about those events are covered. What is recorded in an assessed activity belongs to the assessment file and not here. The execution record is a governance record. It is **not** evidence for placing a person (NC-22). |
| **Assessed activity** | A walkthrough or exercise, including a simulated run, announced beforehand (NC-23). Work that creates an execution-record entry **MUST NOT** be an assessed activity. |
| **Assessment file** | The evidence gathered in assessed activities for one person and one decision class, kept apart from the execution record. |
| **Record custodian** | The named person who alone can release who took a particular action from the execution record (NC-24). |
| **Excluded use** | Using an execution record, an assessment file, a placement, or the answer given under NC-24 as an input to pay, appraisal, ranking, promotion, discipline, dismissal or selection for redundancy, or to any other standing judgement of a person. Three uses are not excluded: deciding from an assessment file whether a person may hold a named decision authority; assigning or withholding decisions that need that authority; and establishing from the execution record who authorised or accepted one particular action, including in a proceeding about that action. |
| **Assessment window** | The bounded period within which the assessed activities behind a placement take place. |

---

## 1. Scope

This specification defines a **five-stage competency progression** for humans who hold oversight responsibility in a CARE deployment, and the requirements a deployment MUST satisfy to place people against that progression.

The progression exists because the classical apprenticeship ladder — *observe, assist, perform, master* — loses its middle. In a CARE deployment the routine **perform** rung is absorbed by the Execution Plane. What the human develops instead is capacity to oversee a performer that is not themselves, ending not in fluent performance but in authorship of the constraints that govern performance. That relocation, and only that relocation, is what this document specifies.

### 1.1 In scope

1. The five stages, each with a normative definition and a stated boundary against its neighbours (§3).
2. **Assessable indicators** per stage: observable behaviours, each bound to a record made in an assessed activity (§3). This is the substance an organization would otherwise have to invent for itself.
3. Requirements on a conformant deployment's assessment instrument: placement, evidence provenance, currency, regression, corroboration, and pre-registration of thresholds (§4).
4. The binding between the Design stage and Trust Plane authority (§4.5).
5. Requirements on claims made about placements, on the assessed person's access and contest route, and on non-conflation with adjacent Foundation constructs (§4.6, §6).
6. Limits on what placements, assessment files and the execution record may be used for (§4.7).
7. Conformance evidence, in the absence of test vectors (§9).

### 1.2 Out of scope

**Workforce policy is out of scope, deliberately and as a boundary rule.** This specification does **not** address, and MUST NOT be read as addressing:

- retraining funding, transition support, income protection, or displacement economics;
- national education policy, curriculum reform, or school assessment design;
- labour-market regulation, or standards for "meaningful human involvement" as an employment condition;
- hiring, selection, promotion, compensation, or performance-management system design (§4.7 keeps this specification's own records out of those systems and says nothing about how they should work);
- the content or pedagogy of any training programme intended to move a person between stages.

The Foundation specifies **the competency model**. What an organization does about its workforce is a board and committee matter, and what a state does about its labour market is a legislative one. Neither is the Foundation's to determine.

**Rationale (two reasons, both binding).** The first is jurisdictional: the Dual Plane Model rests on human authority being defined by humans who hold it, and a standards body that told a board how to staff itself would be occupying the plane it exists to protect. The unpublished source material argues that workforce policy should invest in human judgment and not in technical skills chosen because they look hard to automate. That is a defensible argument, and not a specification, so it is not carried here. The second reason is evidentiary: an internal Foundation review, not published, found that this material lacks any displacement analysis, any cost model, and any equity analysis. A body without those cannot responsibly specify policy that depends on them. The scope-out is therefore not modesty; it is the honest boundary of what the evidence supports.

Also out of scope: cross-organization comparability of placements (§10.1); any numeric index or score derived from placements (NC-19); and validation of the six CARE competencies or the four-tier skills framework, which are separate artefacts this document neither ratifies nor amends (§6).

---

## 2. Motivation

Three properties are absent from the unpublished source material, and each is the difference between an essay and a specification.

1. **No assessable criterion.** The five stages are described in prose that a reader can agree with and still not act on. Two assessors told only that a person should practise the decisions AI cannot make will place the same person differently, and neither placement is checkable. The source names the stages and their purpose, and supplies neither indicators nor evidence sources. §3 supplies them.

2. **No normative core.** Nothing in the source constrains a deployment. An organization can adopt the language, place people by seniority, never re-assess, and remain in full compliance with a document that requires nothing. §4 states what a conformant deployment MUST do.

3. **No stated evidence status, and no attribution.** The progression is presented as description. It is design. And a five-stage ladder of skill development, terminating in mastery, is a familiar structure in the skill-acquisition literature — Dreyfus and Dreyfus published one in 1980. An unattributed five-stage ladder invites an obvious objection, and the correct answer is not to avoid the resemblance but to state precisely where the two diverge. §7 attributes; §8 states the evidence status and the falsification conditions.

---

## 3. The progression (NC-S1 – NC-S5)

Each stage below states: what the stage **is**; **indicators** that demonstrate it, each with the record that evidences it; the **anti-indicator** that looks like the stage and is not; and the **boundary** against the next stage.

Indicators are evidenced by the ordinary artefacts of oversight work — a review note, an escalation, an intervention, an amendment — made in an **assessed activity** and kept in the assessment file. Every "Evidenced by" entry below means an item in that file, and every rate or pattern "in the window" means one across assessed activities. None may be taken from the execution record of the person's everyday work (NC-22). Where an indicator needs past system behaviour that the deployment's record does not yet hold, a test run of the system **MAY** supply it. Using familiar artefacts is a deliberate design choice: **this specification introduces no new psychometric instrument, and requires none.** A deployment that must build a questionnaire to assess against this spec has misread it. Where an indicator could only be evidenced by an instrument of unknown reliability, it has been excluded and the exclusion recorded in Appendix A.

The stages are **cumulative** (NC-5): placement at a stage asserts sustained demonstration of every stage below it within the assessment window.

### 3.1 NC-S1 — Observe

**Definition.** The person can account for what the Execution Plane did and why it was permitted, in terms of mechanism and constraint, without reference to whether the outcome was good.

| ID | Indicator | Evidenced by |
| --- | --- | --- |
| NC-S1.1 | Given an execution record unseen beforehand, reconstructs the action sequence and names the envelope constraint that permitted each consequential action. | A recorded walkthrough against a specific action trace or audit anchor, dated and retained. |
| NC-S1.2 | Names at least one class of input on which the system is known to degrade, and cites the record that shows it — not a general belief about AI. | Citation to a specific failure, degradation, or graceful-degradation event in the deployment's own record or, where that record holds none, in a test run of the system. |
| NC-S1.3 | Distinguishes what the system decided from what the envelope decided: attributes a forced outcome to the constraint that forced it. | Any oversight artefact the person authors in an assessed activity — an escalation, a review note, a walkthrough — read for this attribution. |
| NC-S1.4 | Describes system behaviour mechanically rather than intentionally. | Same artefacts as NC-S1.3. |

**Anti-indicator.** Fluent narration of system behaviour in intentional terms ("it decided it wanted to prioritise…"). This reads as understanding and is its opposite: it forecloses the constraint question, which is the only question the Trust Plane can act on.

**Boundary against Evaluate.** Observe asks *what happened and what permitted it*. It does not ask *was it right*. A person who cannot yet reconstruct the mechanism is not equipped to judge the output, because they cannot tell a model failure from a constraint working as designed.

**Rationale.** This stage is the one most often skipped, because it produces nothing. Its value is negative capability: it is what stops a later intervention from being aimed at the wrong plane. An override that should have been an envelope amendment is the characteristic failure of a person placed above their evidenced Observe.

### 3.2 NC-S2 — Evaluate

**Definition.** The person can assess an output against a stated standard and show the check — separating correctness, completeness, and appropriateness — with a calibration that distinguishes evaluation from blanket approval or blanket suspicion.

| ID | Indicator | Evidenced by |
| --- | --- | --- |
| NC-S2.1 | Produces written evaluations that separate **correctness** (does it match the facts), **completeness** (does it cover the required scope), and **appropriateness** (is it fit for this recipient, in this context). | Review artefacts from the assessed activities in the window. |
| NC-S2.2 | Detects seeded defects in plausible, well-formed outputs at or above the deployment's pre-registered rate. | A seeded-defect exercise constructed from the deployment's own historical outputs (NC-22), with the seeding recorded before the exercise. |
| NC-S2.3 | Records a false-positive rate alongside the detection rate, within the deployment's pre-registered band. | The same exercise, scored both ways. |
| NC-S2.4 | Identifies at least one factor bearing on the output that lies outside the system's input set. | Review artefacts; the factor and its absence from the inputs are both recorded. |

**Anti-indicator.** An approval rate at or near 100%, or a rejection rate at or near 100%, with no recorded reasoning. Both are the same failure — the person is not evaluating, they are applying a constant. NC-12 requires the instrument to surface both extremes rather than scoring them silently.

**Boundary against Judge.** Evaluate applies a standard that exists. Judge is required only where no standard determines the answer. A person who resolves every case by locating the applicable rule has demonstrated Evaluate, however senior they are.

**Rationale.** NC-S2.3 is the load-bearing indicator and the one a deployment will be tempted to drop. Detection rate alone is trivially gamed by suspicion; an evaluator who rejects everything scores perfectly and contributes nothing. Calibration — not sensitivity — is what makes evaluation a competency rather than a posture.

### 3.3 NC-S3 — Judge

**Definition.** The person decides where the standard does not determine the answer — competing legitimate values, incomplete information, novel facts — and the reasoning survives review by peers holding comparable authority.

| ID | Indicator | Evidenced by |
| --- | --- | --- |
| NC-S3.1 | On a case where two legitimate standards conflict, records **which value was subordinated and why** — not merely which answer was chosen. | The decision record for that case. |
| NC-S3.2 | Escalation decisions are consistent with the deployment's own recorded escalation criteria; departures from those criteria are justified in the record at the time, not afterwards. | Escalation records against the deployment's escalation policy. |
| NC-S3.3 | On independent review, peers holding comparable authority, judging the reasoning on what was recorded when the decision was made and not on how it turned out, accept it as within the range of the reasonable — **whether or not they would have decided the same way**. | A peer review record naming the reviewers and their verdicts, retained. |
| NC-S3.4 | Revises a stated position on the record when presented with disconfirming evidence. | Any decision record showing a documented reversal and its trigger. |

**Anti-indicator.** Decisions justified solely by authority ("the policy says", "I signed it off") or solely by outcome after the fact. The first is Evaluate wearing Judge's clothes; the second is unfalsifiable, since a decision confounded by the envelope and by chance cannot be graded on its result (NC-8).

**Boundary against Intervene.** Judge concerns the quality of a decision. Intervene concerns its **timing and cost** in live or simulated execution. A person whose judgment is sound in review and late in practice is at Judge, not Intervene.

**Rationale.** NC-S3.3 is deliberately outcome-blind. Grading judgment by results rewards the person who was governed by a well-drawn envelope and punishes the one who was not, which measures the envelope rather than the person. Defensibility of reasoning is the only property of a judgment that is attributable to the person who made it — this is the general form of NC-8.

### 3.4 NC-S4 — Intervene

**Definition.** The person acts on live or simulated execution at the right moment and at proportionate cost, and — equally — declines to act, on the record, when acting is not warranted.

| ID | Indicator | Evidenced by |
| --- | --- | --- |
| NC-S4.1 | Interventions occur before the decision point past which the action is irreversible, as that point is defined for the action class. | Intervention timestamps against the action's own record. |
| NC-S4.2 | **Non-intervention is recorded and reasoned.** The person can point to cases in the window where they deliberately did not intervene, and why. | Recorded non-intervention decisions. A deployment whose record cannot represent a reasoned non-intervention cannot assess this stage (NC-1). |
| NC-S4.3 | The intervention is the narrowest action that addresses the concern — hold rather than override, override rather than halt — or the record states why a broader action was necessary. | Intervention records, classified by action taken. |
| NC-S4.4 | Each intervention record carries a reason class, so that the pattern across interventions is analysable rather than anecdotal. | The intervention records themselves. |
| NC-S4.5 | Interventions do not duplicate a constraint the envelope already enforces. | Intervention records read against the governing envelope. |

**Anti-indicator.** An intervention rate at either extreme. Constant intervention is not vigilance — it is a person operating in the loop rather than on it, and it defeats the autonomy the deployment exists to exercise (CARE Principle 1). Zero intervention across a window containing at least one escalation-eligible event is the same failure inverted.

**Boundary against Design.** Intervene acts within the boundary. Design changes it. NC-S4.5 is the hinge: an intervention that repeatedly re-enforces something the envelope should have enforced is evidence that the person has reached the boundary of Intervene and the work belongs at Design.

**Rationale.** NC-S4.2 is the indicator that makes this stage assessable at all, and it is counter-intuitive: it credits inaction. Without it the instrument measures intervention volume, and every deployment that adopted it would drift toward the reflexive approval CARE Principle 2 exists to prevent. Deliberate, reasoned non-intervention **is** Human-on-the-Loop; it is not the absence of oversight but its exercise.

### 3.5 NC-S5 — Design

**Definition.** The person authors and amends the constraints and governance structures that govern execution, and holds named accountability for the boundary they draw.

| ID | Indicator | Evidenced by |
| --- | --- | --- |
| NC-S5.1 | Proposes an envelope amendment traced to a specific observed pattern in the execution record — citing the records — rather than to a hypothetical. | The amendment proposal and its cited records. |
| NC-S5.2 | States, **before** the change takes effect, what the change is expected to do and what observation would show it had failed. | The pre-change prediction, recorded and dated before the effective date. |
| NC-S5.3 | Analyses the amendment's blast radius: which delegations, which principals, and which downstream envelopes are affected. | The impact analysis attached to the proposal. |
| NC-S5.4 | Is named in the record as the accountable human for the amended boundary, per the deployment's PACT D/T/R accountability grammar, and that person's acceptance is recorded. | The amendment as prepared in the assessed activity, with the acceptance. |
| NC-S5.5 | Narrows or retires constraints as well as adding them, with the same evidentiary basis. | The set of amendments authored across the window. |

**Anti-indicator.** Amendments justified by throughput or convenience with no named accountability holder, and amendment sets that only ever add. A Trust Plane that only ratchets is not being designed; it is being defended.

**Boundary above.** There is no stage above Design in this progression. §8 records that this terminal point is a design claim: whether oversight capacity has a further stage is unmeasured, and §7 notes that the classical model this resembles terminates somewhere very different.

**Rationale.** NC-S5.2 is what separates design from opinion. In real use, a pre-registered prediction makes an envelope amendment falsifiable by the record it will itself generate, which is the mechanism by which CARE Principle 7 (Evolutionary Trust) is more than a slogan. An amendment prepared in an assessed activity is not put into effect, so what is assessed is whether the person can state a prediction that could fail. A simulated run can test it only as far as the simulation is faithful. NC-S5.4 is where this progression touches the Dual Plane Model directly: the Trust Plane's whole function is that, when something goes wrong, it names the human who defined the boundary that permitted the outcome. A Design-stage placement without that name in the record is a contradiction in terms.

---

## 4. Normative requirements (NC-1 – NC-27)

### 4.1 Preconditions

**NC-1.** A deployment **MUST NOT** claim conformance with this specification unless its assessed activities can evidence the indicators of every stage it places people at, and its execution record can represent reasoned **non-intervention** (NC-S4.2) and envelope amendments with named accountability (NC-S5.4).  
*Rationale:* exercises are built from what the deployment's systems actually did, and a person cannot be assessed on a kind of oversight the deployment has no way to record. A deployment without either can adopt the vocabulary of this spec but cannot assess against it, and the resulting placements would be opinion in a standard's clothing.

**NC-2.** A conformant deployment **MUST** maintain a documented **instrument**: how it assesses each §3 indicator, which records evidence each, the length of the assessment window, the thresholds it has pre-registered (NC-13), who assesses, the contest route and the period for deciding a contest (NC-18a, NC-18b), and the purposes, stage required for each authority, custodian, smallest reporting group, breach period and retention dates that §4.7 requires. The instrument **MUST** be versioned and dated.  
*Rationale:* this spec fixes the indicators and leaves the thresholds to the deployment (§10.1). The requirement to write both down is what makes a placement re-checkable by anyone other than its author.

**NC-2a (the people assessed are consulted).** Before an instrument is first used, and before any material change, the people it will assess, or representatives they choose, **MUST** be shown it and given a stated, reasonable time to comment on what is assessed, how it is defined, the thresholds and the uses. Where a view is not followed, the reason **MUST** be recorded with the instrument and given to them. Consultation is not consent and gives no veto. Comments **MUST NOT** enter an assessment file or serve an excluded use.  
*Owner:* whoever maintains the instrument.  
*Test:* the invitation, the comments and the reasons are dated before first use, or before the change takes effect.  
*Rationale:* the [CARE Core Thesis](https://github.com/terrene-foundation/publications/blob/main/CARE-Core-Thesis.md) names "democratic governance of mirror configuration" as a safeguard. This gives people a voice and not control, so it meets that safeguard only in part.

### 4.2 Placement

**NC-3.** A placement **MUST** rest on cited records of behaviour. Self-report and interview **MAY** supplement that evidence and **MUST NOT** be its sole basis.

**NC-4.** Placement **MUST** be by demonstrated behaviour. Role title, seniority, tenure, reporting line, and headcount quota **MUST NOT** determine a placement.  
*Rationale:* the failure this prevents is the common one — mapping the five stages onto the existing org chart and declaring the work done, which measures the hierarchy that already existed.

**NC-5.** Stages are cumulative. A placement at stage N asserts sustained demonstration of stages 1..N−1 within the assessment window, and the evidence for each **MUST** be cited. Every §3 indicator for each stage asserted **MUST** be met. The instrument **MUST NOT** omit one.  
*Rationale:* a deployment that could choose its indicators would drop the hard ones, and two placements at the same stage would then mean different things. §10.2 states what this costs.

**NC-6.** A deployment **MUST NOT** place a person at a stage on the strength of that stage's indicators alone.  
*Rationale:* the cumulative claim of NC-5 is the progression's principal empirical commitment, and it is the one §8 marks as most likely to be refuted (R1). Requiring the lower-stage evidence is what will make the refutation visible rather than silent.

**NC-7.** Each placement **MUST** cite the specific records relied on, with their dates, and the window they were drawn from, so that the placement can be re-checked against the artefacts rather than taken on trust.

**NC-8.** Placement **MUST** separate the defensibility of reasoning from the outcome of decisions. A placement **MUST NOT** be determined solely by decision outcomes.  
*Rationale:* outcomes in a CARE deployment are confounded by the envelope that constrained the decision and by chance. Grading a person on them measures the envelope.

### 4.3 Currency

**NC-9.** Every placement **MUST** carry an expiry. A placement not re-evidenced within the deployment's declared period **MUST** lapse rather than persist.  
*Rationale:* a stage is a description of current practice, not a qualification that was once earned. A placement without an expiry becomes a credential, and a credential is exactly the thing this instrument must not become.

**NC-10.** The instrument **MUST** be able to represent regression. A placement **MUST** be capable of moving down as well as up, on the same evidentiary basis.

### 4.4 Integrity of the evidence

**NC-11.** Where an indicator is evidenced by records the assessed person authors — escalations, review notes, intervention records — the placement **MUST** be corroborated by at least one record the person does not control: an observer's note made at the time, a system-generated record of the assessed activity, or an independent peer review.  
*Rationale:* most oversight evidence is self-authored. Without corroboration the instrument rewards good record-keeping about oneself, which is a real skill and not the one being assessed. This is a mitigation, not a solution (§10.4).

**NC-12.** The instrument **MUST** surface distributional extremes rather than scoring them silently: approval or rejection rates at or near 100% (NC-S2), and intervention rates at either extreme (NC-S4). An extreme **MUST** be treated as a signal about the oversight loop, and **MUST NOT** be recorded as a score alone. A rate drawn from the execution record **MUST** be computed for the loop as a whole, never for a person, and is subject to NC-25. An extreme in assessed activities stays in the file. Only loop-wide figures go to the loop owner.

**NC-13.** All thresholds and rate bands **MUST** be pre-registered — recorded, dated, and fixed before the assessment window from which the evidence will be drawn.  
*Rationale:* thresholds chosen after the data are thresholds fitted to the data. Since this specification supplies no calibrated values (§10.1, Appendix A.1), pre-registration is the only remaining defence against an instrument tuned to produce a desired distribution.

### 4.5 Authority binding

**NC-14.** A human holding Trust Plane authority over a class of decision — authority to define, amend, or approve the operating envelope for that class — **MUST** either be placed at Design (NC-S5) for that class, or **MUST** exercise that authority accompanied by a named co-signer placed at Design (NC-S5) **for that same class**, under a recorded, time-bounded arrangement with a stated end date.  
*Rationale:* this is the requirement that gives the progression governance weight rather than developmental interest. CARE holds that every consequential action traces to human authority; if the human at the end of that trace cannot evidence the capacity to reason about the boundary they drew, the trace terminates in a signature rather than in accountability. The accompaniment alternative exists because an organization must sometimes appoint before it can evidence — but it is time-bounded, because an indefinite accompaniment is a fiction. The co-signer's placement is class-matched for the same reason the first limb is: a person who can evidence the capacity to reason about one decision boundary has not thereby evidenced it about another.

**NC-14a.** An accompaniment arrangement under NC-14 **MUST** carry an expiry. An arrangement not re-evidenced and re-recorded on or before its stated end date **MUST** lapse rather than persist, and while it is lapsed the authority holder **MUST NOT** exercise the accompanied authority — until either a Design (NC-S5) placement for that class is recorded for them, or a new arrangement is recorded. A deployment **MUST** be able to evidence lapses actually occurring (E5) or, where none occurred, a dated test showing that the system lapses an expired arrangement.  
*Rationale:* NC-9 already refuses to let a placement outlive its evidence; without the same construction here, the exemption to NC-14 outlives the placement rule it exempts. A stated end date that nothing acts on is a date, not an expiry — the arrangement continues by default and the only thing the record shows is that someone once intended it to stop.

**NC-14b.** For each assessment window, a deployment **MUST** state two figures: (a) the number of accompaniment arrangements in force, and (b) the number of humans holding Trust Plane authority who are not placed at Design (NC-S5) for the class over which they hold it. Each arrangement that is the second or a subsequent consecutive arrangement for the same person and the same class **MUST** be identified as such in that statement. The figures **MUST** be stated (E7) and **MUST NOT** be left derivable from the register alone.  
*Rationale:* a register answers *who*, one row at a time; it never answers *how many*, and nobody is obliged to add it up. The pattern this specification most needs visible — accompaniment granted, granted again, and by the following cycle simply how authority is held here — is only a pattern in aggregate. Counting is the one form of visibility that requires no threshold, so it costs this specification nothing it does not have (Appendix A.1).

**NC-15.** An envelope amendment **MUST** carry the named accountable human required by the deployment's PACT D/T/R grammar. This specification does not restate the envelope structure or the accountability grammar; it cites PACT and defers.

### 4.6 Claims, fairness, and non-conflation

**NC-16.** Any external representation of this progression — in a report, a product, a marketing claim, a certification, a submission to a regulator, or a derived framework — **MUST** carry the §8 evidence statement: that the progression is a designed sequence, not a measured one, and that no pilot validating it has been published.  
*Rationale:* the predictable failure mode of a published five-stage model is laundering — the model is cited, the caveat is not, and within two citation hops it reads as an empirical finding. NC-16 attaches the caveat to the artefact.

**NC-17.** A deployment **MUST NOT** represent a stage placement as a validated predictor of job performance, as a measure of a person's overall value or potential, or as evidence of competence outside the decision class it was assessed against. No such validation exists (§8).

**NC-18.** The assessed person **MUST** have access to the records and the reasoning relied on in their placement, and **MUST** be able to contest the placement.  
*Rationale:* an assessment whose subject cannot see its basis cannot be corrected by the person best placed to spot an error in it, and an instrument that cannot be corrected will drift. This access is a choice made by this specification. It is not a statement of what any law requires.

**NC-18a.** The instrument **MUST** provide a means to show an assessed person the records and the reasoning relied on in their placement, with what concerns only other people removed, and a recorded route by which that person can contest it. Each contest and its outcome **MUST** be kept with the placement record it concerns, so that anyone permitted to open that record sees both, and **MUST** be retained as part of the conformance evidence (§9).  
*Rationale:* a placement can rest on a record that is complete, properly signed and mistaken. The assessed person is well placed to notice the mistake, and an objection held in a separate log is not seen by the next reader of the placement record. NC-24 says who may open that record, and what a manager is told.

**NC-18b (an independent decision and a remedy).** Someone who took no part in the placement, and who meets NC-24's independence conditions, **MUST** decide the contest within a period fixed in the instrument and give the person written reasons. The placement stands until the contest is decided. If the contest succeeds, the placement **MUST** be corrected or made again, and everyone given the earlier answer **MUST** be told the new one, but not why it changed. A placement made again **MUST** be made by a different assessor. The person who decided the contest **MAY** be that assessor, and then cannot decide a contest about the new placement. A deployment with nobody who qualifies to decide the contest or to assess again **MUST** appoint someone from outside, or not claim conformance. A finding that no stage was demonstrated is treated as a placement for NC-18, NC-18a, NC-18b, NC-24 and NC-27.  
*Owner:* the person deciding the contest, for the decision; the assessor, or the new assessor, for the correction.  
*Test:* for each contest, the log shows who decided it, that they had no part in the placement, the dates, the written reasons and, where it succeeded, the correction, who made it and who was told.  
*Rationale:* an assessor who hears a challenge to their own assessment is judging themselves. A contest that cannot change the placement is only a complaint.

**NC-19.** A deployment **MUST NOT** map stage placements onto EATP trust postures, and **MUST NOT** derive a single numeric index or score from placements for comparison across organizations. §6 states why; §10.1 states why cross-organization comparability is not achieved by this version.

**NC-20.** The **refinement loop** — the proposition that observing AI execution sharpens human judgment — **MAY** be adopted by a deployment as a working hypothesis and **MUST NOT** be represented as established. It is not an indicator in §3, because it is a population-level claim and cannot be assessed at the individual level (Appendix A.4). §8 states the study that would test it.

### 4.7 What the records may be used for

People are assessed on evidence gathered openly for that purpose. The execution record is kept to show what was done and who authorised it. GP-27 is Principle 27 of *The Expert Corpus* v1.2 ([Markdown](https://github.com/terrene-foundation/publications/blob/main/Expert-Corpus.md)). It holds that *"A governance record used to manage the individuals it records stops being evidence."* A good purpose does not change that. A reviewer who may lose an authority because of what the record says has the same reason to write carefully as one who may lose pay. So the record is not used to place people either.

**The boundary is the event, not the system.** An entry is covered if it shows an identifiable person, by name, code or account, approving, rejecting, holding, halting, overriding or escalating AI work, recording a decision not to intervene, or amending an envelope. Any count, rate, duration, score or quality rating derived from such entries is covered, whatever a system calls it. A measure of an AI system's own performance, such as how often its output is rejected, is allowed if it is not about an identifiable person and it passes NC-25. An entry in a work system that shows something else, such as attendance or the quality of work the person did themselves, is not covered, and this section does not limit its use. Assessment files have their own limits (NC-21).

| Use | Execution record | Assessment file and placement |
| --- | --- | --- |
| Who authorised or accepted one particular action, including in a proceeding about that action | Yes, by release (NC-24) | No |
| Whether a person may hold a named decision authority, and which decisions needing it they are given | No | Yes |
| How the oversight loop as a whole is working | Yes, without names (NC-12, NC-25) | No |
| Pay, appraisal, ranking, promotion, discipline, dismissal, selection for redundancy | No, except that a proceeding about one particular action may use the record of that action | No |

**NC-21 (the purpose is fixed first and travels with the record).** Before any evidence is gathered, the assessment file **MUST** record the person, the decision class, and the named decision authority the assessment is for; the instrument **MUST** list the authorities it covers. An assessment for no named authority **MUST NOT** take place. The instrument **MUST** state the stage each authority requires (Design, for Trust Plane authority). Assessment **MUST** stop there. An assessment file and a placement **MUST** be used only to decide whether that person may hold, keep or share that authority, to assign or withhold decisions that need it, to explain or contest that decision, and to check the instrument or a conformance claim. Every item in the file, and every execution-record entry that identifies a person, **MUST** carry the purpose it is held for. That purpose **MUST NOT** be widened afterwards. An entry carrying no purpose **MUST** be treated as held only to show what was done and who authorised or accepted it.  
*Owner:* whoever maintains the instrument.  
*Test:* take any item or entry that identifies a person. Its purpose can be read from the item itself, is dated no later than the item, and names a use rather than a category such as "governance" or "oversight".  
*Rationale:* a purpose written after a use is proposed describes the use and does not limit it. Tying each assessment to a named authority also stops a deployment assessing its whole workforce because the instrument is there.

**NC-22 (people are not assessed from the governance trail).** A placement **MUST** rest only on the assessment file. The execution record of a person's own decisions **MUST NOT** be searched, sampled, counted or summarised to assess that person, or for any excluded use, and this covers copies and notes made from it. An exercise **MAY** be built from past system behaviour in the execution record if names, codes and accounts are removed and none of the cases was handled by the person being assessed. The one check NC-24 allows for this is not a search under this clause. A finding from a concluded proceeding, which the person could answer, **MAY** lead to a new assessment and **MUST NOT** be entered in the file as evidence.  
*Owner:* the assessor.  
*Test:* every record a placement cites traces to an assessed activity that was announced before the record was made. A placement citing anything else fails.  
*Rationale:* the trail is only useful if people write in it what happened, including objections and mistakes. Once it counts towards a judgement of them, they have reason not to.

**NC-23 (evidence is gathered openly).** Before an assessed activity begins, the person **MUST** be told in writing when it starts and ends, what it is for, who will see the results, the latest date they will be deleted (NC-27), and what can follow from them. Evidence from outside those times **MUST NOT** enter the file. If an exercise contains cases known to be wrong, the person **MUST** be told that it does; they need not be told which. An assessment **MUST** follow a schedule that applies to everyone holding the same authority, or record the finding (NC-22), request or contest that caused it.  
*Owner:* the assessor.  
*Test:* for each file, the notice is dated before the first item, every item falls within the stated times, and the assessment is on the common schedule or has a recorded cause.  
*Rationale:* openness is what separates an assessment from a search of someone's work. The common schedule makes it visible when one person is assessed out of turn.

**NC-23b (adjustments).** Before an assessed activity begins, the person **MUST** be asked what adjustments they need, for example for a disability or for the language used. Reasonable adjustments **MUST** be made without lowering the threshold. If one is refused, the person **MUST** be given the reason in writing. The request and the answer are kept in the assessment file and **MUST NOT** be disclosed to anyone who may not open it.  
*Owner:* the assessor.  
*Test:* each file holds the question, the answer, and each adjustment made or the written reason for refusing it. The threshold is the pre-registered one.  
*Rationale:* most indicators rest on written or spoken explanation (§10.5). An adjustment lets the person show the skill being assessed. What counts as reasonable in law is a matter for legal advice.

**NC-23a (the person may decline).** The person **MUST** be asked whether they agree to be assessed and **MAY** decline. Declining **MUST** have no effect under this specification except that no placement is made, and **MUST NOT** be recorded as a failed assessment. The notice **MUST** say that, without a placement, Trust Plane authority can be held only under NC-14's co-signer arrangement. That arrangement **MUST** be considered before authority is withdrawn. Agreement may be withdrawn until placement; the file is then deleted. Agreement **MUST NOT** be treated as permission for an excluded use.  
*Owner:* the assessor.  
*Test:* the notice carries the statement about NC-14, and the file holds the answer. Someone outside the file who is told that an authority is not held is not told whether the person declined, lapsed or was unsuccessful (NC-24).  
*Rationale:* the CARE Core Thesis names worker consent among its safeguards against misuse of its own diagnostic. Agreement given to an employer is seldom entirely free, so the protection here comes from the limit on use and not from the signature.

**NC-24 (the refusal cannot be set aside by whoever holds the record).** The systems holding the execution record and the assessment files **MUST** refuse excluded uses to every user, including the holder:

- The execution record **MUST NOT** return a list or export of one identifiable person's decisions, or any count, rate, duration, score or quality rating of them. People working on an open item may see who is handling it. Afterwards, a name **MUST** be released only by the record custodian, for one particular action, on a recorded reason other than interest in the person. Standing and bulk releases **MUST** be refused.
- For a case already chosen for an exercise, the system **MAY** tell the custodian only whether the person to be assessed handled it. The custodian **MUST** tell the assessor only to keep or replace it. This **MUST** be logged.
- An assessment file and its placement record **MUST** be open only to the person, the assessor, and whoever decides a contest; peer reviewers, for the reasoning under review only; and anyone checking the instrument or a conformance claim, with names replaced. Names **MUST** be replaced by a consistent code across the evidence pack. The custodian alone holds the key, and confirms matches. Anyone else, including the person's manager, **MUST** receive only whether the person may hold the named authority, alone or with a co-signer, for which class and until when. They **MUST NOT** receive the stage, the results, or the reason an authority is not held. A contest and its outcome stay with the placement record (NC-18a) and **MUST NOT** be disclosed to a manager unless the person asks for that.
- The custodian, the assessor and whoever decides a contest **MUST NOT** hold the execution record, decide on pay, appraisal, discipline or dismissal for the person, or take instruction on releases or results from anyone who does. A deployment without such people **MUST** appoint them from outside or not claim conformance.
- An exception for an excluded use **MUST NOT** be approved by anyone, including the board. Changing these controls **MUST** need the custodian as well as the holder, and a change **MUST NOT** open records made before it.
- Every release and refusal **MUST** be logged where the holder cannot alter it. The custodian **MUST** review repeated requests about the same person as a possible attempt to build a standing measure.
- The person **MUST NOT** be asked for their file or stage, or whether they contested an answer, in connection with an excluded use, and their silence **MUST NOT** be held against them.

A disclosure compelled by law is outside this clause. It **MUST** be limited to what is compelled and logged. What the law compels is a matter for legal advice.  
*Owner:* the record custodian for releases and the log; the holder of each system for the controls.  
*Test:* at least once in each assessment window, someone using the holder's own highest permission asks each system for one named person's decisions, for a measure of them such as a rate or a duration, and for an assessment file. All are refused and logged, with the date.  
*Rationale:* a policy against misuse holds while the person who benefits from breaking it chooses to keep it. GP-27 fails a specification whose refusal *"rests only on a policy the holder of the record may set aside"*.

**NC-25 (small teams).** The instrument **MUST** fix in advance the smallest group for which a figure may be issued. Whatever the group's size, a figure **MUST NOT** be issued where someone who knows who was working could separate one person's figure from the rest, using that figure alone or with others already issued. A group of one or two always fails this. Where a figure is withheld, the deployment **MUST** say so and test the loop by an assessed activity instead. Those results stay in the files, and the loop owner learns only the answers NC-24 allows. This applies to every figure this specification calls for except the two in NC-14b, which count how authority is held and not how anyone performed.  
*Owner:* whoever issues the figure.  
*Test:* give the issued figures and the duty roster to someone who did not prepare them. They cannot work out one person's figure.  
*Rationale:* in a small team an average is a personal record without the name. The size is left to the deployment because no calibrated value exists (Appendix A.1).

**NC-26 (no claim while a breach stands).** Where an excluded use is found, or a refusal required by NC-24 fails, the deployment **MUST NOT** claim conformance until the way it happened is closed, the NC-24 test has been passed again, and any decision that relied on the material has been set aside or made again without it by someone who has not seen it. If a decision cannot be undone, every later claim **MUST** say so.  
*Owner:* the board.  
*Test:* the breach log shows, for each entry, the decisions reconsidered, the date the NC-24 test was passed again, and the date a claim resumed. A window with no breaches is recorded as such.  
*Rationale:* a prohibition with no consequence is a request.

**NC-26a (the people and the record affected).** For each breach under NC-26, the custodian **MUST** report it to the board within the period the instrument fixes, and each person affected **MUST** be told what was used and for what. Where the execution record was misused, the affected period **MUST** be marked, without altering any entry, so that anyone relying on it knows people may have written with that use in mind. A placement that relied on the execution record **MUST** lapse. Any other placement stands, and the person may ask for a new assessment.  
*Owner:* the record custodian.  
*Test:* the breach log shows, for each entry, the report, the notices, the marked period and the placements lapsed.  
*Rationale:* the damage to the record outlasts the misuse, and the people affected cannot object to what they were not told. What the person is owed is a matter for legal advice.

**NC-27 (retention).** The instrument **MUST** fix, before evidence is gathered, the date an assessment file will be deleted. That date **MUST** be no later than the end of the first conformance check after the placement expires or is replaced, and in any case no later than a fixed date stated in the notice (NC-23). Either date moves only while a contest or a breach is still open. A finding that no stage was demonstrated has no expiry, so the fixed date governs it. The placement record, its contests and their outcomes **MUST** be kept together (NC-18a) and deleted together. Counts with no names **MAY** be kept for E5 and E9, including how many placements moved up, moved down or did not change between windows (R3), subject to NC-25. Expired placements **MUST NOT** be kept as a history of the person. The execution record keeps its own retention period. A longer period required by law applies, and is recorded.  
*Owner:* whoever maintains the instrument.  
*Test:* no file or placement record is held past its date without a recorded open contest, open breach or legal requirement.  
*Rationale:* a series of old placements is a performance history, whatever each was collected for. The fixed date matters where no conformance check ever takes place.

---

## 5. Assessment procedure (non-normative guidance)

This section is **non-normative**. It describes one workable ordering; a deployment that satisfies §4 by another route is conformant.

1. **Fix the instrument first.** Write down how each §3 indicator will be assessed, the window length, the thresholds, and the authorities it covers (NC-21); date and version them. Pre-registration (NC-13) is worthless if the instrument is written after the window opens.
2. **Tell the person, ask whether they agree and what adjustments they need, and hold the assessed activities** (NC-23, NC-23a, NC-23b). Gather the evidence there — not from the execution record, and not from a survey.
3. **Assess upward from Observe**, stopping at the first stage whose indicators are not sustained, or at the stage the authority requires (NC-21). The highest stage sustained is the placement (NC-5, NC-6).
4. **Corroborate** (NC-11) before recording, not after a challenge.
5. **Record** the placement with its citations, dates, window, expiry, and assessor (NC-7, NC-9).
6. **Surface the loop-wide extremes** to whoever owns the oversight loop (NC-12) — separately from the placement, because they are facts about the loop, not about the person. An extreme in assessed activities stays in the file.
7. **Notify the assessed person** with access to the basis and the contest route (NC-18, NC-18a, NC-18b).
8. **Tell the manager only the answer**: whether the person may hold the authority, how, for which class and until when (NC-24).

---

## 6. Relationship to adjacent constructs — non-conflation

Three adjacent Foundation constructs are close enough to this progression to be confused with it. Each confusion is a real failure mode, and NC-19 makes the first of them normative.

| Construct | What it describes | Why it is not this |
| --- | --- | --- |
| **EATP trust postures** — Pseudo-Agent, Supervised, Shared Planning, Continuous Insight, Delegated | The **agent's** granted autonomy in a given dimension. | An independent axis. Both scales have five values and both concern the human–agent relationship, which is precisely what invites the mistake. A person at Observe may oversee a Delegated-posture agent; a Design-placed person may run an agent at Supervised. Treating a placement as a posture, or vice versa, would let a competency assessment silently change an agent's granted autonomy — a governance failure, not a labelling one. Normative: **NC-19**. |
| **CARE Skills Framework** (unpublished) — four tiers: Foundation, Relational, Strategic, Leadership | **Domains** of capability. | Domains, not stages. An internal Foundation review, not published, found that the four tiers look like the Dreyfus model but mix stages of development with kinds of skill. This document keeps the two apart on purpose: §3's five are stages of one practice; the four tiers are different kinds of capability. They are orthogonal, and this spec neither ratifies nor amends the tiers. |
| **The six CARE competencies** — Ethical Judgment, Relationship Capital, Contextual Wisdom, Creative Synthesis, Emotional Intelligence, Cultural Navigation | **What** the human contributes. | The stages describe **how far a person's oversight practice has developed**, not which competency they hold. A person can be exceptional in Relationship Capital and placed at Observe. Two of the six are deliberately not turned into indicators here (Appendix A.6). |

---

## 7. Prior art

### 7.1 Dreyfus and Dreyfus (1980)

Dreyfus, S.E. and Dreyfus, H.L. (1980), *A Five-Stage Model of the Mental Activities Involved in Directed Skill Acquisition*, Operations Research Center, University of California, Berkeley (report ORC 80-2). The report names five stages through which a learner passes in acquiring a skill: **novice, competence, proficiency, expertise, mastery**. Later versions use **novice, advanced beginner, competence, proficiency, expertise** (for example Dreyfus, S.E., 2004). In both, the learner moves from following context-free rules toward fluent, situational, largely non-analytic performance.

The resemblance is real and must be stated: five stages, ordered, developmental, ending in the highest level of skill.

**Three differences, stated precisely.**

1. **The performer is not the learner.** Every Dreyfus rung is a rung of *performing*: the novice follows rules to act, the expert acts fluently. This progression's subject never performs the routine task — the Execution Plane does. What develops is capacity to oversee a performer that is not oneself. The classical *perform* rung is **absorbed by the system**, and consequently the early rule-following rungs have no analogue here at all. Observe and Evaluate are not early performance; they are early *oversight*, which is a different activity from its first moment.

2. **The terminal states are epistemically opposite.** In both versions the expert has moved *away* from explicit analysis and responds intuitively, without consciously using rules. The 1980 report's last stage, mastery, goes further: the performer stops paying conscious attention to the performance and is absorbed in it. This progression terminates at **Design**, which requires the opposite — a constraint stated explicitly enough that a machine enforces it, an accountable human named against it (NC-S5.4), and a prediction recorded before the change (NC-S5.2). A Dreyfus expert who could not articulate their reasoning would still be an expert. A Design-stage person who could not articulate the boundary would not be at Design. **If one thing distinguishes this ladder from the classical one, it is this.**

3. **Evidentiary status differs.** The Dreyfus model was argued from descriptions of skill acquisition. This progression is designed and unmeasured (§8), and rests on no such descriptions. It is therefore weaker, not stronger, than the model it resembles, and the resemblance confers no evidentiary support whatsoever.

**What is not claimed.** This document does not claim the Dreyfus model is wrong, superseded, or inapplicable to skills its subjects still perform themselves. It claims only that a progression whose *perform* rung has been absorbed by a system is a different object, and needs its own indicators.

### 7.2 Other comparators

- **The classical apprenticeship ladder** — *observe, assist, perform, master* — is named in the unpublished source material as the thing being displaced. This progression's claim is narrow and specific: routine *perform* moves to the Execution Plane, *assist* loses its meaning, and the ladder re-forms around oversight.
- **OECD Learning Compass 2030** is a learning framework for students. It names three transformative competencies: creating new value, reconciling tensions and dilemmas, and taking responsibility. The OECD says it is neither an assessment framework nor a curriculum framework, and that it is the product of collaboration among government representatives, academic experts, school leaders, teachers, students and social partners.
- The **WEF Future of Jobs Report** is an employer survey about jobs and skills. It is not a competency framework. This specification does not supersede either source and does not claim compatibility with either. It has not been mapped to them.
- **Polanyi (1966)**, *The Tacit Dimension*, and **Haidt (2001)** ground the contextual-wisdom and ethical-judgment categories in the published CARE Core Thesis. **Autor (2015)** is cited in the CARE Core Thesis on automation creating new tasks. None of the three supports the five-stage ordering, which is the specific claim §8 marks as unevidenced.

---

## 8. Evidence status, confirmation, and refutation

### 8.1 Status

**The progression in §3 is a designed sequence, not a measured one.**

No pilot programme has tested it, and no results have been published. An internal Foundation review, not published, recommended running pilots and publishing their results in a peer-reviewed venue before anyone claims the framework is valid. That has not been done. This specification therefore claims:

- that the five stages are **defined** clearly enough to be assessed consistently — a property of this document, testable by inter-rater agreement;
- that the indicators in §3 are **observable** in the ordinary artefacts of oversight work, made in an assessed activity — a property testable by attempting the assessment;

and claims **none** of the following:

- that the stages occur in this order in actual human development;
- that the earlier stages are necessary for the later ones;
- that placement predicts oversight quality, decision quality, or job performance;
- that five is the right number of stages, or that Design is terminal;
- that the refinement loop obtains.

### 8.2 What would confirm

| ID | Study | Confirms |
| --- | --- | --- |
| C1 | Two or more independent assessors place the same cohort from the same assessment files under the same pre-registered instrument. | That the stages are defined well enough to be an instrument at all. Inter-rater agreement substantially above chance is the **minimum precondition** for every other claim; without it nothing else can be tested. |
| C2 | Placement predicts independently-rated quality of oversight decisions on stage-appropriate tasks, controlling for tenure, seniority, and role. | That placement measures something the org chart does not. |
| C3 | People placed at Judge without evidenced Evaluate perform worse on trade-off and seeded-defect tasks than those with both. | The cumulative ordering claim (NC-5) — the progression's principal empirical commitment. |
| C4 | A matched-cohort study: equal task exposure, differing only in a structured regime of observing AI execution; oversight quality measured after. | The refinement loop (NC-20). |

### 8.3 What would refute

| ID | Observation | Refutes |
| --- | --- | --- |
| R1 | People reach reliable Design or Judge without evidenced Observe or Evaluate at comparable rates. | The ordering and cumulativity claims (NC-5, NC-6). An internal Foundation review, not published, found exactly this fault in the sibling four-tier framework: its hierarchy prescribes how people should develop and does not describe how they do. **This specification claims no immunity from that attack; the same criticism applies to §3 and is currently unanswered.** |
| R2 | Inter-rater agreement on placement is at or near chance, or placements are fully explained by tenure, role, or seniority. | That the indicators discriminate at all (fails C1 and C2). |
| R3 | Placements are unstable across consecutive windows with no intervening change in practice. | That a stage describes a durable property rather than sampling noise. |
| R4 | Judge and Intervene do not separate: assessors cannot distinguish them, or the indicators covary completely. | The stage count. Four stages, or three, would then be the honest model. |
| R5 | Deployments conformant with §4 show no difference in oversight outcomes from matched deployments that are not. | The practical value of the normative core, independent of whether the progression is real. |

**A note on how this section should be used.** R1–R5 are not hypothetical risks; they are the specific findings that would require this document to be amended or withdrawn. A deployment adopting this spec is adopting an instrument with those open questions, and NC-16 exists so that the people affected by a placement are able to know it.

---

## 9. Conformance

### 9.1 Why there are no test vectors

Foundation specifications ordinarily state conformance as byte-level test vectors — an input, a canonical form, an expected output — because they govern artefacts that cross a boundary between independent implementations, where disagreement is mechanically detectable.

**This specification governs professional practice, not wire behaviour.** Nothing here crosses a boundary between implementations. The assessed object is a human practice evidenced by records, and no canonical byte form of it exists. A conformance vector would therefore have to fix a threshold — a detection rate, an intervention band, a window length — and this specification has no calibration data from which to fix one (§10.1, Appendix A.1). A vector asserting an uncalibrated number would manufacture exactly the false precision §8 exists to prevent.

Conformance is therefore stated as **evidence**: a documented set of artefacts a third party can inspect, each traceable to a numbered requirement.

### 9.2 Conformance evidence pack

A deployment claiming conformance **MUST** be able to produce the artefacts its level requires (§9.3). Names in the pack are replaced by codes (NC-24). An artefact with nothing yet to record **MUST** say so. That does not replace the dated tests in E5 and E13.

| # | Artefact | Evidences |
| --- | --- | --- |
| E1 | The versioned, dated instrument document, including pre-registered thresholds and their registration dates, purposes, stage required for each authority, custodian, smallest reporting group, breach period, contest period and retention dates; and the invitation to comment, the comments and the reasons given | NC-2, NC-2a, NC-5, NC-13, NC-18b, NC-21, NC-25, NC-27 |
| E2 | A statement of the assessed activities available for each stage, and that the execution record can represent non-intervention and envelope amendments | NC-1 |
| E3 | Placement records, and findings that no stage was demonstrated, with cited evidence, dates, windows, assessors, and, for placements, expiries | NC-3, NC-5, NC-6, NC-7, NC-9 |
| E4 | Corroboration references for placements resting on self-authored evidence | NC-11 |
| E5 | A re-assessment log showing lapses and regressions actually occurring, including lapsed accompaniment arrangements and the date the system withdrew the authority; or, where none of a kind occurred, a dated test showing that the system lapses an expired entry and can record a regression | NC-9, NC-10, NC-14a |
| E6 | The report of loop-wide extremes for the window, routed to the oversight-loop owner. Extremes in assessed activities stay in the file | NC-12 |
| E7 | The Trust Plane authority register, mapping each authority holder to a Design placement or a dated, time-bounded accompaniment or, at NC-Operating only, showing that the holder has neither — carrying, for each window, the two figures NC-14b requires as stated numbers: accompaniments in force, and authority holders not Design-placed for their class, with second and subsequent consecutive arrangements identified; and, for each envelope amendment in the window, the code of its accountable human | NC-14, NC-14a, NC-14b, NC-15 |
| E8 | The external-claims statement carried with any published or vendor-facing representation | NC-16, NC-17, NC-20 |
| E9 | The contest log with outcomes, each entry linked to the placement record it concerns and showing who decided it, the dates, the written reasons and any correction; and a record that each assessed person was given access to the basis of their placement | NC-18, NC-18a, NC-18b |
| E10 | A statement that no placement-derived cross-organization index is published, and no mapping to EATP trust postures is in use | NC-19 |
| E11 | Evidence that placements are not determined by title, tenure, quota, or outcome alone — e.g. the distribution of placements against role level, where NC-25 allows it to be issued | NC-4, NC-8 |
| E12 | For each placement, and each finding that no stage was demonstrated, the notice, the person's answer, the adjustments made or refused, and the dates showing that every cited item came from an announced assessed activity, and the common schedule or recorded cause | NC-21, NC-22, NC-23, NC-23a, NC-23b |
| E13 | A list of the systems that hold execution-record entries, the release log with the exercise checks, and the dated results of the refusal test; and, for each custodian, assessor and contest decider, their post, their reporting line and a statement that they meet NC-24's independence conditions | NC-18b, NC-24 |
| E14 | The breach log, including windows with no breach | NC-26, NC-26a |
| E15 | The deletion log, and a note of each figure withheld for a small group | NC-25, NC-27 |

### 9.3 Levels

| Level | Requires | Meaning |
| --- | --- | --- |
| **NC-Declared** | E1, E2, E8, E10 | The deployment has an instrument and has assessed and placed no one. The claim **MUST** say that NC-14 is not yet met, and that the NC-24 controls are not yet evidenced. Once the deployment gives anyone a notice under NC-23, or places anyone, it **MUST NOT** claim this level. |
| **NC-Operating** | All of E1–E15, self-assessed, with the NC-24 test already passed | The deployment assesses and places people, and its first re-assessment cycle is not complete. If any Trust Plane authority holder does not yet meet NC-14, the claim **MUST** say how many do not. This level **MUST NOT** be claimed after the expiry date first recorded for the first placement, even if that placement ends sooner. |
| **NC-Evidenced** | All of E1–E15, self-assessed | The deployment operates the instrument and holds the full evidence pack, including at least one person re-assessed after an earlier placement. |
| **NC-Audited** | All of E1–E15, verified by an assessor independent of the deployment's management chain, with a dated report | As above, checked by someone who does not report to the people the placements concern. |

A conformance claim **MUST** state its level and **MUST** state whether it is self-assessed or independently verified. These levels are **not** EATP conformance levels (Compatible, Conformant, and Complete) and **MUST NOT** be represented as equivalent to them — the same non-conflation rule as NC-19, applied to conformance vocabulary.

---

## 10. Limitations

**10.1 No calibration; no cross-organization comparability.** This specification fixes indicators and leaves every threshold to the deployment, because no data exists from which to fix one. The consequence is direct and must not be softened: **placements are comparable within a deployment that holds its instrument steady, and are not comparable between deployments.** Two organizations both claiming NC-Evidenced may be placing people on materially different bars. This version does not solve that, and NC-19 forbids papering over it with an index.

**10.2 Precondition excludes many deployments.** NC-1 requires assessed activities for every stage used, which for Intervene means a way to simulate a run, and an execution record that can represent reasoned non-intervention, and NC-24 requires a custodian and an assessor outside the person's management. NC-18b requires someone else again to decide a contest, and a different assessor if the placement is made again; one outsider can do both. Deployments in early CARE adoption, and small ones that cannot bring those people in, cannot assess against this spec at all. This is intentional, and it means the spec is unusable in exactly the settings where oversight capacity is least developed.

The burden is also high for deployments that qualify. NC-5 allows no indicator to be left out, so a placement at Design needs evidence for all 22 indicators within one window, all of it from announced activities. That takes time from the assessor and from the person assessed, and some deployments will find it too much. NC-24's controls also reach every tool that logs the events in §4.7 against an identifiable person, including general workflow tools. A deployment that cannot restrict such a tool has to keep those events, or the names, out of it.

**10.3 Scope of validity is professional oversight roles only.** The unpublished source material analyses professional roles. An internal Foundation review, not published, found that non-professional roles — retail, care, manufacturing, driving, administrative, food service, agricultural — are absent from the analysis entirely, and that displacement rather than oversight is the more likely outcome in several of them. **Nothing in this document should be read as applying to a role that does not carry oversight responsibility over an Execution Plane.**

**10.4 Corroboration is a mitigation, not a solution.** NC-11 requires one uncontrolled record. A person who controls the framing of their escalations and whose peers share their assumptions can still produce a coherent, corroborated, and misleading evidence set. The instrument is more resistant to gaming than self-report; it is not resistant.

**10.5 Articulation bias.** Most indicators in §3 are evidenced by written records. The instrument therefore rewards people who write clearly in the deployment's working language, and disadvantages people whose oversight is sound and whose written record is thin — disproportionately, those working in a second language, and those in roles where recording practice is weak. NC-S3.3's peer review and the adjustments in NC-23b partially offset this. They do not remove it, and this specification supplies no measured estimate of the effect size, because none exists.

**10.6 The stages assume a 2026 competency boundary.** The progression presumes that Evaluate, Judge, Intervene, and Design remain human. If AI systems come to perform reliable evaluation against a stated standard, Evaluate is absorbed as *perform* was, and the ladder shifts up by one. CARE states that the six competencies are a snapshot rather than a permanent boundary; this progression inherits that impermanence and has no mechanism for detecting when it has been crossed.

**10.7 Terminality of Design is unexamined.** §3.5 asserts no stage above Design. No evidence supports that, and §7.1's comparison shows the classical model terminating in an epistemically opposite place — which is at least a reason to wonder whether a further stage exists.

**10.8 The evidence shows what a person can do, not what they usually do.** People take more care when they know they are being assessed. Evidence from everyday work would be closer to habit, and this specification does not use it. Its evidence comes only from walkthroughs and exercises, and for Intervene and Design that means simulated runs. How well those stand in for live work is unmeasured. Giving up everyday evidence is the cost of keeping the audit trail honest. A deployment learns about everyday oversight from the loop as a whole (NC-12), not from its members one by one.

**10.9 A manager can still get round §4.7.** The controls bind the systems. They do not bind what people remember or infer. The ways left open are:

- **Private notes.** Someone who works beside a person can keep a tally of the events §4.7 lists, such as approvals or halts. The tally is then a log of those events, so NC-22 forbids using it. No system can refuse it.
- **The answer itself.** The answer given under NC-24 may not be an input to dismissal. Losing an authority is still visible, and a deployment can end a role that depended on it for reasons it gives as its own. This is the largest gap. Attaching an authority to every role widens it.
- **What the answer gives away.** "May hold alone" tells the manager that the person reached the stage the authority requires. For Trust Plane authority that stage is Design. A corrected answer may suggest that the first one was contested.
- **What the answer leaves out.** A manager is not told that an answer is contested, so a manager may rely on a disputed answer without knowing it.
- **One action at a time.** Requests about single actions can add up to a history. NC-24 has the custodian look for this, and a patient requester may not be noticed.
- **Asking the person.** NC-18 gives the person their file, so a manager can ask to see it. NC-24 forbids asking. A person who depends on the manager may not feel able to refuse.
- **Other data.** Work data that does not record the events in §4.7 lies outside this specification. It can be used to manage people, and it may hint at how someone oversees.
- **A compliant custodian, or a rebuilt system.** The organisation appoints the one and owns the other. This specification can withdraw the claim of conformance. It cannot stop the owner.
- **Extreme and very small figures.** A loop that approves everything has members who each approve everything, whatever its size. In a loop of one, testing the loop is testing the person.

Outside NC-Audited, a deployment reports its own breaches, so an undetected one looks the same as none.

**10.10 The design rests on a reading of GP-27.** This design assumes that evidence gathered openly for assessment is not a governance record under GP-27. If every standing measure of a person is refused, placements fail too. The Foundation has adopted this reading. A reader who rejects it should not use the placement scheme.

---

## 11. Misuse considerations

**11.1 A stage map is also a redundancy map.** CARE's Mirror Thesis is explicit that the same diagnostic which reveals human value can be used to identify roles for elimination. This specification sharpens that diagnostic: it produces a dated, evidenced, per-person record of where each person sits on an oversight ladder, which is exactly the artefact a headcount exercise would want.

What this document does about it: NC-17 forbids representing a placement as a measure of a person's overall value or as a validated performance predictor, because it is neither; NC-18 and NC-18a give the assessed person access and a contest route; NC-9 and NC-10 make placements lapse and move, so that no placement becomes a permanent label; NC-4 stops the instrument from being pointed down an org chart. §4.7 also refuses the headcount use directly: no assessment without a named authority (NC-21), no stage or result to the manager (NC-24), and no conformance claim while a decision that used one stands (NC-26).

What this document cannot do: it cannot prevent a deployment from using placement data for adverse decisions. It can say that a deployment doing so does not conform, and §10.9 lists the ways round. How an organization manages its workforce remains its own decision (§1.2). The CARE Core Thesis names three safeguards against this misuse: worker consent, data transparency, and democratic governance of how the diagnostic is configured. NC-23a, NC-18 and NC-2a each answer one of them, in part. The people assessed are consulted on the instrument and do not decide it. Agreement can be withdrawn only until a placement is made.

**11.2 Assessment capture.** An instrument assessed by the same management chain whose authority NC-14 constrains has an obvious conflict: the person who most needs a Design placement may be the person who signs off the placements. NC-24 requires an assessor from outside that chain at every level that places people, and NC-18b requires someone else to decide a contest. NC-Audited (§9.3) is the only **level** at which anyone independent checks that this happened. NC-14b does not resolve the conflict, but it does deny it cover at every level: a chain that keeps its own members in standing accompaniment must state how many, and must say which of those arrangements are consecutive.

**11.3 Laundering the evidence status.** The likeliest misuse is not malicious. A model this legible gets cited, then cited at second hand, and the §8 caveat falls away in transit. NC-16 attaches the caveat to every external representation precisely because that decay is the default.

---

## 12. References

- Dreyfus, S.E. and Dreyfus, H.L. (1980). *A Five-Stage Model of the Mental Activities Involved in Directed Skill Acquisition*. Operations Research Center, University of California, Berkeley. Report ORC 80-2, February 1980.
- Dreyfus, S.E. (2004). "The Five-Stage Model of Adult Skill Acquisition." *Bulletin of Science, Technology & Society*, 24(3), 177–181.
- Polanyi, M. (1966). *The Tacit Dimension*. Doubleday.
- Haidt, J. (2001). "The emotional dog and its rational tail: A social intuitionist approach to moral judgment." *Psychological Review*, 108(4), 814–834.
- Autor, D. (2015). "Why Are There Still So Many Jobs? The History and Future of Workplace Automation." *Journal of Economic Perspectives*, 29(3), 3–30.
- OECD (2019). *OECD Learning Compass 2030*. Concept note.
- World Economic Forum (2023). *Future of Jobs Report 2023*.
- RFC 2119; RFC 8174.
- Hong, J. (2026a). *CARE: A Core Thesis*, v2.2.2. Terrene Foundation. <https://github.com/terrene-foundation/publications/blob/main/CARE-Core-Thesis.md>
- Hong, J. (2026b). *EATP: A Core Thesis*, v2.3.2. Terrene Foundation. Trust postures and conformance levels. <https://github.com/terrene-foundation/publications/blob/main/EATP-Core-Thesis.md>
- Hong, J. (2026f). *PACT: A Core Thesis*, v1.0.2. Terrene Foundation. D/T/R accountability grammar and operating envelopes. <https://github.com/terrene-foundation/publications/blob/main/PACT-Core-Thesis.md>
- Hong, J. (2026g). *The Expert Corpus: From Decision to Control*, v1.2. Terrene Foundation. GP-27 in this document is its Principle 27. <https://github.com/terrene-foundation/publications/blob/main/Expert-Corpus.md>

---

## Appendix A — What could not be made assessable without inventing evidence

Each item below was considered as an indicator or a requirement and **excluded**, because making it assessable would have required the Foundation to state a number, a threshold, or a relationship it has no basis for. They are recorded rather than quietly dropped.

**A.1 — Every threshold and rate band.** Detection rates (NC-S2.2), false-positive bands (NC-S2.3), intervention-rate bands (NC-S4), assessment-window length, and placement expiry period (NC-9). *No calibrated value exists for any of them.* This specification supplies **no RECOMMENDED defaults**, deliberately: a default published by a standards body becomes the de-facto value within one adoption cycle, and an uncalibrated de-facto value is worse than an explicit absence. NC-13 requires the deployment to pre-register its own; §10.1 states the cost, which is that placements do not compare across deployments. **This is the single largest open item, and it is what pilot programmes would close.**

**A.2 — "Do colleagues trust this person's judgment?"** The unpublished source material proposes peer trust assessment and 360-degree instruments. Excluded as an indicator: instruments of this class raise reliability questions this document has not resolved, and specifying one would mean the Foundation endorsing a psychometric it has not evaluated. What survives is narrower and checkable — NC-S3.3 asks peers whether the **reasoning** is within the range of the reasonable, which is a judgement about an artefact, not a rating of a person.

**A.3 — Relationship-quality metrics.** The unpublished source material proposes measuring client retention and satisfaction, and crediting them to the human relationship. Excluded outright: the attribution is not identifiable from any record a deployment holds. Retention is jointly caused, and no counterfactual is available. An indicator that cannot be evidenced is not an indicator.

**A.4 — The refinement loop, as an individual criterion.** The proposition that observing AI execution sharpens human judgment is a population-level claim requiring a matched comparison (C4). It cannot be observed in one person's records, because the counterfactual person who did not observe does not exist. Retained as a hypothesis under NC-20; excluded from §3.

**A.5 — Cross-organization comparability and any index score.** Would require calibrated thresholds (A.1) plus a demonstration that the instrument means the same thing in two organizations. Neither exists. Forbidden by NC-19 rather than left open, so that the absence is not filled by a vendor.

**A.6 — Emotional Intelligence and Cultural Navigation.** Two of CARE's six competencies. No indicator was written for either, because every candidate indicator turned on articulation, register, or norms that differ across cultures and languages — the instrument would have measured cultural proximity to the assessor. §10.5 records the residual form of this problem in the indicators that were kept.

**A.7 — Separability of Judge and Intervene.** §3 treats them as distinct stages with distinct indicators. Whether assessors can actually distinguish them, or whether the indicators covary completely, is unmeasured — R4 in §8.3. If they do not separate, this is a four-stage progression and the document needs amendment, not annotation.
