# AI Clipping Production System — Project Blueprint

**Status:** MVP planning complete; implementation not started | **Updated:** 2026-12-13

This is the living project-level design specification and index of individual system specifications. It records the current agreed direction; the linked roadmap and acceptance criteria guide implementation. Detailed system requirements live in their linked specifications; approved cross-system requirements live here. No development or technology commitments are authorized by this document alone. Monetization is outside the current planning scope.

## 00 — Project vision, requirements and principles

**Status:** Established; details may be refined as dependencies become clear.

### Objective
Build a human-directed, AI-assisted short-form clipping production system, initially for one account. Reduce repetitive work involved in discovering useful moments, selecting footage, editing, preparing and reviewing videos, and collecting analytics. The owner provides creative direction, critiques, approvals and decisions; AI and software perform repeatable work. The system should support on-demand execution and, eventually, scheduled or event-triggered draft production, with manual publishing available as a fallback.

### Design principles
- Human-led creativity: the owner's taste, observations and judgments guide the content system. AI can assist with discussion, analysis and application of approved preferences, not independently redefine them.
- Simplicity first: introduce agents, subagents, scripts, integrations and infrastructure only when they serve a clear need.
- Build or integrate: evaluate external tools for any procedure where they could meet requirements. Do not arbitrarily limit vendors to one role; preserve control of creative standards and the ability to replace tools where practical.
- Script-first, AI-assisted automation: minimizing avoidable general-purpose LLM usage is a core MVP priority across recurring operations. Prefer reusable executable code, templates, configuration and supported integrations; use bounded AI calls where semantic judgment adds material value. Routine supported video production must operate without a live Claude session or general-purpose LLM calls. Preserve quality and owner approvals; see Stage 03 for the engine contract.
- AI usage and context efficiency: route tasks by capability, measured quality and cost using simple configuration; use code first and avoid mandatory per-clip general-purpose LLM calls. Reuse versioned analysis artifacts, maintain `PROJECT_STATUS.md`, review recurring inference for reusable code/skills, and validate engine changes on representative test footage. Use scripted checks by default and optional independent AI evaluation where justified. Preapprove only bounded safe operations; existing approval and security gates remain. See Stages 01, 03, 05 and acceptance tests.
- Standardization: use repeatable SOPs and reusable editing templates. Document approved feedback so improvements persist.
- Separate discovery and production responsibilities: raw candidate footage or source timestamps are needed before custom creative decisions and editing; optional vendor editing capabilities may still be evaluated.
- Evidence-based improvement: compare content performance and human feedback; distinguish observations from hypotheses and avoid premature conclusions. No AI model training is planned.
- Oversight: require owner approval before publication and significant permanent creative changes. Routine execution may become more automated as reliability improves.
- Practical development: use detailed modular requirements and flexible milestones; validate a simple end-to-end path early, combine related work as appropriate, and test material capabilities. Avoid rigid process or premature optimization. Report failures rather than inventing successful results.
- Rights and privacy: use authorized footage, respect applicable platform terms and access restrictions, protect credentials and avoid unnecessary personal data.
- Design for expansion without building multi-account or indiscriminate monitoring prematurely. Cloud-first infrastructure is required from the initial MVP; live discovery remains opt-in during approved stream sessions, not continuous monitoring of all creators.

- Extensible toolkit: Claude may proactively investigate and propose tools, MCP integrations, plugins, skills and open-source software, and suggest reusable custom skills or small tools. Evaluate existing solutions before building. Research is permitted; new external code installation/execution, permissions, spending and external data sharing require owner approval and security review. Keep credentials out of repositories and untrusted tools. See Stage 03 for guardrails.
- MVP first: prove a complete usable workflow before adding advanced automation or specialized agents. Preserve the endgame vision as reference, not an implementation mandate.

### Scope
**Initial target:** one account; reference-driven creative development; authorized footage; raw highlight discovery (recordings and opt-in live sessions); owner selection; scripted video creation with optional AI assistance; technical checks and human review; manual or supported approved publishing, with early upload automation a priority when feasible; native creator analytics and human-led iteration; a simple authenticated cloud-hosted dashboard, shared persistent storage and workflow state accessible from the owner’s computers.

