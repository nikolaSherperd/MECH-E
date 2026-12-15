# Engineering Reviews

## 1. Purpose

Engineering reviews provide formal checkpoints throughout the development lifecycle. Their purpose is to assess technical maturity, identify risks, verify that requirements are being addressed, and determine whether a project is ready to proceed to its next development phase.

Reviews must be supported by documented engineering evidence rather than informal assumptions.

This repository adopts review practices consistent with publicly documented aerospace systems engineering approaches.

## 2. Review Structure

### 2.1 System Requirements Review (SRR)

**Purpose:** Establish whether the system requirements are sufficiently defined, complete, consistent, and verifiable.

Review:
- Project objectives and intended functions.
- Stakeholder and operational requirements.
- Technical specifications.
- Performance requirements.
- Safety requirements.
- Verification methods.
- Initial technical risks.

**Exit criteria:**
- Requirements are documented.
- Requirements are measurable or verifiable.
- Major ambiguities have been resolved or recorded.
- Initial risks are identified.

### 2.2 Preliminary Design Review (PDR)

**Purpose:** Determine whether the preliminary design is sufficiently mature to proceed into detailed design.

Review:
- System architecture.
- Engineering concepts and design alternatives.
- Preliminary CAD models.
- Preliminary engineering calculations.
- Material selections.
- Manufacturing feasibility.
- Initial structural and mechanical analysis.
- Technical risks and design assumptions.

**Exit criteria:**
- A preferred design architecture has been selected.
- Major design decisions are documented.
- Preliminary calculations support the proposed design.
- Major technical risks have mitigation plans.
- Detailed design can proceed.

### 2.3 Critical Design Review (CDR)

**Purpose:** Determine whether the detailed design is sufficiently mature for manufacturing, fabrication, or assembly.

Review:
- Finalised design requirements.
- Detailed CAD models and assemblies.
- Engineering drawings.
- Geometric dimensioning and tolerancing.
- Material specifications.
- Detailed engineering calculations.
- Structural and mechanical analysis.
- Manufacturing processes.
- Bill of materials.
- Inspection and testing requirements.
- Configuration and revision status.

**Exit criteria:**
- Design requirements have appropriate verification methods.
- Drawings and manufacturing documentation are sufficiently complete.
- Engineering analyses support the design.
- Outstanding risks and actions are documented.
- The design is authorised to proceed to the next development activity.

### 2.4 Test Readiness Review (TRR)

**Purpose:** Determine whether the hardware, test equipment, procedures, personnel, and safety arrangements are ready for testing.

Review:
- Approved test plan.
- Test procedures.
- Test equipment and calibration status.
- Hardware inspection records.
- Test environment.
- Safety precautions.
- Acceptance criteria.
- Data collection methods.
- Contingency procedures.

**Exit criteria:**
- Test procedures are approved.
- Equipment is suitable for the intended tests.
- Acceptance criteria are defined.
- Safety risks are addressed.
- The test team is ready to proceed.

### 2.5 Test and Verification Review

**Purpose:** Evaluate the results of testing and determine whether the design satisfies its applicable requirements.

Review:
- Test results.
- Inspection records.
- Analysis reports.
- Requirement verification matrix.
- Deviations and nonconformances.
- Corrective actions.
- Unresolved technical risks.

**Exit criteria:**
- Verification evidence is documented.
- Failed or incomplete tests are addressed.
- Requirement status is updated.
- Remaining deviations are formally recorded.

## 3. Review Documentation

Every formal engineering review should produce:

1. Review agenda.
2. List of participants.
3. Documents and design artefacts reviewed.
4. Review findings.
5. Identified risks.
6. Action items.
7. Responsible individuals.
8. Target completion dates.
9. Review outcome.
10. Approval or authorisation record.

## 4. Review Outcomes

A review may result in one of three outcomes:

- **Approved:** The project may proceed to the next development phase.
- **Conditionally approved:** The project may proceed subject to specified actions and restrictions.
- **Not approved:** Outstanding issues must be resolved before proceeding.

The outcome and its justification must be documented.

## 5. Review Records

Review records should be stored in the relevant project documentation directory.

Recommended structure:

```text
08-documentation/
└── engineering-reviews/
    ├── SRR/
    ├── PDR/
    ├── CDR/
    ├── TRR/
    └── verification-review/
```

## 6. Applicability

Not every project requires every review stage.

The review process must be scaled according to project complexity, technical risk, safety implications, and development objectives.

A small educational shaft-design project may require a simplified design review, while a spacecraft structural assembly may require a more extensive review process.

## 7. Governing Principle

No major engineering milestone should be treated as complete without documented evidence that its applicable technical objectives and exit criteria have been satisfied.
