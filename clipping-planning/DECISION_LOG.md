# AI Clipping Production System — Decision Log

**Version:** 0.9 | **Updated:** 2026-11-20

This log records significant decisions and their reasons. The current blueprint and linked system specifications are authoritative for approved requirements; this file preserves rationale and unresolved items. Entries below consolidate the visible planning discussion rather than claiming an independently maintained earlier log existed.

| ID | Status | Decision / rationale |
|---|---|---|
| D001 | Agreed | Focus the current project on production, not monetization. |
| D002 | Agreed | Begin with one account and validate the workflow before scaling. |
| D003 | Agreed | Human-led creative direction; AI assists with discussion and executes approved preferences. |
| D004 | Agreed | Human-curated reference inputs and a simple Markdown creative knowledge base replace autonomous creative research/synthesis. |
| D005 | Agreed | SOPs and reusable templates preserve approved standards; feedback must be documented and applied deliberately. |
| D006 | Agreed | Use external software for any procedure when it meets requirements; avoid building redundant functionality. |
| D007 | Agreed | Highlight discovery should yield raw interesting footage or source timestamps, with creative production treated separately. This does not exclude using a vendor's editing features later. |
| D008 | Agreed | Use on-demand workflows and potentially scheduled draft production; no requirement for full 24/7 autonomy. |
| D009 | Agreed | Keep owner approval before publication; manual upload is an acceptable fallback. |
| D010 | Agreed | Use audience analytics and owner critiques for content refinement rather than model training. |
| D011 | Agreed | Folder-based persistence is sufficient initially; exact file organization remains for later design. |
| D012 | Agreed | Defer proactive viral prediction and advanced automated trend monitoring. D027 adds a narrower, opt-in live discovery exception; it detects events that have occurred, not predicts virality. |
| D013 | Agreed | System 01 core design accepted by owner after simplification. |
| D014 | Proposed | Cowork as operating environment and Claude Code for custom engineering; validate in technology/configuration planning. |
| D015 | Open | Separate general and account-specific creative guidance now, later, or simply by sections in a single file? Revisit at infrastructure design unless owner decides earlier. |
| D016 | Open | Select highlight discovery, editing, publishing and analytics tools only after evaluating fit, reliability and access. |
| D017 | Proposed | Use a living blueprint and decision log during planning. Record one approved section at a time and consolidate for final Claude handoff. |
| D018 | Proposed working convention | Maintain a separate detailed specification per system, linked from the blueprint; keep rationale in the decision log and avoid duplicated requirements. System 01 extracted unchanged in substance for v0.2. |

| D019 | Agreed | With every deliverable, show the entire current project tree and exact relative destination for each new or revised file so the owner can maintain a local copy. Provide an initial ZIP with real empty placeholder directories. |
| D020 | Provisional | Establish a lightweight supporting and operational directory skeleton now; finalize operational organization during System 08. No additional system design has been approved. |

| D021 | Agreed | GitHub is the owner-maintained canonical repository. Deliver every changed file with exact path, full tree, explicit change classification and Conventional Commits summary/body; flag cross-system changes and baseline uncertainty. |
| D022 | Agreed | Manual centralized intake for stream/video links, authorized local footage and existing clips; existing clips bypass discovery. |
| D023 | Agreed | Human candidate selection is mandatory initially. No AI subjective rejection or approval; no fixed quota. Generate plentiful distinct candidates within resource limits. |
| D024 | Agreed | Preserve setup, reaction and payoff; allow original footage retrieval and source timestamps where available. Flexible reframing was initially acceptable if source information remains recoverable; refined by D030 to preserve raw candidate framing for downstream editing. |
| D025 | Agreed baseline; tuning open | Start with 60 seconds pre-roll and 30 seconds post-roll (90 seconds total around a point event), with adjustable boundaries as needed. Test context completeness; not a rigid duration rule. |
| D026 | Open | Default unreviewed candidate retention/archive policy and automatic discovery-method selection with manual override remain open. Owner explicitly wants pause/slowdown and deletion controls (D031), but did not specify automatic expiration or method-selection defaults. |
| D027 | Agreed feature goal; implementation open | Add opt-in live highlight discovery to reduce time from event to review, alongside recording-based and manual routes. User’s second recording depicts Streamlink capture, Twitch chat counts every ten seconds, spike-triggered FFmpeg cuts and Whisper captions. Adapt only what meets the project’s requirements. Live capture/chat access, permissions, timestamps, latency, costs and quality remain untested. Do not assume public chat is accessible without auth. |
| D028 | Proposed | Use rolling footage buffer or retained authorized stream segments, relative chat spikes and configurable context; preserve source links, timing and deduplication. Initial live sessions manually started/stopped; optional approved-creator start notifications later. Preserve human candidate and final publishing approval. |

| D029 | Agreed | Relative chat activity is the signal, primarily during ongoing live streams; completed recordings may use permitted timestamp-aligned chat replay if available. Additional useful discovery funnels feed a shared candidate pool. |
| D030 | Agreed | Preserve original raw candidate framing and defer creative layouts/reframing to production, including potential split-screen context. Optional previews must not replace source footage. |
| D031 | Agreed controls; safeguards proposed | Plentiful candidates and event-driven bursts are welcome; no artificial daily cap for overload. Owner can pause, slow or clear the discovery/pool. Protect approved assets and shared dependencies when clearing; exact retention policy deferred. |
| D032 | Agreed core design; details open | System 02 core design established following owner review. Intake/review interface is conceptually accepted, mockup is not final; user friendliness to be designed in System 09. Tool feasibility, automatic discovery method selection and default archive policy remain open. Proceed to System 03 design. |