**Later, subject to validation:** additional scheduling or event-triggered processing, dashboard enhancements, further publishing automation, additional accounts, automated trend monitoring and proactive highlight prediction. No fixed production quota; process owner-approved candidates within resource limits.

**Not currently required:** autonomous creative research agents, 24/7 AI reasoning, proprietary video-understanding model training, model fine-tuning, unnecessarily complex infrastructure or databases, monetization integrations.

### High-level workflow (provisional component boundaries)
Human + LLM creative discussion → approved creative knowledge / SOPs / templates → authorized source intake (recordings, live sources or existing clips) → highlight discovery → mandatory owner candidate selection → script-first video creation engine (optional bounded AI guidance, editing, basic checks) → owner review / revision → approved publishing → analytics → human-led refinement.

Cowork is a candidate operating environment; Claude Code is a candidate development tool for custom capabilities. One primary Claude assistant with reusable skills, scripts and approved tools is the initial architecture. Cloud-first is established; the exact provider, configuration, vendors, integrations and schedules are not yet selected or tested.

## 01 — Creative Research & Knowledge Management

**Status:** Core design approved; single-account guidance is sufficient initially, with exact shared/account-specific organization open for implementation.

**Purpose:** Human-led creative research with LLM-assisted discussion, documentation and refinement of approved knowledge, SOPs and templates. No autonomous research agents are required.

**Detailed specification:** [System 01 — Creative Research & Knowledge Management](systems/01_CREATIVE_RESEARCH_AND_KNOWLEDGE.md). This is the authoritative detailed design for System 01; the blueprint retains only its summary and status.

## 02 — Content Discovery & Selection

**Status:** Core design established following owner review. Technical feasibility, tool choice, retention defaults and discovery-method selection remain open.

**Purpose:** Collect manually submitted authorized sources, generate a plentiful pool of raw candidates from recordings or live streams, and present them for mandatory human selection. Existing clips can bypass discovery. No daily production quota; maintain a plentiful pool with owner-controlled pause, slowdown and safe deletion. Preserve original raw framing. Chat-spike discovery is primarily live, with recorded replay only when permitted, available and time-aligned.

**Detailed specification:** [System 02 — Content Discovery & Selection](systems/02_CONTENT_DISCOVERY_AND_SELECTION.md). Live discovery is a planned feature, subject to permissions and technical feasibility; no tool has been selected or tested.

## MVP planning sequence

The MVP replaces the detailed sequential endgame planning path. Systems 01 and 02 retain their approved core designs. The [endgame reference](roadmap/ENDGAME_VISION.md) preserves deferred ideas. Implement the simplest usable route first; add recorded/live discovery capabilities incrementally, with manual fallback.

| ID | Topic | Status |
|---|---|---|
| 01 | Creative knowledge management | Approved |
| 02 | Content discovery and selection | Approved core design; feasibility open |
| 03 | [Video production & review](systems/03_VIDEO_PRODUCTION_AND_REVIEW.md) | Approved MVP requirements; tools untested |
| 04 | [Publishing & analytics](systems/04_PUBLISHING_AND_ANALYTICS.md) | Approved MVP requirements; integrations untested |
| 05 | [Infrastructure & orchestration](systems/05_INFRASTRUCTURE_AND_ORCHESTRATION.md) | Approved core design; provider and implementation details open |
| 06 | [Implementation & handoff](roadmap/IMPLEMENTATION_ROADMAP.md) | Approved planning direction; development not started |

### Known topics for later resolution
- Evaluate audiovisual models for reference analysis and exceptional footage; no provider, upload, subscription or integration selected. Compare against frame/transcript workflows for quality, latency, cost and data handling. External market/trend intelligence remains a discussion item; no autonomous trend system added. See [research notes](research/AI_WORKFLOW_RESEARCH.md).
- Highlight tools must be evaluated on authorized footage, useful raw clips or precise source timestamps, context preservation, reliability, integration, quality and cost. No vendor has been selected or tested in this planning package.
- Select and test the reusable video engine and approved toolchain; encode applicable SOPs in executable templates/configuration. Benchmark routine production without general-purpose LLM calls; measure optional inference and other operating costs.
- Include a simple cloud-hosted dashboard in the MVP; refine usability during implementation. Support owner-controlled discovery, candidate pool management, video playback and both approval checkpoints.
- Investigate authorized platform-specific publishing automation early; manual upload remains a non-blocking fallback. Preserve owner approval for the actual final video and intended destinations, and platform consent requirements.
- Use native creator analytics where available; only store or import metrics when useful. Choose file or lightweight database storage based on workflow needs. Maintain a persistent clip ID linked to each post, platform, and publication record; compare equivalent metrics/windows.
- Choose a minimal cloud stack with persistent media and operational state, authenticated access, background processing, cost controls and recovery. Exact folder structure, schemas, provider, runtime configuration, cost limits and validation remain implementation decisions.

