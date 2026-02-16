IT Help Desk Ticket Resolution – Process Package
1. Project Overview

This repository contains the structured documentation and modeling artifacts for the University IT Help Desk Ticket Resolution Process (SOP v1).

The purpose of this project is to:

Translate a real operational workflow into an audit-ready Standard Operating Procedure (SOP)

Clarify roles, decision logic, and exception handling

Document AI-assisted refinement with transparency

Provide reproducible visual process models (Mermaid + BPMN)

Demonstrate version control and structured documentation practices

This documentation supports process clarity, onboarding, audit review, and continuous improvement within IT service management.

2. Repository Structure
   process-package/
│
├── README.md                 # Project documentation (this file)
├── SOP.md                    # Source-of-truth SOP (authoritative version)
├── CHANGELOG.md              # Version history and change documentation
├── glossary.md               # Data dictionary / terminology reference
│
├── diagrams/
│   ├── mermaid/
│   │   ├── process.mmd       # Mermaid source file
│   │   └── process.svg       # Generated Mermaid export
│   │
│   └── bpmn/
│       ├── process.bpmn      # BPMN source file (XML)
│       └── process.png       # Generated BPMN export
│
├── artifacts/
│   ├── screenshots/          # Redacted system screenshots
│   └── examples/             # Redacted or synthetic examples
│
└── prompt-log/
    └── week05-cli-log.md     # AI prompt and CLI evidence trail

3. Source-of-Truth vs Generated Files
Authoritative Source Files (Edit Directly)

SOP.md

glossary.md

CHANGELOG.md

diagrams/mermaid/process.mmd

diagrams/bpmn/process.bpmn

prompt-log/week05-cli-log.md

These files define the official process documentation and modeling logic.

Generated Files (Do NOT Edit Manually)

diagrams/mermaid/process.svg

diagrams/bpmn/process.png

Any exported PDFs or image derivatives

If structural changes are made, regenerate these files from their source.

4. How to Regenerate Diagrams
A. Mermaid Flowchart

Source file:
diagrams/mermaid/process.mmd

Option 1 – Mermaid CLI (Recommended)

Install Mermaid CLI (requires Node.js):
npm install -g @mermaid-js/mermaid-cli

mmdc -i diagrams/mermaid/process.mmd -o diagrams/mermaid/process.svg

mmdc -i diagrams/mermaid/process.mmd -o diagrams/mermaid/process.png

Option 2 – Mermaid Live Editor

Open https://mermaid.live

Paste contents of process.mmd

Export as SVG or PNG

Replace export in /diagrams/mermaid/

B. BPMN Diagram

Source file:
diagrams/bpmn/process.bpmn

To regenerate:

Open https://demo.bpmn.io

Upload process.bpmn

Export as PNG, SVG, or PDF

Replace process.png in the same folder

Do not manually edit raw XML unless modifying structure intentionally.

5. Versioning & Change History

All structural and documentation changes are recorded in:
CHANGELOG.md

Each entry includes:

Version number

Date

Author

Description of changes

Rationale

Example format:
## v1.1 – 2026-02-15 – Jennifer Joyce
- Clarified escalation decision gateway criteria
- Converted passive verbs to active voice in Steps 3–7
- Updated BPMN diagram to include confirmation loop

6. AI Usage & Transparency

AI tools were used for:

Initial SOP drafting (v0)

Language refinement and verb tightening

Diagram syntax validation

Audit-level clarity improvements

All AI interactions and refinement steps are documented in:
prompt-log/week05-cli-log.md

Every AI-generated suggestion was manually validated against:

The redacted transcript

Supporting screenshots

Observed workflow logic

No AI-generated steps were accepted without human verification.

7. Glossary / Data Dictionary

Key process terms, system references, status values, and role definitions are documented in:
glossary.md

This ensures:

Terminology consistency

Audit clarity

Reduced ambiguity

Alignment between SOP and diagrams

8. Supporting Artifacts

The /artifacts/ directory contains:

Redacted screenshots of ticket lifecycle steps

Redacted or synthetic examples used for demonstration

All artifacts comply with redaction requirements:

No PII

No credentials

No internal system identifiers

9. How to Safely Update This Process

When updating the SOP:

Modify SOP.md

Update CHANGELOG.md

Update diagrams if decision logic changes

Regenerate SVG/PNG exports

Update prompt-log/week05-cli-log.md if AI assistance was used

Validate glossary alignment

This ensures traceability and audit integrity.

10. Modeling Standards Applied

This process package follows:

Active voice with explicit role ownership

Clearly labeled decision gateways

Documented exception handling and rework loops

Swimlane-based BPMN modeling

Separation of source vs generated artifacts

Version-controlled change tracking

11. Reproducibility & Audit Readiness

This repository is structured to:

Allow regeneration of diagrams from source

Trace documentation evolution

Validate decision logic

Audit AI-assisted edits

Support future process refinement
