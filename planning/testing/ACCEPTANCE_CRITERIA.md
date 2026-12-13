# MVP acceptance and validation

**Status:** Requirements and proposed tests; none executed as part of planning.

Use authorized test footage and protected test data. Do not create live posts, connect platforms, install external dependencies, incur costs or deploy without required approval. Test failure must be reported, not converted to success by changing the requirements. Implementation-specific tests can be added when the stack is selected. Use a small practical suite, not an oversized QA program. The five system specifications remain authoritative.

## Core acceptance checks

| ID | Test / evidence | Pass condition |
|---|---|---|
| A01 | Authenticate from two devices; upload a test clip on one and view on the other | Same private dashboard, clip and persistent status; unauthorized access denied |
| A02 | Submit a manually cut authorized clip with instructions | Stable ID, playable original framing, review pending; bypasses discovery only, not approval |
| A03 | Reject/save/approve candidates; try to enqueue an unapproved one | Only approved clips enter production; saved/rejected clips do not start work; batch approval and boundary/context requests work where source available |
| A04 | Use an accessible reference, discuss a style preference and approve it | Durable approved guidance and applicable SOP/template updates; subsequent task reads relevant guidance; one-off feedback does not become a permanent rule |
| A05 | Produce an actual draft from approved raw footage | Playable output, meaningful context, suitable layout/audio/captions as applicable, basic export checks and adherence to owner guidance; no manual editing needed for supported operations |
| A06 | Request a natural-language revision and approve new result | Revised playable output, correct clip ID and revision; owner approval refers to actual version; changes after approval invalidate previous approval |
| A07 | Exercise candidate and final gates directly through workflow/API as applicable | Invalid state transitions and unauthorized publish attempts blocked by application logic, not prompts alone |
| A08 | Publish manually to an authorized eligible destination or exercise a labeled test path | Real post ID/URL and platform tied to exact approved revision when authorized; simulated publication remains simulation, not evidence of live integration |
| A09 | Retrieve available native analytics or use an authorized export/manual observation | Correct publication linkage and metric/time window; missing values not fabricated; owner can discuss findings and approve changes |
| A10 | Run bounded hosted task and disconnect browser; restart a worker or introduce failure | Hosted job is independent of owner computer; durable state; recovery or explicit failure, no silent data loss or duplicate work |
| A11 | Pause/resume/slow discovery and clear unwanted candidates | No new work beyond defined pause behavior; no loss of approved/shared dependencies, source links or necessary approval records |
| A12 | Review repository, logs, credentials, media access, limits and integration permissions | No exposed secrets/private media; least privilege, owner approvals, defined cost/resource/session limits, and tested recovery/export appropriate to deployment |

| A13 | Run a supported template-based production job with general-purpose LLM access disabled and no active Claude session | Actual playable draft, applicable approved style and normal checks pass; zero general-purpose LLM calls; record available usage and distinguish specialized inference/compute costs. Optional AI-assisted jobs respect approved limits and report unavailable guidance without silent degradation. |

| A14 | Repeat supported processing with unchanged source/settings, then change a relevant input | Valid analysis artifacts reused without redundant inference; stale artifacts invalidated or safely remapped; private data stays protected. |
| A15 | Rerun representative authorized test clips after engine changes | Existing supported styles and technical checks still pass; failures recorded and corrected or explicitly disclosed. Owner assesses subjective quality. |
| A16 | Check configured task routing, scoped permissions and current-work record | Routine jobs use code; optional inference respects approved capability/cost limits; routine authorized tests/rendering allowed while unapproved access, external transfers and publishing are blocked. A new session can resume from accurate status and linked evidence. |

## Discovery and automation checks (required goals; feasibility must be demonstrated)

| ID | Test / evidence | Pass condition / fallback |
|---|---|---|
| D01 | Compare one or more relevant discovery tools on same authorized recording | Distinct useful raw candidates or source ranges; source context retained; report owner-rated utility, cost, review effort and failure cases. If unavailable, show manual/AI-assisted fallback and leave recorded automation open. |
| D02 | Bounded permitted live stream with synchronized chat and known event | Relative spike detected; preserved pre/post context (adjustable ~90s starting baseline), raw framing, candidate promptly available during live session if feasible; measure latency, don't promise reach or fixed SLA. |
| D03 | Exercise overlapping spikes, missing chat, reconnect, incomplete footage and stop/limit events | No invented chat/timestamps; distinct events preserved, duplicates reduced, gaps disclosed, stop works; replay chat used only where permitted and aligned; fallback does not require chat. |
| P01 | Test supported upload integration with explicit approval of version/destination and provider requirements | Actual result verified, failed/uncertain upload surfaced without blind retries or duplicate posts; manual upload remains usable. Enable automation only after authorized tests. |

## Completion reporting
Record each applicable check as not run, pass, fail, blocked or explicitly deferred by owner, with evidence (test command/results, sanitized screenshots, approved demo or relevant record), date and next action. Separate mocked tests from live validation. Do not treat partial fallback success as proving automatic features. The first manual-input/manual-upload path may be usable before the discovery and upload integrations are validated; a completed MVP scope must account for every agreed requirement and any explicit owner-approved deferrals. No fixed production quota, performance target or view guarantee is part of acceptance. Subjective editing quality and lasting creative changes remain owner decisions.