| D033 | Agreed | Pivot to an end-to-end MVP rather than completing eleven granular system designs first. Preserve endgame vision for later; retain approved Systems 01 and 02 with incremental implementation and manual fallback. |
| D034 | Agreed | Merge creative direction, editing, basic quality checks and human finished-video review into MVP Stage 03. No separate agents or routine editing-plan approval required; owner controls revisions and final approval. |
| D035 | Agreed | Organize SOPs into useful files/subfolders as needed; clip-type grouping is optional. Defer exact structure until infrastructure design or implementation. |
| D036 | Agreed | Claude should proactively investigate and propose existing tools, plugins, skills and reusable workflows beyond its native capabilities; may propose custom skills/scripts or small repositories if suitable tools are unavailable. |
| D037 | Agreed guardrails; details proposed | Review and owner approval before new external dependency/skill installation or execution, access expansion, external data sharing or spending. Protect API credentials and use least privilege, pinned dependencies and isolated testing where practical. Security measures are proposed implementation defaults, not a verified environment. |
| D038 | Open | Select and test production tools on authorized footage; initial editing styles and actual SOP contents emerge from owner references and iteration. Publishing and analytics design is next. |

| D039 | Agreed | Prioritize supported automated uploading early after the basic production loop works; use manual upload if integration is unavailable. Owner approval and platform requirements remain mandatory. |
| D040 | Agreed | Use native creator analytics where accessible; no universal analytics integration, duplicate CSV or bespoke dashboard is required. Import/store only useful data; a database is acceptable if it simplifies operation. |
| D041 | Agreed | Persistent clip identifier follows source, candidate, draft, approved output and each published post. Link performance to specific publication records and compare equivalent measurement windows. Naming/schema deferred to Stage 05. |
| D042 | Agreed | Review performance on demand with Claude; owner approves lasting creative/SOP changes. No autonomous optimization or monetization tracking in MVP. Stage 04 established; Stage 05 is next. |

| D043 | Agreed | Cloud-first hosting from the initial MVP, not a local-first operational runtime: owner uses multiple computers. Shared durable media and state; hosted jobs independent of any one device. Provider, budget and service choices remain open. |
| D044 | Agreed | Include a simple dashboard in the MVP using the Stage 05 mockup as a conceptual baseline; refine appearance and feature breadth later. |
| D045 | Agreed | One primary Claude assistant plus skills, scripts and approved integrations; specialized agents only if justified. Cowork/Code division remains a candidate, not a binding tool choice. |
| D046 | Implementation defaults / details open | Cloud access must be authenticated, media private, approval/state durable, hosted compute and spending controlled, secrets isolated and data recoverable. Use one set of creative guidance initially, with modular organization when needed; exact schema, provider, deployment and account-specific organization remain open. Historical folder/local-first proposals are superseded where inconsistent; local development and file-based persistence remain options. |
| D047 | Agreed core design | Stage 05 established; Stage 06 implementation and handoff next. No services provisioned, tools installed or spend authorized. |

| D048 | Agreed | Prefer comprehensive, high-quality modular handoff context over rigid incremental development. Keep flexible milestones, combine related work where useful and establish the manual-input production path early. Avoid premature endgame optimization. |
| D049 | Agreed | Use concise standing instructions and an initial handoff prompt with detailed requirements retrieved from organized files. Avoid unnecessary context repetition; maintain durable work progress across sessions. |
| D050 | Agreed direction; implementation open | Finalize the MVP planning package with four handoff documents: CLAUDE.md, implementation roadmap, acceptance criteria and initial handoff prompt. Begin with Claude onboarding and research, then approved implementation. Provider, tools, costs, runtime authentication and integration feasibility remain open. No execution or deployment authorized by planning. |

## Change history
- v0.9 — Completed MVP planning; added four handoff documents and updated blueprint and decision log. Retained Systems 01–05 and endgame reference unchanged. Roadmap is flexible, context is modular, and implementation/test results remain unverified.
- v0.8 — Finalized cloud-first infrastructure, dashboard and lean assistant architecture. Added Stage 05 specification; updated blueprint, decision log, Systems 01–04 and endgame reference for consistency. No cloud provider or technical stack selected or tested; no deployment or spending.
- v0.7 — Added approved Stage 04 publishing and analytics specification; prioritized early upload automation with manual fallback, native analytics, optional storage and persistent clip IDs. Updated blueprint and decision log. Systems 01–03 and endgame reference unchanged. No integrations implemented or accounts connected.
- v0.6 — Established MVP planning sequence and approved Stage 03; added endgame reference, modular SOP guidance and proactive tool research/security guardrails. Updated Systems 01 and 02 for MVP interfaces; core creative/discovery requirements unchanged. No software installed, no Git branch created.
- v0.5 — Incorporated owner review of System 02; established core design, clarified chat scope, context baseline, original framing, multiple discovery funnels and owner pool controls. Updated blueprint and decisions. System 01 unchanged; System 03 is next. No implementation or vendor selection.
- v0.4 — Added System 02 draft including live discovery; recorded already-agreed intake, human selection and no-quota requirements; clarified System 01 selection role and Git delivery conventions. Prior System 02 design is still awaiting review. No technology selected or implemented.
- v0.3 — Added empty placeholder directories and the agreed deliverable placement convention. Preserved System 01 design and existing filenames.
- v0.2 — Extracted System 01 into its own specification, retained the blueprint as the project-level index, and documented the proposed per-system maintenance convention. No new production behavior approved.
- v0.1 — Initial retrospective consolidation of System 00 and System 01. No files had previously been created for this planning record in the visible conversation. Remaining system specifications are pending.

## Maintenance convention (proposed)
At each review, record the outcome as agreed, proposed, open or superseded. Update the relevant system specification and blueprint index, append rationale for consequential changes, and increment the document version. Keep an explicit distinction between approved requirements and untested implementation assumptions.