## Planning documentation convention

- Keep this blueprint concise: overall scope, shared requirements, architecture, progress and links to system specifications.
- Maintain one concise Markdown specification per approved MVP stage/system in `systems/`. Include purpose, responsibilities, inputs/outputs, workflow, constraints, interfaces, acceptance criteria and open questions where applicable; avoid unnecessary sections for simple systems.
- Maintain the decision log for rationale, approved and open decisions; Git records file changes and their history. Do not duplicate detailed requirements across documents.
- After each approved design review, update affected specifications, the blueprint index and the decision log; record cross-system implications and commit coherent changes through Git. Do not maintain manual planning-package or specification revision numbers. Keep draft proposals distinct from agreed requirements.
- Operational SOPs, creative knowledge and templates are separate from planning specifications and will be established during implementation. Group SOPs under the existing `SOPs/` directory into useful files or subfolders as needs emerge (not necessarily by clip type); avoid premature taxonomy.

## Working directory convention

The planning package retains the existing root documents and `systems/` specifications. Supporting directories are provisional; research notes and acceptance documents may already exist. The operational directories remain provisional implementation conventions; actual media and runtime state belong in protected cloud storage, not Git. Creating placeholder directories does not approve an implementation or tool choice.

- `research/tool-evaluations/`: tool investigations and comparisons.
- `workflows/`, `roadmap/`, `testing/`: additional planning deliverables if needed.
- `Creative/REFERENCES/`, `SOPs/`, `Templates/`: future creative knowledge, reference material, operating procedures and reusable templates.
- `content/source/`, `content/raw/`, `content/drafts/`, `content/approved/`: future authorized footage and production artifacts.
- `analytics/`, `automation/`, `permissions/`: future performance records, implementation assets and content permissions.

With every new or revised deliverable, provide its exact relative destination and the complete current directory tree. Explicitly classify all affected files and directories as added, modified, moved, renamed or deleted; supply every new or replacement file, list affected unchanged systems, explain changes and provide a concise lowercase Git commit summary and a descriptive body. The owner maintains the canonical GitHub repository; Git commits are the source of truth for change history. Do not silently revise prior files. If the current committed baseline cannot be verified, disclose that before overwriting. Keep commit hashes or other meaningful identifiers where necessary to trace production outputs, approved artifacts, cache validity or dependency compatibility. Do not assign separate manual project or documentation version numbers. Preserve approved requirements and mark draft requirements separately. Provide a complete ZIP at useful checkpoints; include explicit directory entries so empty folders survive extraction. The local copy is updated manually by the owner, not synchronized by this chat.

## Final handoff
The approved system specifications and this blueprint are the detailed requirements. [CLAUDE.md](CLAUDE.md) is the standing instruction index, [HANDOFF_PROMPT.md](HANDOFF_PROMPT.md) is the initial onboarding request, [IMPLEMENTATION_ROADMAP.md](roadmap/IMPLEMENTATION_ROADMAP.md) provides flexible sequencing and [ACCEPTANCE_CRITERIA.md](testing/ACCEPTANCE_CRITERIA.md) provides validation checks. Do not duplicate the specifications into a separate monolithic PRD. Onboard with broad context once, then selectively retrieve relevant documents and operational evidence for each task. Maintain [PROJECT_STATUS.md](PROJECT_STATUS.md) as concise current development state, and keep durable decisions as implementation proceeds. The owner approves substantive changes and permission/cost boundaries, not every routine engineering decision. Planning completion does not mean a working deployment, chosen provider, validated integration or approved spend. All operational files and placeholder directories are subject to actual implementation needs.
