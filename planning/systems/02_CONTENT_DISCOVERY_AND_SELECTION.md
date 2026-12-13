# System 02 — Content Discovery & Selection

**Specification revision:** 1.2 planning | **Planning package:** 0.8 | **Date:** 2026-11-20

**Status:** Core design established following owner review; implementation choices and explicitly identified open decisions remain unresolved. Cloud-first runtime direction is approved; no provider or tool has been tested or selected.

## Purpose and boundaries
Provide plentiful, distinct, potentially engaging raw clips from manually submitted authorized footage, preserving context for owner selection. Reduce manual searching, not creative control. No fixed daily production quota. Only explicitly owner-approved candidates proceed to System 03. Editing and publication remain downstream. Use suitable external software or custom tools; no vendor or stack is mandated.

## Intake and discovery modes
One centralized intake interface/queue, exposed in the MVP cloud-hosted dashboard. A prompt or direct test submission may be used during development. The earlier mockup is illustrative, not final UI design. Prefer minimal input friction and support uploading authorized files from any owner device. Accept authorized recording links, local video files, live stream links and already-cut clips, optionally with instructions. Verify source availability, recording/reuse and processing permissions, and permitted access before processing. Reject or hold restricted or unauthorized sources; no bypass of access limits. Existing clips bypass discovery but still enter human review. Preserve manual fallback if automated tools are unavailable.

| Mode | Trigger | Output |
|---|---|---|
| Recording discovery | Owner submits completed stream/video | Raw highlights or timestamps, extracted candidates with context |
| Live discovery | Owner submits and starts an approved live session | Candidate clips delivered while the stream is still running, where feasible |
| Manual clips | Owner submits an existing clip or timestamp | Candidate ready for owner review |

Recorded-video discovery may use external AI clipping software or other suitable techniques. Chat-spike detection is primarily for ongoing live sessions; use it on completed recordings only if permitted timestamped historical chat aligned with playback is available. Missing chat is not a blocker for other discovery methods. Each applicable discovery method feeds the same pool; add useful methods as warranted, without requiring all of them for initial operation. Manual extraction and AI-assisted scanning of permitted footage remain fallback options. Automatic method selection with manual override is proposed, pending review. No autonomous creator discovery, general trend monitoring or virality prediction required.

## Live discovery — requested additional feature
The second owner-provided screen recording (ScreenRecording_11-17-2026 19-17-53_1.mp4, roughly 55 seconds) visually depicts recording a stream while live (Streamlink), reading Twitch chat, counting messages in ten-second intervals, cutting around spikes (FFmpeg), and generating captions (Whisper). Its proposed advantage is reducing the delay caused by waiting for a full VOD and processing it. The recording is illustrative, not evidence of measured performance or verified cost. Captions are optional downstream, not required for raw discovery.

### Procedure requirements and proposed implementation (subject to feasibility testing)
1. Owner selects an authorized live source and explicitly starts a bounded session. In the future, an approved creator watchlist could trigger sessions on stream-start events, if desired and permitted; not a required always-on system.
2. Capture authorized footage as it arrives, using a rolling buffer or retained segments, and collect permitted timestamped aggregate chat activity. Keep chat counts rather than unnecessary chat identities or message bodies. Align stream time and chat time; account for viewer delay, reconnects and missing intervals.
3. Use a configurable interval (ten seconds is an initial test setting) and a relative activity baseline, not a fixed absolute message count, to flag unusual spikes. Merge related spikes; account for spam, raids, or ordinary activity. No LLM needs to continuously watch the stream. Use alternative discovery methods for quiet events or missing chat when feasible.
4. Retrieve context before and after the detected event (accepted starting baseline: 60 seconds pre-roll, 30 seconds post-roll, about 90 seconds total around a point event; extend or adjust boundaries as useful). Wait for the required post-roll before finalizing a candidate, preserve raw original framing, and mark incomplete footage.
5. Present candidate promptly in the same human-review queue, flagging live origin, source, event time and availability. An optional notification is proposed; no automatic approval, editing or publication before owner approval. The owner may approve, reject, save, adjust boundaries, request more context, or add instructions. Approved clips enter integrated MVP Stage 03 production, with usual final publication approval unchanged.
6. Allow the owner to pause, resume or slow discovery; stop on owner request, stream end, permission change, error or configured resource/session limit. Record interruptions and clean up buffers according to an approved retention policy. If live capture fails, use an authorized VOD or manual clip instead.

