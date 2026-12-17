# ClipForge Productization Roadmap

Status: planning baseline for the existing Windows desktop app. This document does not replace existing functionality or authorize changes to production credentials, release settings, or user data.

## 1. Product direction

ClipForge is a local-first creator workstation for Twitch streamers. The Windows app should bring stream monitoring, chat activity, highlight capture, VOD editing, media organization, and authorized social publishing into one workflow.

Primary audience: solo and small-team streamers who want to turn streams into reusable short-form content without paying for a GPU cloud pipeline.

Product promise: **manage a stream workflow and prepare publish-ready clips from one Windows app**.

## 2. Existing implementation baseline

The repository already contains a Tauri 2 + React 19 + TypeScript desktop app and Rust native layer. Do not rebuild these parts from scratch.

Existing code areas (verify behavior with tests before marketing claims):
- Twitch OAuth/device flow, channel management, EventSub/chat monitoring, chat-activity scoring, and clip creation.
- Local FFmpeg processing and VOD Studio for selecting/cutting authorized local recordings.
- Highlight and publishing workflows.
- YouTube OAuth and account selection.
- TikTok native OAuth / Content Posting API integration, subject to developer approval, granted scopes, account eligibility, and platform rules.
- Windows Credential Manager use for sensitive credentials.
- Windows installer/release workflows and update checks.

Important gaps to close before a public paid launch:
- A repeatable end-to-end QA matrix on clean Windows installations and real authorized test accounts.
- A consistent English-first international UI with translation coverage for every screen and error state.
- Clear first-run onboarding, permissions explanations, and recovery paths for expired/revoked connections.
- A documented Free/Creator entitlement model and a secure licensing service. The current desktop app is not, by itself, a subscription billing platform.
- Privacy policy, terms, support/contact process, data-retention explanation, and a lawful business/payment setup before accepting money.

## 3. Architecture decision

Keep the current local-first architecture:

- Desktop shell: Tauri 2.
- UI: React + TypeScript.
- Native capabilities: Rust commands under src-tauri/src.
- Media processing: bundled/managed FFmpeg on the user's PC.
- Local persistence: SQLite and app-local files.
- Secrets: Windows Credential Manager; never store OAuth refresh tokens, client secrets, or payment secrets in frontend storage, source code, logs, or SQLite.
- Platform integrations: official Twitch, YouTube, and TikTok APIs only; respect each platform's scopes, audits, rate limits, creator eligibility, and user-consent requirements.

Do not add a cloud media-processing backend for MVP. If subscriptions are introduced later, add a small separate licensing API:
- HTTPS API for account registration, checkout hand-off, entitlement lookup, and subscription status webhooks.
- PostgreSQL for users, subscription state, device activations, and audit events.
- Payment provider selected only after the legal business operator and provider eligibility are confirmed.
- Signed, short-lived entitlement responses verified by the desktop app. No provider secret or signing private key ships in the EXE.
- Offline grace period and clear expired-subscription behavior; Free features must continue to work without cloud availability.

## 4. MVP scope

### Must work for first public beta
1. First-run setup and clear Twitch connection status.
2. Add/remove authorized channels and start/stop monitoring.
3. Display detected highlights with timestamp, score/reason, and source channel.
4. Create/open a permitted Twitch clip or import a recording the user owns or is authorized to edit.
5. Cut/export a vertical MP4 locally with progress, cancel/error handling, and output-folder access.
6. Connect supported publishing accounts and show an explicit per-account upload status.
7. Settings, diagnostics, update instructions, and English UI.
8. Safe defaults: no automatic public posting; require explicit rights confirmation and per-platform consent where required.

### Not MVP
- AI vision running continuously over live video.
- Cloud GPU transcoding or cloud storage of full VODs.
- Guaranteed automatic TikTok public posting.
- Multi-user team workspaces and shared cloud media libraries.
- Silent updates or hidden background publishing.

## 5. Product tiers (proposal; not yet implemented)

Free:
- Core stream monitoring and local clip export.
- Limited number of monitored channels or monthly AI-assisted analyses, with limits chosen after cost measurement.
- Manual exports and supported manual publishing.

Creator (proposed €9.99–€14.99/month):
- Higher reasonable usage limits.
- Saved presets and batch workflows.
- Advanced highlight filters and creator analytics, if supported by reliable data.
- Priority support only when it can actually be provided.

Do not enforce paid limits until the licensing API, terms, refund/cancellation process, and support workflow are ready. Never lock users out of their own local media.

## 6. Implementation phases

### Phase 0 — Baseline and release safety
- Record current app version and build status.
- Run TypeScript build and Rust checks in CI.
- Add a clean-Windows smoke-test checklist.
- Verify no secrets, OAuth tokens, or private credentials are committed.
- Preserve the current main branch and work on feature branches.

### Phase 1 — Internationalization and onboarding
- Make English the default language.
- Add Russian and German translations.
- Move visible strings into typed translation dictionaries.
- Add first-run checklist and integration status cards.
- Test long labels, empty states, errors, and settings on common Windows display scales.

### Phase 2 — Reliability of the core creator workflow
- Test Twitch connection, EventSub reconnects, monitoring start/stop, clip creation, VOD import, FFmpeg export, and publishing statuses.
- Add resilient job states: queued, running, completed, failed, cancelled.
- Add cancellation and safe cleanup for temporary files.
- Keep publishing opt-in and require rights confirmation.

### Phase 3 — Free beta and feedback
- Ship a clearly labelled beta build.
- Recruit a small group of streamers.
- Collect opt-in diagnostics only; never collect VOD contents or chat messages by default.
- Prioritize crashes, failed exports, confusing setup, and API permission errors.

### Phase 4 — Paid plan foundation
- Confirm legal operator, age/guardian requirements where applicable, tax obligations, and payment-provider eligibility.
- Define Free vs Creator entitlements.
- Implement the separate licensing API and signed entitlements.
- Add checkout, cancellation, invoices, and customer support only after provider approval.
- Test subscription lifecycle and offline behavior before enabling paid features.

## 7. Definition of done for the beta

- A clean Windows 10/11 machine can install, launch, connect Twitch, import an authorized recording, export a vertical clip, and find the result.
- All failures show actionable messages; no false success states.
- English is complete; Russian and German are usable.
- Tokens remain in Windows Credential Manager and are never exposed to the UI.
- Platform publishing requires explicit user confirmation and respects API permissions.
- CI builds the frontend and Windows installer successfully.
- README accurately describes tested behavior and known limitations.

## 8. Immediate next engineering task

Start with Phase 0 and Phase 1: baseline CI/smoke tests and internationalization. The current repository already has substantial feature code, so adding more feature panels before reliability and onboarding would increase complexity without proving product value.
