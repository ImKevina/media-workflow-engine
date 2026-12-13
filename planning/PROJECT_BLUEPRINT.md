# Intelligent media automation — project blueprint

Status: requirements and handoff prepared; no verified implementation. Descriptive title only; repository rename remains undecided. Git is the history, not manual project version numbers.

## Mission and scope
Build a cloud-hosted, human-directed short-form media production platform for one account first. The owner defines creative standards, selects interesting source moments and approves finished outputs. Software handles repetitive execution. Start with a usable manual-input production loop, then deliver recorded and opt-in live discovery and supported upload automation where feasible. Start with one editorial account/workflow, with one eligible destination account per chosen platform where appropriate; do not assume all platforms are connected. Monetization and autonomous creative research are out of scope; continuous creator/trend monitoring, predictive virality, multi-account scaling and advanced reporting are optional later work, not MVP prerequisites. No fixed daily clip quota; bounded resources and owner stop controls are required.

## One workflow, not five products

```text
Owner references + feedback -> approved guidance and executable template
                                         |
Manual file/range ----+                  v
Recorded discovery ---+-> shared candidate -> owner approves source envelope
Live discovery -------+                         |
                                                v
                                     hosted internal engine -> draft
                                                ^               |
                                                |-- revisions --+
                                                                v
                                     owner approves exact export/destinations
                                                                |
                                         manual/supported upload -> post record
                                                                |
                                     native analytics -> owner-led feedback
```

One clip identity and one operational record chain connect source, candidate, production jobs, drafts, approval and publication. Use references to source ranges and existing artifacts rather than mandatory copies at each stage. Materialize a standalone clip only when playback, source expiry, processing or delivery requires it; preserve authorized source context for approved work. The two approvals remain explicit and enforced by application logic. Source submission and candidate approval may share one deliberate action when the owner has already reviewed the exact source revision and allowed time range (the approved source envelope); intake alone never approves. Trim, cut or restore material within that envelope without reapproving the candidate; changing the approved envelope/source revision, or using footage outside it, requires explicit reapproval. Source rights are a separate precondition, not granted by clicking approve. Each publication approval binds the exact export, destination account and applicable publication details. Unchanged destination approvals and past publication records remain intact; a modified export or new/changed destination/details needs its own approval.

## Shared engineering rules
- **Own production.** All cuts, crops, captions, typography, layouts, effects, audio treatment, rendering and export formatting execute in our own scripted engine on approved hosted compute. Reuse approved installable libraries, frameworks, codecs and CLI utilities; no external editor/rendering API, subscription, account or vendor-edited output. Discovery providers may supply raw footage or timestamps, never the production edit. Optional specialized transcription, vision or audiovisual analysis supplies data, not rendered edits. Hosting, source access and publication are separate integration categories.
- **Code first.** Routine supported jobs run with zero general-purpose LLM calls and no active Claude session. Use a simple task-specific configuration and optional bounded AI only where evidence shows value. Do not build a routing agent, model gateway, permanent AI runtime or agent hierarchy by default. Reuse transcripts and other useful analysis keyed to source and relevant settings; regenerate or safely remap only when necessary. Use one validated, data-only production recipe (source identity/envelope, edit ranges, template identity and parameters, export settings) for local tests and hosted jobs; record the resolved inputs and exact output identity, not a generated script per clip. Use deterministic checks and a small representative regression suite; optional independent AI review never replaces the owner.
- **One application by default.** A minimal authenticated web app with durable shared state, private media and hosted background execution is the target. Start with one application codebase and a worker role (or equivalent managed execution); the web process and worker need not share a process. Distinguish candidate review records, finite processing jobs and bounded live sessions; reuse one durable state store, not one blocking FIFO that lets a live session starve approved renders. Prefer on-demand or idle-aware processing where practical. Do not require separate services for each system, a dedicated broker, workflow platform or GPU fleet. Expand only for demonstrated need. Local prototypes are allowed; the first usable operational workflow must be hosted and independent of personal computers.
- **One source of truth per concern.** Runtime records hold clip state; approved template/config holds executable style; a short creative note explains intent and exceptions; SOPs only where an actual repeatable procedure needs human-readable guidance. Git holds code, documentation and configuration history; the decision log holds rationale, status file current progress. Never store secrets, private media, generated artifacts or live runtime state in Git. Do not mirror every conversation, invent missing observations or duplicate analytics.
- **Approval and safety.** Use only authorized footage, permitted access methods and eligible accounts. The owner approves lasting creative changes, consequential scope/cost decisions, new external dependency execution/installation, account connections, expanded access, external data sharing, spending and deployment. Review provenance, license, data flows and permissions first; isolate tests and protect credentials. Routine documented operations may execute under explicit narrow preapproval. No bypass of access or permission controls. Define cost, storage, concurrency and stop limits before unattended work; report failures and unknown publication outcomes, never claim untested success.
- **Build the smallest useful path.** Claude Code is the intended development collaborator, not the production runtime. Select and prove the internal toolchain first, using a portable local entry point or approved scratch environment; postpone the full hosting stack decision until the proof supplies real constraints. Check risky later integration access early in parallel. Technical research should resolve only dependencies needed for the next working slice. Avoid optimizing hypothetical problems. Preserve later goals and record any blocked or owner-deferred requirements explicitly.

## Authoritative detail and navigation
| File | Responsibility |
|---|---|
| [System 01](systems/01_CREATIVE_RESEARCH_AND_KNOWLEDGE.md) | Creative standards and reusable templates |
| [System 02](systems/02_CONTENT_DISCOVERY_AND_SELECTION.md) | Intake, discovery and candidate selection |
| [System 03](systems/03_VIDEO_PRODUCTION_AND_REVIEW.md) | Internal engine, revisions and technical review |
| [System 04](systems/04_PUBLISHING_AND_ANALYTICS.md) | Approved publication and native analytics |
| [System 05](systems/05_INFRASTRUCTURE_AND_ORCHESTRATION.md) | Shared cloud application, state and security implementation |
| [Roadmap](roadmap/IMPLEMENTATION_ROADMAP.md) | Build order and research priorities |
| [Acceptance checks](testing/ACCEPTANCE_CRITERIA.md) | Evidence of actual functionality |
| [Decision log](DECISION_LOG.md) | Rationale and historical decisions; newer explicit decisions supersede conflicting older ones |
| [Project status](PROJECT_STATUS.md) | Current work, blockers and next action |
| [Research notes](research/AI_WORKFLOW_RESEARCH.md) | Evidence and optional research leads |
| [Endgame](roadmap/ENDGAME_VISION.md) | Deferred possibilities, not active requirements |

`CLAUDE.md` is the standing assistant index; `HANDOFF_PROMPT.md` starts the first session. Do not copy these specifications into a new PRD. Systems are responsibility boundaries, not service boundaries. No provider, dependency, runtime budget or integration is selected or authorized here.

## File maintenance
Keep the existing planning documents; create operational directories, code, SOPs and research notes only when a real file is needed. Existing paths such as `Creative/`, `SOPs/` and `Templates/` remain available conventions, not mandatory empty scaffolding. Store runtime assets in protected shared storage, not a source-tree media hierarchy. Maintain Git as canonical history, concise lowercase commit summaries and descriptive bodies; keep functional draft/artifact/dependency identifiers. For delivered file changes, report exact relative paths, additions/modifications/moves/deletions, unchanged files, complete tree, rationale, tests and baseline limitations. Never overwrite unrelated owner changes. Historical handoff snapshots remain historical.