### Feasibility and technical research
- Twitch documents EventSub stream.online notifications and authenticated chat subscriptions: https://dev.twitch.tv/docs/eventsub/reference/stream and https://dev.twitch.tv/docs/chat/authenticating/ . The recording's claim of no account/token for chat is not established for official integrations. Historical chat access is separate and not assumed.
- Streamlink documents file output/recording: https://streamlink.github.io/cli.html . Evaluate on permitted sources only; this is not a guarantee of rights, platform approval or reliable capture.
- Evaluate existing live clipping services before writing custom code. Streamlink, simple statistics, FFmpeg and optionally Whisper are candidates, not commitments. Live processing requires a running worker during the session; Claude Code can build it but need not stay in the processing loop. Use a hosted worker for MVP live sessions so processing can continue when the owner’s computer disconnects; provider and automatic triggers remain open. Stop or pause sessions on owner request and enforce resource limits.
- Compare event-to-candidate latency, usable candidates per session, missed highlights, false triggers, context completeness, resource usage, and owner review workload. First-mover benefit is a hypothesis, not guaranteed views. Free software does not imply free storage, compute or network costs.

## Shared candidate extraction and review
Preserve source start/end timestamps where available, original raw framing, audio quality, setup/reaction/payoff and optional surrounding footage. Do not require vertical reframing or other creative edits in discovery; preserve source framing for downstream choices such as split-screen reaction/context layouts. An optional preview must not replace the raw candidate. Deduplicate identical or substantially overlapping detections without discarding distinct events or silently rejecting clips based on taste. Candidate record: ID, source/creator, source timestamps when available, clip path/duration, method, event marker if applicable, permission status, owner decision and clip-specific instructions. Distinguish unavailable metadata from verified values.

The owner reviews the candidate pool; no AI-driven subjective scoring or selection. Statuses: pending, approved, rejected, saved. Allow playback, boundary adjustments, requests for more available context, clip-specific instructions and batch approval. Only approved clips can reach System 03. No fixed quota; process approved clips within bounded resources. Maintain a plentiful pool, allowing event-driven bursts of valuable material; do not impose a daily candidate cap solely to prevent overload. Owner can pause/slow/resume discovery and delete or clear unwanted candidates. Destructive clearing must not silently remove approved downstream assets, source footage referenced by other clips or required permission/decision records. Default retention/archive policy and automatic discovery method selection with manual override remain open; candidate sorting by detected event time or objective signal is permissible as a proposed aid, not final selection.

## Provisional SOPs and interfaces
CONTENT_INTAKE.md; HIGHLIGHT_DISCOVERY.md (recorded and live modes); CANDIDATE_REVIEW.md. Final names and format deferred to MVP Stage 05. System 01 provides owner-led creative knowledge; MVP Stage 03 receives approved clip + instructions and may retrieve source context; MVP Stage 04 may track discovery yield and latency; MVP Stage 05 handles metadata, storage, retention, queue, optional notifications, session controls, tools and access; MVP Stage 06 sequences tests and implementation. The core discovery requirements are unchanged. Manual submission enables an end-to-end MVP before automated recorded or live discovery is validated.

## Acceptance criteria
- Accept recording, live and previously extracted inputs, and preserve manual fallback.
- Demonstrate at least one working recorded discovery method on authorized footage, if technically feasible; document failures.
- Demonstrate a bounded live session on an authorized source with suitable chat data, if feasibility permits; detect a spike, extract buffered context after post-roll, and surface a candidate before stream end. Measure latency; no unsupported SLA.
- Verify time alignment, duplicate handling, partial capture disclosure, stop controls, and resource limits; never bypass rights/authorization.
- Support owner approval, rejection, saving, boundary changes, additional-context requests where available, batch approval and clip instructions; only explicitly approved clips proceed; no fixed quota or unauthorized publication.
- Evaluate discovery tools on comparable footage using owner judgment, context preservation, output quality, integration, cost and review workload. No model training required.

- Verify optional chat replay is used only when permitted and time-aligned; alternate discovery works without chat.
- Verify raw framing preservation, pause/resume or rate controls, safe candidate deletion and protection of downstream assets.

## Deferred/open
Default archive/retention policy; discovery method selection (proposed automatic selection with manual override); live capture permissions, source support, vendor selection, runtime, buffering/retention, exact thresholds and notification choice; final UI design. These do not block subsequent planning. Default retention and automatic method selection were not explicitly approved by the owner. No live monitoring or software configured by this planning update.
