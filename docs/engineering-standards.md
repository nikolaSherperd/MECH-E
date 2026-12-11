# Engineering Standards and Technical Conventions

## 1. Purpose

This document establishes the engineering standards, technical conventions and reference frameworks adopted throughout this repository.

Its purpose is to promote consistency, traceability, technical accuracy and clarity across engineering projects.

## 2. Measurement Systems

The International System of Units (SI) shall be the default measurement system.

| Quantity | Unit | Symbol |
|---|---|---|
| Length | Metre | m |
| Mass | Kilogram | kg |
| Time | Second | s |
| Force | Newton | N |
| Torque | Newton-metre | N·m |
| Pressure | Pascal | Pa |
| Stress | Pascal | Pa |
| Energy | Joule | J |
| Power | Watt | W |
| Temperature | Kelvin | K |
| Angular velocity | Radian per second | rad/s |

Millimetres (mm), megapascals (MPa) and revolutions per minute (RPM) may be used where appropriate.

All calculations must identify their units.

## 3. Engineering Standards Reference

The following standards are recognised reference frameworks.

| Standard | Application |
|---|---|
| ISO 9001 | Quality management systems |
| ISO 1101 | Geometrical product specifications and geometrical tolerancing |
| ISO 2768 | General dimensional tolerances |
| ISO 286 | Limits and fits |
| ISO 12100 | Machinery safety and risk assessment |
| ASME Y14.5 | Dimensioning and tolerancing |
| ASME Y14.100 | Engineering drawing practices |

Applicable editions and amendments must be identified before using a standard for an engineering deliverable.

Listing a standard does not imply compliance or certification.

## 4. Engineering Drawings

Engineering drawings should communicate:

- Component geometry.
- Dimensions.
- Geometric tolerances where required.
- Surface texture requirements where applicable.
- Material specifications.
- Manufacturing requirements.
- Drawing identification and revision.
- Projection method and scale.

Drawings should follow an appropriate recognised technical drawing standard.

## 5. CAD Modelling Conventions

CAD models should:

- Use meaningful component names.
- Preserve parametric design intent where practical.
- Use appropriate reference geometry.
- Maintain organised assemblies.
- Avoid unnecessary geometric complexity.
- Include identifiable design revisions.

Native CAD files shall be retained as primary editable design sources.

Neutral exchange formats may be generated when required.

## 6. Material Selection

Material selection must consider:

- Mechanical properties.
- Density.
- Operating temperature.
- Corrosion resistance.
- Manufacturing compatibility.
- Availability.
- Cost.
- Service environment.

Material properties must be supported by identifiable technical references.

## 7. Engineering Calculations

Every significant engineering calculation should document:

1. Problem definition.
2. Given parameters.
3. Required quantities.
4. Assumptions.
5. Governing equations.
6. Substitution and computation.
7. Units.
8. Results.
9. Engineering interpretation.
10. Limitations.

Calculations should be independently checked where appropriate.

## 8. Simulation and Analysis

Simulation reports must identify:

- Software and version.
- Geometry and model assumptions.
- Material properties.
- Boundary conditions.
- Loading conditions.
- Mesh characteristics.
- Solver configuration.
- Results.
- Limitations and verification methods.

Simulation results must not automatically be treated as proof of physical performance.

## 9. Documentation and Configuration Control

Engineering documents should have:

- Unique identifiers where appropriate.
- Descriptive filenames.
- Revision information.
- Creation or modification dates.
- References to supporting documents.
- Clearly identified assumptions and limitations.

Significant design revisions must be recorded in the project CHANGELOG.

## 10. Standards Governance

Standards shall be selected according to the engineering discipline, project requirements and intended application.

Where multiple standards apply, their relationship and precedence must be established.

This document will be revised as the engineering portfolio develops.
