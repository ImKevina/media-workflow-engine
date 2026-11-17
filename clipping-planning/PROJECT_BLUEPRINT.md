# AI Clipping Production System — Project Blueprint

**Version:** 0.3 | **Status:** Planning in progress | **Updated:** 2026-11-16

This is the living project-level design specification and index of individual system specifications. It records the current agreed direction, not a complete implementation plan. Detailed system requirements live in their linked specifications; approved cross-system requirements live here. No development or technology commitments are authorized by this document alone. Monetization is outside the current planning scope.

## 00 — Project vision, requirements and principles

**Status:** Established; details may be refined as dependencies become clear.

### Objective
Build a human-directed, AI-assisted short-form clipping production system, initially for one account. Reduce repetitive work involved in discovering useful moments, selecting footage, editing, preparing and reviewing videos, and collecting analytics. The owner provides creative direction, critiques, approvals and decisions; AI and software perform repeatable work. The system should support on-demand execution and, eventually, scheduled draft production, with manual publishing available as a fallback.

### Design principles
- Human-led creativity: the owner's taste, observations and judgments guide the content system. AI can assist with discussion, analysis and application of approved preferences, not independently redefine them.
- Simplicity first: introduce agents, subagents, scripts, integrations and infrastructure only when they serve a clear need.
- Build or integrate: evaluate external tools for any procedure where they could meet requirements. Do not arbitrarily limit vendors to one role; preserve control of creative standards and the ability to replace tools where practical.
- Standardization: use repeatable SOPs and reusable editing templates. Document approved feedback so improvements persist.
- Separate discovery and production responsibilities: raw candidate footage or source timestamps are needed before custom creative decisions and editing; optional vendor editing capabilities may still be evaluated.
- Evidence-based improvement: compare content performance and human feedback; distinguish observations from hypotheses and avoid premature conclusions. No AI model training is planned.
- Oversight: require owner approval before publication and significant permanent creative changes. Routine execution may become more automated as reliability improves.
- Incremental development: define acceptance criteria, implement and test capabilities individually, then integrate them. Report failures rather than inventing successful results.
- Rights and privacy: use authorized footage, respect applicable platform terms and access restrictions, protect credentials and avoid unnecessary personal data.
- Design for expansion without building multi-account or always-on infrastructure prematurely.

### Scope
**Initial target:** one account; reference-driven creative development; authorized footage; raw highlight discovery; selection; AI-directed editing; technical checks and human review; manual or supported approved publishing; basic analytics and human-led iteration.

**Later, subject to validation:** scheduled daily draft production (e.g., up to three suitable videos, not a hard quota), centralized dashboard, supported publishing automation, additional accounts, automated trend monitoring and proactive highlight prediction.

**Not currently required:** autonomous creative research agents, continuous operation, proprietary video-understanding model training, model fine-tuning, complex database/cloud infrastructure, monetization integrations.

### High-level workflow (provisional component boundaries)
Human + LLM creative discussion → approved creative knowledge / SOPs / templates → authorized source footage → highlight discovery and selection → creative direction → video editing and production → technical checks → owner review / revision → approved publishing → analytics → human-led refinement.

Cowork is a candidate operating environment; Claude Code is a candidate development tool for custom capabilities. The exact configuration, vendors, integrations, schedules and runtime are not yet selected or tested.

## 01 — Creative Research & Knowledge Management

**Status:** Core design approved; general versus account-specific organization deferred to System 08.

**Purpose:** Human-led creative research with LLM-assisted discussion, documentation and refinement of approved knowledge, SOPs and templates. No autonomous research agents are required.

**Detailed specification:** [System 01 — Creative Research & Knowledge Management](systems/01_CREATIVE_RESEARCH_AND_KNOWLEDGE.md). This is the authoritative detailed design for System 01; the blueprint retains only its summary and status.

## 02–11 — Remaining planning sequence

These are planning topics, not approved detailed specifications. Boundaries may be merged or revised to avoid unnecessary complexity.

| ID | Topic | Status |
|---|---|---|
| 02 | Content discovery & selection | Next; not started |
| 03 | Creative direction | Pending |
| 04 | Video editing & production | Pending |
| 05 | Quality assurance & review | Pending |
| 06 | Publishing & distribution | Pending |
| 07 | Analytics & improvement | Pending |
| 08 | Project infrastructure | Pending |
| 09 | Orchestration & management | Pending |
| 10 | Technology & Claude configuration | Pending |
| 11 | Implementation & handoff | Pending |

### Known topics for later resolution
- Highlight tools must be evaluated on authorized footage, useful raw clips or precise source timestamps, context preservation, reliability, integration, quality and cost. No vendor has been selected or tested in this planning package.
- Determine how editing is executed according to owner-approved SOPs, whether through external software, custom code or both.
- Design a simple review workflow before deciding whether a dedicated dashboard is needed initially.
- Determine platform-specific approved publishing methods; manual fallback is acceptable.
- Agree on analytics collection and comparable metrics, SOP/template versioning and feedback review.
- Design the actual project folder structure, access rules, scheduling, cost limits, validation and error recovery during their relevant stages.

## Planning documentation convention

- Keep this blueprint concise: overall scope, shared requirements, architecture, progress and links to system specifications.
- Maintain one detailed Markdown specification per approved system in `systems/`. Include purpose, responsibilities, inputs/outputs, workflow, constraints, interfaces, acceptance criteria and open questions where applicable; avoid unnecessary sections for simple systems.
- Maintain the decision log for rationale, open decisions and change history. Do not duplicate detailed requirements across documents.
- After each approved design review, update affected specifications, the blueprint index and the decision log; record cross-system implications and increment the package version. Keep draft proposals distinct from agreed requirements.
- Operational SOPs, creative knowledge and templates are separate from planning specifications and will be established during the relevant implementation stages.

## Working directory convention (v0.3)

The planning package retains the existing root documents and `systems/` specifications. Supporting directories are empty placeholders until appropriate deliverables are produced. The operational directories are provisional until System 08; creating them does not approve an implementation, tool choice, or workflow.

- `research/tool-evaluations/`: tool investigations and comparisons.
- `workflows/`, `roadmap/`, `testing/`: additional planning deliverables if needed.
- `Creative/REFERENCES/`, `SOPs/`, `Templates/`: future creative knowledge, reference material, operating procedures and reusable templates.
- `content/source/`, `content/raw/`, `content/drafts/`, `content/approved/`: future authorized footage and production artifacts.
- `analytics/`, `automation/`, `permissions/`: future performance records, implementation assets and content permissions.

With every new or revised deliverable, provide its exact relative destination and the complete current directory tree. Identify any newly created, moved or renamed items. Provide a complete ZIP at useful checkpoints; include explicit directory entries so empty folders survive extraction. The local copy is updated manually by the owner, not synchronized by this chat.

## Final handoff (planned)
Consolidate approved sections into a PRD, system/workflow design specification, tool evaluation and implementation plan, SOP and infrastructure framework, Claude configuration instructions and milestone-level acceptance tests. Avoid duplicating documents if a smaller set provides the same clarity. Explicitly identify unresolved assumptions and experiments rather than presenting them as completed decisions.
