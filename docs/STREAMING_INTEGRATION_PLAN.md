# Onyx — Streaming integration roadmap

Status: Proposed / awaiting implementation. Recorded 2026-11-29.
Tracking: [Issue #2](https://github.com/razed-developer/media-server/issues/2).
This is a continuation document, not a claim of implemented functionality.

## 1. Product objective
Onyx should provide a single personal media experience for local files and authorized online video. Users can watch immediately without a permanent download, save a remote reference, favourite, organize into playlists and collections, resume playback, and optionally download later. A saved reference must remain useful when the site's temporary media URL expires. Keep local playback working throughout development.

## 2. Existing work and baseline
Previously inspected Onyx branch agent/ui-refactor is the most advanced verified GitHub baseline; verify actual local branch, working tree, current architecture and deployment before editing. Do not reset or overwrite local changes. Razed Stream feature/first-playable contains the FastAPI/SQLite/yt-dlp resolver, React/HLS.js player, discovery, channel and playlist catalogue, personal library and optional Jellyfin bridge. Inspect backend/app.py, frontend/src/main.tsx, docs/DEVELOPMENT_QUEUE.md and docs/PLAYBACK-QUALITY-TODO.md. Inventory reusable functions, dependencies and licenses; do not copy its entire application or unfinished authentication. Prior HLS quality experiments need fresh validation. Onyx already has Rust/Tauri, Axum, SQLite, browser client, profiles, playlists, protected collections, history and FFmpeg playback. Follow docs/ARCHITECTURE.md: App.tsx composition, pages for routes, features for controllers/components, domain API modules under src/api. Reuse Onyx's existing player and identity model where practical.

## 3. Proposed architecture
Onyx owns durable catalogue, user permissions, favourites, collections, history and playback orchestration. A private resolver worker initially reuses Python/yt-dlp from Razed Stream; a separately isolated browser worker performs administrator-initiated inspection. Keep worker APIs private and authenticated, with versioned typed contracts, health checks, cancellation and timeouts. Do not expose an arbitrary URL proxy. Prefer direct browser playback when compatible; otherwise use a bounded authenticated relay or FFmpeg remux; transcode only when necessary. Resolve on playback, not just on import. Temporary buffering is not a permanent download. Prefer an available authorized local copy when configured. No DRM circumvention or access-control bypass.

Proposed entities (adapt to existing schema): SourceProfile(id, name, allowed domains, enabled, adapter version, capabilities, policy, last test); RemoteMedia(id, source_id, canonical page URL, external ID, title, artwork, duration, metadata timestamps); profile-scoped library references and existing favourite/playlist/history relations; InspectionRun(id, actor, source, status, sanitized findings, expiry); DownloadJob and LocalAssetLink later. Store secrets separately from ordinary settings; never persist signed playback URLs as canonical identity. Use migrations with backups and rollback guidance. Deduplicate by source and stable external ID or canonical URL; never merge different users' private state.

## 4. Milestone S0 — Baseline and contracts
- [ ] Verify local and GitHub branches, architecture, tests, schema, server/client versions, actual profile authentication and deployment constraints.
- [ ] Inventory Razed Stream extraction, HLS handling, metadata, discovery and tests; identify reusable modules and license obligations.
- [ ] Record architecture decision for sidecar packaging, worker isolation, data ownership, remote item identity and compatibility with existing media IDs.
- [ ] Define typed resolve/inspect/playback contracts and fixture sources; establish baseline build/test results.
Acceptance: documented baseline, migration and rollback plan, no regressions; explicit security model. Do not assume existing profiles provide secure per-user isolation.

## 5. Milestone S1 — Admin Stream Inspector
Add Admin > Streaming Sources > Inspector. Administrator enters an approved page URL, selects a source or creates a draft, starts/stops an inspection, and sees status and bounded diagnostic results. Use a disposable browser context for sites requiring JavaScript; start with yt-dlp and static metadata when sufficient. Observe authorized browser network responses during normal page playback. No stealth, CAPTCHA bypass, DRM key extraction or bypass of site access controls.

UI requirements:
- URL entry, inspect/cancel, timeout, progress and errors; recent inspection history with retention.
- Filterable resource table: sanitized URL, status, content type, extension, detected format, size, candidate confidence and reason. Group manifests, variants, audio, video, segments and unrelated images/scripts.
- Details panel: codecs, resolution, bitrate, duration, live/VOD, seekability, audio/subtitle tracks, expiry indications and safe header names; redact secrets, cookies, query tokens and authorization values.
- Playback preview with play/pause, quality selection, seek test, audio check, and direct/remux/transcode result. Record failure reason and elapsed time.
- Save validated findings as a draft Source Profile; explicit admin approval to enable. Retest, disable, version and rollback profiles.

Detection must not trust file extension or MIME alone. Recognize HLS master/media playlists (#EXTM3U), MPEG-DASH MPD, MP4/fMP4, WebM, MPEG-TS and audio tracks. A .png/.jpg response may actually contain media; inspect bounded bytes/container signatures and confirm with a sandboxed media probe. Distinguish genuine images, mislabeled segments, malformed data and unsupported encryption. Do not guess a playable stream from an extension. Validate manifest references and each redirect/segment against policy. Handle relative URLs, variant selection, discontinuities, live windows and separate tracks using standard supported tooling. Report protected or unsupported streams clearly.

Acceptance: controlled fixtures for HLS master/media, MP4, DASH detection, mislabeled TS/fMP4, genuine PNG, malformed responses, expiring links, blocked redirects and unsupported DRM. Inspector distinguishes formats, previews supported fixtures, saves a draft, and does not leak secrets or allow non-admin access. DASH playback may remain explicitly unsupported until a compatible player is validated.

## 6. Milestone S2 — Resolver and playback (v1)
- [ ] Implement private adapter interface: match, metadata, resolve, capabilities, health/test; return structured candidates with expiry, protocol, codecs and quality, plus sanitized errors.
- [ ] Reuse yt-dlp first for supported sources; use approved source-specific rules or browser resolution only where needed. Prefer stable supported APIs and normal authorized playback.
- [ ] Implement Source Profiles: domain policy, adapter, preferred quality, supported protocols, allowed users, enabled state, last successful test and revision history. No arbitrary executable scripts in profile settings.
- [ ] Add authenticated playback session with short lifetime and per-request authorization. Validate all upstream URLs including nested manifests, segment and key requests; never accept arbitrary relay targets from clients.
- [ ] Integrate with Onyx player, HLS support, FFmpeg remux fallback, bounded transcode, quality selection, seek, audio/subtitles where supported, retry/re-resolve on expiry, stop/cancel cleanup.
- [ ] Add Streams navigation (proposed name), paste URL, preview metadata, watch now and save. Show source, remote/local state and actionable errors.
Acceptance: authorized MP4 and HLS fixtures play in Tauri and browser; playback survives expired URL via re-resolution; no permanent media file is created by watch-now; cancellation cleans up workers and temporary files; local playback remains unchanged. Test on actual target server before release.

## 7. Milestone S3 — Personal library (v1 completion)
- [ ] Save remote references independently of playback; favourite/unfavourite, edit metadata, organize into playlists/collections, remove reference without deleting upstream media.
- [ ] Reuse Onyx profile-scoped watch progress/history; resume after restart; enforce protected collection rules on every route, search and thumbnail.
- [ ] Provide unavailable/disabled-source states and retry; preserve metadata when upstream disappears.
- [ ] Add optional non-destructive Razed Stream import preview with mapping, deduplication, dry run, per-user approval and report. Never migrate secrets automatically.
Acceptance: save/favourite/organize/resume across restarts; two test users cannot see each other's private records; existing local catalogue and protected collections unaffected. Release v1 only after S0–S3 acceptance.

## 8. Milestone S4 — Discovery (v1.1)
Reuse Razed Stream discovery work: search by video/channel/playlist, browse approved sources, channel overview and channel detail, recent videos and playlists, pagination and lazy artwork. Initial layout reference: five recent videos per channel; five playlist previews and ten videos on channel detail; expanded playlists 25/page, videos 50/page (adjust to Onyx responsive design). Import selected items or playlists, refresh metadata with rate limits and backoff. Do not require discovery to support paste-and-play. Acceptance: search/browse/save from at least one authorized source; bounded requests, pagination, graceful failures, profile restrictions.

## 9. Milestone S5 — Optional downloads (v1.2)
Explicit download action only for permitted media; choose quality and destination policy. Persistent job queue with progress, cancellation, retry, concurrency and disk quotas. Use temporary partial files and atomic finalization; validate media and associate local asset with remote reference. Prefer local playback when enabled, allow deletion of local copy without losing reference or history. No automatic bulk downloads by default. Acceptance: restart recovery, disk-full behavior, cancel cleanup, duplicate prevention, local playback offline, permission enforcement.

## 10. Milestone S6 — AI-readable operations and maintenance
Expose scoped MCP capabilities following Razed ecosystem conventions: list sources, get sanitized source diagnostics, inspect approved URL, test playback, propose profile revision, list failures. Mutations (enable, edit, delete, download) require explicit authorized scope and confirmation as appropriate. No raw cookies, tokens, browser sessions, unrestricted URLs or shell execution. Log actor, operation, result and revision; rate-limit tools. Start with read-only diagnostics and proposal workflows. Add source health checks only for configured sources, with backoff and opt-in scheduling. Acceptance: agent can diagnose a broken fixture and propose a revision without accessing secrets or modifying active configuration without approval.

## 11. Security and resource gates (apply from S0)
- Authenticate and authorize admin, profile and playback operations server-side; do not rely on hidden UI.
- Deny loopback, private/link-local, metadata-service and other reserved addresses by default; validate DNS and actual connected IP, redirects, nested manifests and subresources; prevent DNS rebinding. Explicit separately reviewed LAN exceptions only if required. Isolate browser and FFmpeg workers with restricted egress, filesystem, process privileges and resource limits.
- Limit response bytes, redirects, runtime, segment count, concurrency, cache size, disk and CPU; cancel orphan processes. Avoid unbounded manifest parsing and arbitrary command arguments.
- Use TLS where appropriate, redact diagnostics, protect credentials at rest, expire session data, sanitize artwork/metadata and prevent injection. Do not forward credentials across unapproved origins.
- Respect source permissions and terms; report unsupported DRM, login or access restrictions rather than bypassing them.
- Benchmark on actual Onyx host: direct play first, remux second, transcode last. Measure CPU, RAM, startup latency, temporary storage and simultaneous playback; set limits based on results rather than assumed hardware capacity.

## 12. Verification and release
Unit: URL policy, media signatures, adapter contracts, deduplication, permissions, expiry, migrations. Integration: controlled HTTP fixture server (isolated test-only network policy), resolver, browser worker, manifest rewriting, FFmpeg and cancellation. End-to-end: admin inspect/test/save, user watch/save/favourite/organize/resume, profile separation, browser and desktop, existing local playback. Negative: malicious redirects, private IPs, DNS rebinding, oversized responses, malformed manifests, unauthorized sessions, secret redaction, disk full and worker crashes. Document commands and results, distinguish automated fixture tests from real-source tests. Back up database, use feature flags, release incrementally, and document rollback. No production deployment until user approves.

## 13. Decisions pending
Proposed sidebar name Streams; decide mixed local/remote collections at v1 or later; decide bundled worker vs existing LAN Razed Stream service; confirm target server and resource budget; decide source permissions per profile and whether any authenticated sources are needed. Confirm exact UI with user before implementation. Jellyfin export is optional later, not a v1 dependency; review old bridge authentication before reuse.

## 14. Resume instructions
Read this file and issue #2, inspect current local Onyx and Razed Stream branches, check Past Kevin guidance and current Razed ecosystem standards. Start S0, then S1. Record each milestone's acceptance evidence, blockers, decisions and next task in the project continuation notes. Do not expand scope or mark work complete without evidence. All checkboxes remain open; this commit is documentation only.
