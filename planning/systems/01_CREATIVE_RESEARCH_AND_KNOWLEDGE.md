# System 01 — Creative Research & Knowledge Management

**Status:** Core design approved by owner; general vs. account-specific file organization remains open; shared access from the cloud runtime is required.

### Purpose
Maintain a centralized, evolving body of creative knowledge reflecting the owner's taste and understanding of engaging short-form content. Provide guidance for the owner’s candidate selection, creative direction, editing and quality review. System 02 discovery may suggest candidates but does not independently approve or subjectively reject them. This is a human-led process, not an autonomous research subsystem.

### Workflow
1. Owner gathers reference videos, screenshots, clips, advice or notes, using permitted materials.
2. Owner identifies what they like, dislike, find engaging or want to explore.
3. Owner discusses references and observations with an LLM, which assists in articulation, questioning assumptions and analysis of accessible evidence.
4. LLM drafts a concise set of conclusions and proposed changes, distinguishing owner preferences from untested ideas and observations.
5. Owner approves the useful conclusions; update the creative knowledge document, retaining relevant reference links or notes where useful.
6. When a conclusion changes production behavior, propose corresponding SOP or template revisions for approval. Translate repeatable approved guidance into executable engine settings, templates or code where practical; routine production should not need an LLM to reinterpret the same prose for every clip. Preserve prior decisions and update conflicting guidance rather than blindly appending contradictions.

### Reusable reference analysis
When useful, preserve timestamped transcript, visual observations and other structured analysis linked to the reference and analysis method/settings. Reuse it for subsequent discussions rather than repeatedly analyzing unchanged media; refresh only when inputs/settings change or quality requires it. Mark uncertainty and distinguish observed features from owner-approved preferences. Investigate suitable audiovisual models and frame/transcript approaches; use only approved providers and permitted media. No provider selected. Analysis is not itself approved creative guidance.

### Knowledge categories (expandable, not separate subsystems)
Content selection; hooks; clip structure and payoff; pacing; visual layout and effects; captions; audio; owner preferences; relevant trends and ideas to test; mistakes to avoid.

### Responsibilities and interfaces
| Field | Specification |
|---|---|
| Operator | Owner |
| LLM role | Collaborative discussion, analysis, summarization and documentation |
| Trigger | Owner initiates a creative research or improvement session |
| Inputs | Reference material, observations, likes/dislikes, feedback and optionally analytics |
| Outputs | Approved creative knowledge updates; proposed SOP/template revisions; optional experiment ideas |
| Consumers | Owner-led candidate selection, creative direction, video editing, quality review |
| Storage | Markdown files and a reference folder initially |
| Automation | No autonomous research agents, scheduled research or automated knowledge synthesis required |
| Independent creative research | Optional when explicitly requested by owner; proactive technical tool research is distinct and permitted under project guardrails |
| Approval | Owner approves creative knowledge updates and permanent production changes |
| Failure handling | If a reference is inaccessible or evidence insufficient, disclose it and use the owner's observations or request accessible material; do not invent findings |

### Knowledge vs. SOP vs. template
- **Knowledge:** what the owner believes, prefers, has observed or wants to explore, with relevant reasoning and references.
- **SOP:** actionable directions and standards the production process must follow.
- **Template:** reusable settings or executable implementation of an approved editing style, when appropriate.

Example (illustrative, not an approved editing rule): a discussion identifies a preference for restrained captions; the knowledge file records why, the SOP defines when emphasis is appropriate, and the template implements approved typography and positioning.

### Proposed operational file organization (not finalized)
```text
Creative/
  CREATIVE_KNOWLEDGE.md
  REFERENCES/
  EXPERIMENTS.md       # optional if useful
SOPs/
  CANDIDATE_REVIEW.md  # provisional; human selection, not an AI scoring SOP
  VIDEO_EDITING.md      # provisional; production and review guidance
  # Add task- or style-specific files/subfolders only when useful.
Templates/
```
Keep the initial format simple. The owner approved modular SOP files/subfolders when they improve retrieval or execution; no mandatory taxonomy by clip type. The integrated MVP Stage 03 production workflow consumes the relevant guidance. Start with one set of guidance for the initial account; separate shared and account-specific guidance when justified. Exact organization remains open at implementation. Version-controlled text and approved references must be accessible to the cloud runtime across sessions and owner devices; private media stays in protected storage. These are proposed production files, not the planning documents in this package.

### Acceptance criteria
- The owner can initiate a discussion and turn approved conclusions into durable knowledge without requiring independent agents.
- The LLM preserves the owner's creative judgment, distinguishes untested ideas from approved requirements and does not invent inaccessible reference details.
- Relevant approved changes are reflected in SOPs/templates where appropriate, without leaving conflicting instructions.
- Downstream workflows can retrieve the applicable current guidance without needing the entire chat history; supported repeatable styles execute through approved versioned engine configurations without repeated general-purpose LLM reasoning.
- One-off feedback does not silently become a permanent production rule.

### Deliberately excluded
Autonomous creative discovery, automatic research scheduling, research subagent hierarchies, independent synthesis systems and unapproved creative strategy changes.

## Related records
- [Project Blueprint](../PROJECT_BLUEPRINT.md)
- [Decision Log](../DECISION_LOG.md) — D003–D005, D010–D013, D015, D018.
