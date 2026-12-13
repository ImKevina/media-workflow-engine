# Project status

**As of:** 2026-12-13

## Current milestone
Repository inspected by Claude Code (commit `5f342a6` on `main`, repo `ImKevina/media-workflow-engine`). Contents are planning documents only, under `planning/`; no code, tests or deployment exist. First engine proof proposed and awaiting owner approvals.

## Established
Five responsibility areas, one shared clip workflow, cloud-first operational target, explicit candidate/final approvals, internal scripted editing/formatting/rendering, zero routine general-purpose LLM calls, optional analysis, Git-only project history. First engineering target: one representative video via a portable internal engine entry point and validated recipe, then the same engine in the hosted manual-input path. Approved source envelope is distinct from edit timeline; exact artifact/destination approval, separate job/session/decision state, and durable source/provenance are established planning requirements. Owner rule: Claude does not write to the repository; Kevin applies every change from Claude's exact instructions and commit messages.

## Proposed (not approved)
Engine proof toolchain: Python 3.12+, FFmpeg/ffprobe (system binary, invoked with argument lists, no shell), pydantic for the data-only recipe, pytest for tests. Transcription for captions in the second slice: faster-whisper (MIT, CPU int8). Remotion and MoviePy considered as alternatives, not recommended for the first slice. Entry point: `python -m engine render <recipe.json>` returning a playable MP4, SHA-256 artifact identity, resolved recipe and technical checks.

## Next action
Owner: approve the toolchain and where the proof runs; supply one authorized sample clip (1 to 3 minutes), one reference or description of the desired style, and a budget boundary. Then Claude delivers slice 1 (cut, vertical layout, loudness, export, validation) as files for the owner to commit, followed by slice 2 (captions). Measure render time, memory and disk on the sample before choosing hosting.

## Open / blocked
No approved dependencies, budget, account connections, deployment or passed acceptance tests. Authorized sample footage and reference style not yet supplied. Recorded/live capture, source rights, upload eligibility and production quality require validation.

Use this file at meaningful work checkpoints for actual evidence, blockers and next steps; do not track individual clips or duplicate the decision log.
