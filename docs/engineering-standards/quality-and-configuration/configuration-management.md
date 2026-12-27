# Configuration Management

## 1. Purpose

Configuration management establishes control over engineering artefacts throughout their development lifecycle.

It ensures that designs, drawings, calculations, software, manufacturing records and test documentation remain identifiable, consistent and traceable.

The objective is to maintain a reliable record of what was designed, approved, manufactured, tested and modified.

## 2. Configuration Items

A configuration item is an engineering artefact placed under formal identification and change control.

Configuration items may include:

- Mechanical components.
- Assemblies and subassemblies.
- CAD models.
- Engineering drawings.
- Bills of materials.
- Engineering calculations.
- Simulation models and reports.
- Embedded software and firmware.
- Manufacturing procedures.
- Inspection and test procedures.
- Verification and validation records.

Not every working file requires formal configuration control. Control should be proportional to its engineering significance.

## 3. Identification System

Each controlled engineering item should receive a unique identifier.

Recommended identification format:

`PROJECT-DISCIPLINE-ITEM-TYPE-NUMBER`

Example:

`001-MECH-PRT-0001`

Where:

| Field | Meaning |
|---|---|
| 001 | Project number |
| MECH | Engineering discipline |
| PRT | Part |
| 0001 | Sequential item number |

Recommended item-type codes:

| Code | Description |
|---|---|
| PRT | Part |
| ASM | Assembly |
| DRW | Engineering drawing |
| CAL | Engineering calculation |
| SIM | Simulation |
| DOC | Technical document |
| TST | Test procedure or record |
| SW | Software or firmware |

Identifiers must remain unique and should not be reassigned to different engineering items.

## 4. Revision Control

Controlled engineering items must have an identifiable revision.

Recommended revision scheme:

- A, B, C, D: Formal design revisions.
- 0, 1, 2: Initial and subsequent released revisions, where a project explicitly adopts numeric revisions.

A project must select one revision scheme and apply it consistently.

Revision changes must be accompanied by a description of the change and its justification.

A revision must not be changed merely because a file was opened or saved.

## 5. Configuration Status

Every controlled item should have a recorded status.

Recommended statuses:

| Status | Meaning |
|---|---|
| DRAFT | Under development |
| IN REVIEW | Submitted for engineering review |
| APPROVED | Technically approved |
| RELEASED | Authorised for its stated use |
| SUPERSEDED | Replaced by a newer revision |
| OBSOLETE | No longer authorised for use |

Approval and release are distinct: technical approval does not automatically authorise manufacturing or operational use.

## 6. Change Control

Changes to released configuration items must be documented and assessed before implementation.

A change request should identify:

- The affected configuration item.
- Its current revision.
- The proposed change.
- The reason for the change.
- Technical justification.
- Safety and risk implications.
- Effects on interfaces and dependent components.
- Effects on calculations, simulations and tests.
- Required approvals.
- Implementation and verification activities.

Approved changes must update the relevant engineering records.

## 7. Configuration Records

The project must maintain records that identify:

- Configuration item identifiers.
- Item descriptions.
- Current revisions.
- Approval status.
- Release dates.
- Change history.
- Superseded revisions.
- Applicable project and system relationships.

## 8. Configuration Audits

Configuration audits verify that engineering records accurately represent the approved design and, where applicable, the manufactured hardware.

Audits should examine:

- CAD models against engineering drawings.
- Drawings against approved requirements.
- Bills of materials against assembly configurations.
- Manufactured hardware against released documentation.
- Test records against the tested configuration.

Discrepancies must be documented and resolved.

## 9. Relationship with Version Control

Git provides revision history for repository files, but Git commits do not automatically constitute formal engineering approval or release.

The repository must distinguish between:

- Development history.
- Engineering review and approval.
- Formal release status.

Git tags may be used to identify documented engineering releases.

## 10. Applicability

Configuration management must be proportional to project complexity and risk.

Formal identification and revision control are particularly important for assemblies, manufactured components, safety-critical items and aerospace hardware.

## 11. Governing Principle

An engineering item must be identifiable, its current status must be known, and changes to its approved configuration must be traceable.
