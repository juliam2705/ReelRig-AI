
# Changelog — ReelRig AI

## [v0.9.0-beta] — 2026-12-24
### ✨ New Features
Motion Graphics Studio: New editorial-style motion graphics mode with animated templates, charts, code/collage scenes, synced sound effects, and a dedicated scene editor.
Style Categories: Visual styles are now neatly grouped into categories (3D, 2D, Motion Graphics, etc.) when picking a style.
Writer → Critic Script Pipeline: Improved two-pass script generation that cuts out generic "AI slop" and sharpens hooks and pacing.
Comment-to-Episode: Paste a viewer comment (username + text) to automatically turn it into an episode with an on-screen comment bubble.
Hybrid 2.5D & Color Palettes: Added new motion graphic overlay cards, kinetic text behind 3D characters, live Frame-0 meters, and curated color palettes (including Cream & Graphite).
Procedural Props & Visual Cues: Automatically generates matching 3D props and timed 2D visual cues synced to narration.
9:16 Parody Mode: Added a dedicated comedic/parody storytelling style.
New /play 3D Minigame: Added a standalone, lazy-loaded 3D drift minigame (Night Drift Escape) with procedural audio, dynamic survival rules, hidden easter eggs, CCTV PNG snapshots, a local leaderboard, and a button to turn your run into a 3D Short draft.
Seasonal Events: Added seasonal themes, mascots, and decor with a simple On/Off toggle in the footer.
### 🎬 3D Engine, Animation & Audio
Upgraded camera movement and character animations across all 3D styles, plus much better sculpted 3D hair models.
Fixed an issue where stylized 3D characters could spin 360° in place.
Added automated pattern interrupts, split-view framing, silence drops, voice filters, and proper loudness mastering (LUFS).
Improved story continuity and pacing across all 17 visual styles, plus smarter zombie movement and cleaner 3D rendering stability.
Fixed Stage Director navigation and added an EN/PL toggle (defaulting to English).
### 🧰 Creator Tools Upgrades
Added Audio Loudness (-14 LUFS) Checker with 1-click browser WAV normalization & trimming and a YouTube Pre-Upload Checklist.
Major upgrades across all 14 free tools: real loudness & hook scoring, multi-format subtitle export (.srt, .vtt, .ass), live 9:16 caption preview, transparent safe-zone PNG export, thumbnail A/B grayscale/blur test, GLB diagnostics & screenshot export, and Undo/Redo in the Map Builder.
Added a unified header and share buttons across all creator tools, with offline-safe previews.
### 🌐 SEO, Privacy & Stability
Full English ↔ Polish parity across all 14 creator tool pages, updated sitemaps, richer FAQ, and improved search indexing.
Stricter opt-in GDPR cookie consent with automatic cleanup when declined.
Improved auth reliability, admin stats syncing, faster loading through code splitting, and expanded automated test coverage.

## [v0.8.4-beta] — 2026-12-19
 
### ✨ New Features
Event-Driven SFX & Retention Tools: Added automated event-driven SFX scheduling, a Pre-Flight Render Check, and a Visual Hook Switcher to boost early viewer retention.
Seasonal Holiday UI: Upgraded the seasonal overlay, snowman, Santa hat badge, and smooth holiday animations across the interface.

### 🎬 Story, 3D Engine & Export Improvements
Audio, Subtitle & Export Sync: Tightened synchronization across TTS narration, active captions, and MP4 export tail timing while optimizing 0–6s hook retention.
16:9 Nano Banana 3 Consistency: Improved visual consistency, cross-shot story continuity, and episode pacing for longform 16:9 generation.
3D World & Camera Fixes: Eliminated phantom doors/props, erratic camera jumps, post-FX glitches, and lighting/in-world FX edge cases.
Story Director & Grounding: Refined shot normalization, entity grounding validation, standalone ending checks, and added unit regression tests (viralFixesRegression.test.ts).
### 🐛 Fixes & Reliability
What's New / GitHub Releases Feed: Added a direct GitHub API fallback and fixed parsing of inline bullet lists and heading-only release notes so release descriptions always display properly.
iOS Safari IndexedDB Saving: Fixed silent transaction aborts, captured real putReq.error details, added versionchange cleanup, and added automatic retry for transient Safari/iOS storage errors.
Cloudflare Edge SEO & Redirects: Enabled Cloudflare Worker edge SEO middleware with canonical 301 www/http redirects and footer/SEO polish.
Viewport & Performance: Throttled stage scrubber seeks, coalesced orbit drags, and improved paused frame settling.

## [v0.8.3-beta] — 2026-12-13

### Added a vertexAI option to **byok**

### Fixed Camera bugs and and its behaviour

## [v0.8.2-beta] — 2026-12-13

### 🚀 Under-the-Hood 3D Engine Overhaul
* **Modular 3D Architecture:** Rebuilt the core 3D animation, character rig, physics, camera, and environment systems into clean, independent modules—making the engine easier to scale and paving the way for faster updates.
* **Cleaner Scene Startup:** Removed legacy duplicated engine code and streamlined 3D rendering initialization for more consistent performance.
* **Reliable Animation & Physics:** Verified frame-by-frame stability across character movement, prop interactions, and camera motion so previews and exports stay smooth and predictable.

### 🐛 Fixes
* **Outdoor Fallback Scenes:** Fixed a bug that could affect automatically generated 3D fallback environments.
* **Routing & Hosting:** Cleaned up redirect and deployment configurations for more reliable page loading.

## [v0.8.1-beta] (December 11, 2026)

### ✨ New Features
* **Custom Maps & Characters:** Added the ability to create and customize your own 3D maps and characters.
* **New Domain:** ReelRig AI is now officially live at **reelrigai.com**.

### 🚀 Improvements & Fixes
* **3D Models:** Upgraded and refined existing models.
* **Camera:** Improved camera behavior, controls, and smoothness.
* **Stability:** General stability fixes and performance improvements across the app.


## ReelRig AI [v0.8.0-beta] is a major architecture, 3D production, and reliability update. It introduces Zero-API 3D Scene Kits, per-shot Camera Keyframes, unified 1:1 preview-to-MP4 compositing and audio scheduling, 1-click YouTube/TikTok draft publishing, an 11-fix security hardening pass, and a full modular refactor of the core studio and backend with 11 automated Vitest suites.

### Highlights (TL;DR)
- **Zero-API 3D Scene Kits:** Four 1-click ready-to-render 3D sets (Midnight Gas Station, Interrogation Room, Underground Bunker, Highway Chase) running 100% locally with zero API calls.
- **Per-Shot Camera Keyframes & Safe-Zone Guides:** New Camera Keyframe Editor for smooth deterministic camera motion/FOV curves plus live YouTube Shorts / TikTok safe-zone overlays in the 3D viewport.
- **1:1 Live Preview & MP4 Export Parity:** Unified `sharedFrameCompositor` and `sharedAudioPlan` engines ensure captions, HUD overlays, ducking, SFX markers, and 3D frames match across preview and export.
- **Voice-First Local Whisper Word-Sync:** Deterministic word-level timing and Oculus 15-viseme lip-sync bridge for human-voiced episodes with lossless active-word Shorts captions.
- **One-Click Private Draft Publishing:** Direct YouTube Data API v3 resumable private draft uploads and TikTok Content Posting API v2 inbox drafts from `PublishPackModal` with safe local fallback.
- **StoryBible 3D Wardrobe & Standalone Ending Guard:** Locked cross-shot character outfits/roles and strict automated enforcement banning "Part 2" cliffhangers or viewer questions in Standalone episodes.
- **Major Modular Refactor & 11 Vitest Suites:** Split 6 oversized core files (~34k+ lines) into 80+ focused submodules backed by automated unit tests for determinism, collisions, captions, audio QA, and security.
- **Security Hardening & Export Fixes:** Resolved 11 security findings (SSRF protection, OAuth XSS/origin locks, BYOK spend-cap clamping, Firestore invite expiration) and fixed MP4 export routing & audio tail clipping.

---

### 3D Engine, Scene Kits & Camera Directing
- **Zero-API 3D Scene Kits (`src/engine/world3d/sceneKits.ts`):** Added 4 complete deterministic 3D production sets running locally at `$0` API cost—**Midnight Gas Station**, **Interrogation Room**, **Underground Bunker**, and **Highway Chase**—complete with grounded props, enclosed indoor ceilings, dynamic lighting, and `Low` / `Ultra Cinema` quality profile support.
- **Camera Keyframe Editor (`CameraKeyframeEditorPanel.tsx` & `cameraKeyframeEvaluator.ts`):** Added keyframe-based camera choreography inside Pro Studio so creators can control exact camera positions, look targets, and framing curves deterministically per shot.
- **StoryBible 3D Wardrobe System (`storyBibleWardrobe.ts`):** Added deterministic cast role inference and persistent 3D wardrobe mapping so protagonists, allies, and antagonists keep consistent outfits and accessories across cuts and episodes.
- **Live Safe-Zone Overlay (`SafeZoneOverlay.tsx`):** Added compact and detailed 9:16 YouTube Shorts / TikTok UI safe-zone guides directly inside the Studio viewport so captions and subjects stay clear of platform buttons.

### Deterministic Export Parity, Audio & Voice-First Sync
- **Single Source of Truth Frame Compositor (`src/engine/compositor/sharedFrameCompositor.ts`):** Unified tactical diagrams, radar/route overlays, HUD badges, lossless caption chunking, cut transitions, and color/vignette passes between live preview (`SequenceStage`) and offline MP4/WebM export (`deterministicMp4Exporter`).
- **Unified Audio Scheduling Plan (`src/engine/compositor/sharedAudioPlan.ts`):** Synchronized sample-accurate TTS windows, BGM ducking/silence-drop pockets (`music_cut_drop`, `dead-silence-drop`), manual `shot.sfxMarkers`, Smart 3D Lighting Director auto-SFX (`power_down_breaker`, `flashlight_click`), and procedural Auto-Foley across preview, timeline, and export.
- **Local Whisper Word-Sync Bridge (`whisperWordSyncBridge.ts` & `localWhisperAligner.worker.ts`):** Added deterministic word-timestamp alignment and Oculus 15-viseme cue generation for Voice-First (`human_master`) workflows, driving synchronized Shorts captions and 3D lip-sync.
- **MP4 Export Audio & Visual Fixes:**
  - Bypassed the simplified OffscreenCanvas stub worker path (`enableWebWorkerStreamExport` defaulted to `false`) so 3D MP4 exports always render through the full Three.js engine matching live preview.
  - Hardened pre-render audio verification (`Audio Verified -1.0 dBFS` sanity checks) and extended export duration calculation so final voice lines finish cleanly without mid-sentence cutoffs.

### Publishing Workflow & Narrative Controls
- **One-Click Private Draft Service (`src/services/draftPublishService.ts`):** Connected `PublishPackModal` to YouTube Data API v3 resumable private draft uploads and TikTok Content Posting API v2 inbox drafts (safely proxied via `/api/publish/tiktok/*`), with a 1-click local MP4 + formatted metadata fallback whenever tokens are disconnected or expired.
- **Standalone Ending Guard (`server/services/standaloneEndingGuard.ts`):** Extracted a dedicated deterministic validator that strips/blocks `"Part 2"` cliffhangers, `"Vote A or B"` prompts, and question-mark endings in `Standalone` mode (EN & PL).

### Major Codebase Refactor & Automated Testing
- **Modularized 6 Monolithic Core Files into 80+ Focused Submodules:**
  - `src/App.tsx` → `src/app/*` (lazy route registry, public route renderer, keyboard shortcuts, export handlers, workspace shell, modals container).
  - `src/components/SequenceStage.tsx` → `src/components/sequenceStage/*` (playback & live audio sync hooks, Pro NLE stage view, QA gate drawer, viewport overlays, safe-zone overlay, director strip).
  - `src/components/pro/ProRightInspector.tsx` → `src/components/pro/rightInspector/*` (dedicated Scene, Shot, Audio, and Style/FX tab and advanced panels).
  - `src/hooks/project/useGenerationPipeline.ts` → `src/hooks/project/generationPipeline/*` (voice actions, batch background helpers, repair/consistency actions, branching, reflow, language cloning, season carryover).
  - `server/scriptStudioRoutes.ts` → `server/scriptStudio/*` (schemas, sanitizers, prompts, day generation, choreography compilation, viral retention, TTS & batch asset routes).
  - `server/routes/storyDirectorRoutes.ts` → `server/routes/storyDirector/*` (LLM helpers, shot/episode schemas, location specs, continuity/pacing normalizers, start/continue/extend/reflow routes).
- **Automated Vitest Unit Test Suite (`tests/unit/*`):** Added 11 fast unit test suites (`npm run test:unit`) covering 3D engine determinism, shot timing, obstacle navigation grids, `frameEvaluator3D`, lossless Shorts caption chunking, audio/QA gates, secret scrubbing, shared compositor & audio plans, 3D scene kits & wardrobe, camera keyframes & draft publish, and Whisper/worker gates.

### Security Hardening (11 Issues Resolved)
- **SSRF Protection (`server/routes/projectExportRoutes.ts`):** Added `assertSafeOutboundHttpUrl` blocking private/loopback/link-local IP ranges, enforcing max 3 validated redirects, 15 MB payload cap, and `image/*` MIME checks.
- **OAuth & Popup Hardening (`projectExportRoutes.ts`):** Escaped all callback error HTML (`escapeHtml`), removed refresh token DOM exposure, restricted `postMessage` targets to `window.location.origin`, and removed hardcoded TikTok OAuth state fallback secrets.
- **Strict Auth & BYOK Spend Caps (`byokCostKillSwitch.ts`, `publicSecurityMiddleware.ts`):** Enforced strict `email_verified === true` on token fallback, clamped client `x-byok-*` spend-cap headers so callers can never raise server limits, and separated `401 AUTH_REQUIRED` vs `403 ADMIN_ONLY` admin responses.
- **Firestore Rules & Secret Scrubbing (`firestore.rules`, `server.ts`, `totpSecurity.ts`):** Enforced atomic `expiresAtMs` expiration checks on invite codes and allowlist redemptions, removed legacy `X-Admin-Key` remnants, routed API errors through `scrubSensitiveSecrets`, and added production warnings for ephemeral 2FA encryption keys.

### Build & Production Optimizations
- Reduced production build footprint to stay comfortably under the 250 MB deployment ceiling by trimming heavy bundled ML/WASM dependencies, keeping dev/test tooling out of runtime paths, and disabling production source maps.

## ReelRig AI `[v0.7.4-beta]` — Pro Studio Redesign, Community Showcase, Bilingual EN/PL & Technical SEO (2026-12-03)

A major UI/UX, community, and discoverability update focused on making the **Pro Studio** workspace cleaner, launching a moderated **Community Showcase**, achieving full **English & Polish** parity, and fixing search engine indexing for `reelrig.ai.studio`.

---

### ✨ New Features

* **Community Showcase (`/showcase`) & Admin Moderation**
  * Added a dedicated `/showcase` gallery featuring direct, aspect-matched embedded video players (`9:16` & `16:9`) for **YouTube (Videos & Shorts), TikTok (including `vm.tiktok.com` mobile links), Instagram Reels, Vimeo, and Streamable**.
  * Added clickable **Video Type Tags**, platform/aspect filters, sorting (`Featured`, `Most Liked`, `Newest`), and deduplicated **Like / Dislike** voting (`X-Voter-Id`).
  * Added a submission modal with live playable embed preview — all public submissions enter a moderation queue.
  * Integrated an **Admin Moderation Panel** (`Pending` / `Approved` / `Rejected`) with inline video preview, Approve, Reject, Feature, Edit Tags, Delete, and `+ Add Official Video`.
* **Interactive Landing Page Modules**
  * Added a draggable **Hero Compare Slider** (`Raw Script / Beat Prompt` vs live 3D render preview) with mouse & touch support.
  * Added an interactive **$0 Savings Calculator** with custom range sliders and workload presets (`Starter`, `Daily Channel`, `Studio`) comparing cloud AI video subscriptions against ReelRig's `$0` local WebGL 3D rendering.
* **Pro-App Workflow Upgrades** *(usuń sekcję, jeśli jeszcze nie wdrożone)*
  * Added a Raycast-style **Command Palette (`Ctrl+K` / `Cmd+K`)** and keyboard shortcuts cheatsheet.
  * Added local **Undo / Redo (`Ctrl+Z` / `Ctrl+Shift+Z`)** history, an **IndexedDB Projects Manager**, and **PWA** installability.

---

### 🎨 UI / UX Redesign

* **Pro Studio 3-Zone Workspace Redesign**
  * Replaced crowded stacked forms in Pro Mode with a calm, Linear/DaVinci-inspired 3-zone layout: a slim left tool rail, a dominant center 3D WebGL stage with a compact storyboard timeline strip, and a right **4-tab Inspector** (`Scene & 3D`, `Shot`, `Audio`, `Style & FX`) showing one active tab at a time.
* **Minimalist Obsidian Landing Page & Navbar**
  * Streamlined the top navigation bar into a clean sticky glass header (`Showcase`, `Tutorial`, `More ▾` dropdown) with a dedicated mobile/landscape drawer.
  * Added a GPU-accelerated, animated **liquid-gold ambient aurora glow** behind the Hero section (optimized for iOS Safari without heavy `blur()` freezes).
  * Fixed the `16:9 Longform` preview card alignment next to `9:16 Shorts` by locking the thumbnail tightly to `aspect-video` and adding a matching obsidian spec card underneath.
  * Fixed iPhone landscape Dynamic Island / notch clipping via `env(safe-area-inset-*)` padding.

---

### 🌍 Bilingual Parity (`EN` & `PL`)

* Completed full **English (`EN`)** and **Polish (`PL`)** UI translation coverage across the redesigned navbar, Landing Page, Showcase, Admin Panel, and Studio modals while keeping UI language independent from episode/TTS language.
* Extended 3D **Entity Grounding** and B-Roll parsers with Polish keyword dictionaries (locations, props, vehicles, threats, and facial expressions).
* Enforced Latin-Ext font stacks and locale-safe uppercasing so Polish diacritics (`ą ć ę ł ń ó ś ź ż`) render cleanly on 2D Canvas captions, overlays, and MP4 exports.

---

### 🔍 Technical SEO & Bug Fixes

* **Fixed Canonical Domain Mismatch in Sitemap & Meta Tags:** Resolved an issue where `/sitemap.xml`, `/robots.txt`, and canonical URLs pointed to the internal Cloud Run `.run.app` host instead of `https://reelrig.ai.studio`.
* Added dynamic `/sitemap.xml`, `/robots.txt`, server-side per-route `<title>` / Open Graph / `og:site_name` injection, `WebSite` + `SoftwareApplication` JSON-LD schemas, and a brand favicon for Google Search Console.
* **Fixed Savings Calculator Interactivity:** Fixed hardcoded preset highlight state, slider pointer interception, and scale tick alignment (`0 / 4 / 8 / 12` and `0 / 15 / 30 / 60`).
* Removed duplicate Hero CTA links and aligned sample script cues in `HeroCompareSlider` with actual TTS labels and preview imagery.

---

**Live Studio:** https://reelrig.ai.studio

## [v0.7.3-beta] — December 1, 2026 fixing bugs
### Production Polish, Audio Safety, Storytime Worlds & $0 3D Thumbnails

**New Features**
- **Standalone vs. Serialized Mode:** Added an explicit mode toggle for story creation. `Standalone` mode generates complete, self-contained videos with clean endings—disabling forced `"Episode 1"` numbering, cliffhanger tails, and accidental loop cuts.
- **Script-to-3D Entity Grounding:** Added a deterministic scene validator that verifies characters, threats, props, and environment cues mentioned in the narration actually appear in the 3D scene instead of leaving empty rooms.
- **5 Bright Storytime 3D Environments:** Added calibrated, outline-free stylized interiors built for `Toon-Cinema 3D`—Supermarket Aisle (with overhead sprinklers & wet floor decals), School Hallway with Lockers, Campus Cafeteria/Diner, Cozy Living Room, and Bedroom PC Desk.
- **Procedural Auto-Foley SFX Engine (`$0`):** Added offline, frame-accurate procedural sound effects synced automatically to physics and overlays (whip-pan whooshes, SMS/UI pops, strikethrough slashes, cup drop splashes, impact thuds, sprinkler mist, and phone buzz), exported both in the main mix and the `03_sfx_cues.wav` DaVinci stem.
- **Quick 3D Shot Inspector:** Added a collapsible per-shot `3D Direct` panel for instant `$0` manual overrides (environment, expression, camera shot, posture, prop/contact action, and 2D overlay) without regenerating the script.
- **Native 3D Studio Thumbnail Snapshot (`$0`):** Render 100% character-consistent `16:9` and `9:16` thumbnails straight from the WebGL engine with live expression/framing/Bokeh overrides, safe-zone typography, and 1-click **3 A/B Variants** for YouTube Test & Compare.
- **Beginner / Pro Workspace & Updated Landing:** Streamlined the landing Hero around interactive `Toon-Cinema 3D` previews, added a `Pro Mode` toggle for advanced controls, and linked free micro-tools directly into the `$0` Sandbox.

**Fixes & Maintenance**
- **Post-Export Audio Sanity Guard + Inline MP4 Preview:** Automatically checks final mixed export audio (RMS/peak) to block accidental silent MP4 downloads, and embeds an instant in-modal MP4 player with verified audio level readout before download.
- **Lookdev & Camera Polish:** Clamped `UnrealBloomPass` thresholds to prevent overexposed character faces and unreadable white UI blocks; removed stale recycled hook banners; stripped hashtag spam from generated titles; added hard camera-vs-character clearance and closed-door collision guards.
- **Model & Codebase Hygiene:** Updated retired Dec 1 model IDs to current production equivalents (`gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-nano-banana-2.1`, `gemini-3.8-flash-lite-tts`), removed orphaned modules/unused dependencies, and trimmed the production bundle.

---

## [v0.7.2-beta] — November 30, 2026
### `Toon-Cinema 3D` Visual Preset & Deterministic Physics / Contact Engine

**New Features**
- **Deterministic Prop Sockets & Lifecycle Engine:** Added named rig bone sockets (`hand_R/L`, `two_hand_chest`, `mouth`, `ear_R`, `head_top`, `shoulder`, `collar`) and pure-time physics for zero-float prop interactions: `pickup`, one- and two-hand holding, sipping, phone calls, smooth character-to-character `handover`, surface placement, gravity drops with bounce & splash decals, and ballistic throws.
- **Anti-Clipping Character Contact & Seating IK:** Implemented paired 2-Bone IK choreography (`hold_hands`, `hug_embrace`, `grab_collar_pull`, `cheek_kiss`, `whisper_ear`, `high_five`, `jump_into_arms`, `push_back`) backed by capsule-vs-capsule and head-sphere separation guards, plus calibrated furniture seating (`chair`, `couch`, `bench`, `bed`, `bleachers`), ladder climbing, and door-hinge IK.
- **Flagship `Toon-Cinema 3D` Lookdev:** Introduced **Warm Indie Cinema** and **Comic Cel-Pop** presets featuring character- and hero-prop-only inverted-hull ink outlines, expanded procedural wardrobes/hair, expressive 2D canvas faces (blush, tears, sweat drops, lip-sync visemes), shallow **Bokeh Depth of Field** with speaker autofocus, floating dust motes, and 4 emotional lighting moods.
- **Interactable Stylized Prop Kit:** Added zero-asset procedural props including dynamic-screen 3D smartphones, steaming/spillable mugs & milkshakes, ribbon gift boxes, walkie-talkies, handheld mics, snowballs, duffle bags, mini wheeled robots, and calibrated furniture.
- **Dialogue Camera Grammar & 2D-over-3D Inserts:** Added `OTS` left/right, `two_shot_cozy`, `whip_pan_reaction`, `macro_prop_insert`, and subtle handheld sway, plus 5 deterministic 2D overlays (`phone_overlay`, handwritten notes/polaroids, chapter rule cards, split-screen character intros, and kinetic head-pop callouts).
- **Zero-API Sandbox Showcase:** Added the playable **`Toon-Cinema 3D: Physical Interaction Showcase`** demo and wired automatic physical choreography into the AI Story Director.

---

## [v0.7.1-beta] — November 29–30, 2026
### Performance, Embedded Preview Stability & QA Automation

**Improvements & Fixes**
- **Faster Cold Loads & Code Splitting:** Converted heavy modals, secondary routes, and tools to `React.lazy` + `Suspense`, deferred heavy engines (`Three.js`, `Rive`, `HeadTTS`, `Mediabunny`, `JSZip`) to on-demand dynamic imports, and configured Vite vendor chunk splitting.
- **Snappier Studio UI:** Isolated high-frequency playback timeline ticks from top-level React re-renders, memoized heavy storyboard/timeline components, ensured idle WebGL frames stay render-on-demand, and added lazy loading for preview assets.
- **Embedded Preview & Iframe Resilience:** Adjusted preview security headers to unblock embedded studio previews, wrapped storage/IndexedDB access with safe fallbacks, and ensured the UI boots immediately without blocking on remote config requests.
- **End-to-End Smoke Suite:** Added a 6-test automated Playwright smoke suite covering core boot, Studio, Sandbox, and export flows.

## [v0.7.0-beta] - 2026-11-29 MAJOR UPDATE
### 🎬 Dual-Aspect 3D Engine (9:16 ↔ 16:9), Lighting Stability & Analytical IK
- Dual-Aspect 3D & Hybrid 4-Lens FOV Calibration (cinematicCameraAndFx.ts, threeShortsRenderer.ts, SequenceStage.tsx): Unlocked native 16:9 (1920×1080) 3D rendering and export alongside 9:16 (1080×1920) with a calibrated 4-lens dual-aspect FOV table and preview-only Safe Zone overlays (YouTube Shorts, TikTok In-Feed, and 16:9 SMPTE CTV).
- Singleton Light Rig & Anti-Flashbang Clamps (smartLightingDirector.ts, threeMaterialsAndLighting.ts, cinematicLookdevPipeline.ts): Consolidated 3D lights into a single managed rig to prevent cumulative light stacking across shot transitions, enforced ACESFilmicToneMapping exposure clamps and camera-proximity glare fades, and eliminated random white-screen blowouts.
- 3D Cutaway, Diorama → FPS & 2-Bone Analytical IK (proceduralWorldBuilder.ts, characterLocomotionSolver.ts): Added live architectural 3D Cutaway slicing, smooth tabletop Diorama-to-FPS transitions, and a zero-allocation analytical 2-Bone IK solver for grounded foot placement and hand-target interaction.
- GPU Memory Hygiene & Render-on-Demand (threeShortsRenderer.ts, openFoliageAndProps.ts): Added complete WebGL resource disposal across map rebuilds, switched idle Studio preview to render-on-demand, and removed unstable BatchedMesh paths in favor of InstancedMesh batching.
### 🎨 16:9 Longform Economy, Gemini Migration & FinOps Cost Shield
- Gemini Model Migration & Strict Zod Schemas (byokProviderAdapter.ts, storyDirectorRoutes.ts, imageMultiRefRoutes.ts): Migrated the default 16:9 Multi-Ref image pipeline to gemini-nano-banana-2.1 (with explicit 1K and thinkingLevel controls), updated text/TTS routing, and enforced strict Zod schema validation on structured LLM outputs.
- Hybrid 35/25/40 Beat Architecture & Batch/Flex API (longformSurvivalArchitect.ts, resilientGenerationQueue.ts): Introduced a 35% zero-API editorial/tactical card, 25% 2.5D room-plate, and 40% AI illustration mix (~60% fewer image calls per episode) paired with Gemini Batch/Flex API (-50% cost tier) support.
- Hard BYOK Cost Kill Switch, AbortSignal & PCM Silence Guard (byokCostKillSwitch.ts, byokCostTracker.ts, ttsSynthesisRoutes.ts, http.ts): Implemented hard per-run/session spend caps before outbound calls, wired end-to-end AbortSignal propagation to cancel in-flight server requests immediately, and added PCM digital-silence detection for TTS outputs.
- 3-Shot Consistency Gate, 4K 3-Pack & YPP 2026 Compliance (ThumbnailCreatorModal.tsx, preRenderQaGate.ts, youtubePackagingAndYppGuard.ts): Added a 3-shot visual consistency check before full batch execution, anti-Payoff Void mid-roll bridges, a 4K (3840×2160) 3-Variant Thumbnail & Title Pack for YouTube Test & Compare, and updated YPP 2026 Inauthentic Content compliance audits.
### 🎞️ Flat-RAM WebCodecs MP4 Export & Audio Sync
- Sliding-Window Bitmap Cache (deterministicMp4Exporter.ts, drawnCanvasRenderer.ts): Replaced upfront full-episode bitmap pre-decoding with a bounded 5-frame Sliding Window ImageBitmap cache (~39.6 MB RAM ceiling with strict bitmap.close() eviction) for crash-free 15–60 min exports.
- Streaming Disk/OPFS Muxing & Web Worker Export (exportRenderWorker.ts, deterministicMp4Exporter.ts, seasonOmnibusCompiler.ts): Upgraded Mediabunny export to StreamTarget (direct disk / OPFS streaming) and offloaded the export rendering loop into a Web Worker so long renders never freeze the UI or stall on tab switches.
- Tighter Speech-to-Caption & Timeline Sync (shotTiming.ts, narrativeSyncAndSanitizer.ts): Hardened caption timing and audio buffer alignment so displayed subtitles match actual narrator and character speech cleanly across preview and MP4 export.
### ✨ Creator Wizard UX, Modular Templates & Localization
- Guided Creator Mode & Pro Studio Toggle (CreatorWizardFlow.tsx, SequenceStage.tsx, LandingPage.tsx, LandingTutorialSection.tsx): Added a default 3-step Creator Mode (Guided) workflow with a 1-click toggle to full Pro Studio, a mandatory Pre-Flight Cost Approval step before generation, and refreshed bilingual (PL / EN) Landing Page and tutorial views.
- Modular Playable Templates & Currency Localization (ShowcaseGalleryModal.tsx, showcasePresetBuilder.ts, currencyFormat.ts): Expanded Zero-API Sandbox templates with PL / EN switching, non-1:1 preset chips, a Randomize generator, Custom Concept input, and unified language-aware money formatting (zł in PL / $ in EN across scripts, HUDs, and A/B choices).
- TikTok Creator Rewards Preset (viralShortsTwistDirector.ts): Added a dedicated 65–90s TikTok Creator Rewards preset enforcing 1080p output, ≥1:05 duration without looping, and Search Value hooks.
### 🚀 Growth Ecosystem, Public A/B Polls & Kokoro TTS
- Public Interactive A/B Voting Pages (publicVotingService.ts, PublicVotePage.tsx): Added 1-click shareable /vote/:pollId pages backed by hardened Firestore rules with live vote tallies and automatic winning-choice import into Episode N+1.
- Zero-Login Browser SEO Micro-Tools (SafeZoneCheckerTool.tsx, ByokCostCalculatorTool.tsx, Ypp2027TrackerTool.tsx): Launched 3 client-side creator tools linked in the footer (/tools/safe-zone-checker, /tools/byok-cost-calculator, /tools/ypp-2027-tracker) running 100% locally with no sign-up or uploads.
- YouTube Shorts Series Exporter & Kokoro-82M TTS (PublishPackModal.tsx, kokoroSandboxTts.ts): Added official YouTube Shorts Series metadata + 16:9 cover artwork PNG export in Publish Pack, alongside a budget English Kokoro-82M TTS adapter (19 voices via fal.ai with graceful fallback).
### 🔧 Architecture Cleanup & Bug Fixes
- Monolith Decomposition (server.ts, byokCostKillSwitch.ts, storyDirectorRoutes.ts, imageMultiRefRoutes.ts, ttsSynthesisRoutes.ts): Split oversized backend and engine files into focused single-responsibility middleware and route modules with full backward compatibility.
- React & JSON Parsing Stability: Resolved duplicate React key warnings (shot-..., streak-shot-...) across timeline/storyboard lists and fixed edge-case Gemini API JSON response parsing errors.

## [v0.6.0-beta] - 2026-11-27 BIG UPDATE

### 🎨 New Viral Visual Styles & Overhauled 2D/3D Animation
- **2D Vector Cartoon Overhaul (`vectorPuppetRig2D.ts`, `stylizedSceneBackdrop2D.ts`):** Replaced primitive 2D shapes with a zero-API vector ink & 2-tone cel-shaded puppet engine featuring 12 dynamic poses, 12 cartoon expressions, audio-driven lip-sync, squash-and-stretch transitions, animated comic FX (`💧`, `💢`, `💡`, `?!`), 2-character staging, and multi-layered parallax backdrops.
- **2 New Viral 9:16 3D Styles (`stylizedToonAndBlockyRigs.ts`):** Added **`2.5D Toon-Stickman in 3D`** (vibrant daylight cel-shading, dark ink outlines, hybrid stickman-capsule rigs, and **Cross-Section Underground Cutaway** support) and **`Blocky 3D Story`** (daylight R6-style blocky avatars + high-contrast slender shadow monster archetype).
- **Realistic 3D Locomotion & Zero-Clipping Physics (`characterLocomotionSolver.ts`, `collisionAndCameraGuard.ts`):** Eliminated superhuman movement speeds and moonwalking via capped human speeds (`0.85–3.8 m/s`), smooth acceleration/deceleration to full stops, arc-length-driven strides, post-build world-space `Box3` Minkowski collider baking (`0.25m` A* grid), hard circle-vs-AABB push-out, and strict shot-boundary hard camera cuts with multi-ray anti-clipping.
- **3D Expressiveness & Viral Storytelling Props (`characterGestureLibrary3D.ts`, `viralShortsPropsAndFx.ts`):** Expanded 3D characters to 12+ facial expressions (with Horror anti-smile lock and saccadic eye darts), 14 body gestures with upper/lower-body layering, **Story Insert Close-Up Props** (handwritten diary with falling teardrop, carved stone rule tablet, notice card), **3D Comic Speech Bubbles**, **Diegetic Torso/Belt Counter Dials**, and **Action FX** (`Speed Trails`, `Shoe Fire`, `Time Freeze`).

### 💡 Smart Lighting, 16:9 Smooth Motion & Visual Polish
- **Smart Lighting Director (`smartLightingDirector.ts`, `cinematicPostProcessing.ts`):** Built a single-authority master lighting controller that drops room lights, ambient/hemisphere fill, and PMREM `scene.environmentIntensity` cleanly on blackout, auto-detects EN/PL power-kill cues from narration at exact word timestamps, persists darkness across shots, triggers synced circuit-breaker SFX, and engages readable **CCTV Infrared (IR) boost** during dark frames. Properly yields daylight toon lighting whenever non-normal power states activate.
- **3D Rendering Fixes:** Fixed volumetric flashlight cone alignment (`+Z` forward with soft shader alpha falloff), eliminated white glasses bloom blowout, restricted neon urban horizon lights strictly to city biomes, and added evidence-driven close-up inserts for window shadows and rattling door handles.
- **16:9 Smooth 60 FPS Compositor (`smoothMotionCompositor16x9.ts`, `drawnCanvasRenderer.ts`):** Upgraded 16:9 Chronicles with eased sub-pixel 2D camera moves, deterministic transitions (`crossfade`, `dip_to_black`, `whip_pan_blur`, `hard_cut`), 2.5D parallax fog/weather overlays, optional 8 FPS hand-drawn boil, animated chapter cards, and mutual-exclusion canvas overlay stacking.

### 🎬 Longform Survival (10–40 min), Full Movie Compiler & Viral Shorts
- **Longform Survival Architect (`longformSurvivalArchitect.ts`, `survivalSupplyBoard2D.ts`):** Added `10m / 15m / 25m / 35–40m` presets, 6 everyday claustrophobic survival starters, `2 → 1 → 3` escalation structure, mid-roll curiosity bridges (anti-*Payoff Void*), realistic survival logistics, and TV-readable **Survival Supply & Tactics Boards** every 60–90s.
- **Full Movie Mode & `Test & Compare` 3-Pack (`seasonOmnibusCompiler.ts`, `StoryLibraryModal.tsx`):** Upgraded the Season Omnibus Compiler with **Full Movie Mode (TV Binge + YT Chapters)** featuring minimalist `DAY X` chapter dividers, auto-trimmed middle A/B outros, and copy-ready `00:00` YouTube chapters, plus a zero-API **HD/4K 3-Variant Thumbnail & Title Pack** optimized for Connected TV and YouTube *Test & Compare*.
- **Viral Shorts Twist & Seamless Loop Engines (`viralShortsTwistDirector.ts`, `shortsParadoxAndLoopEngine.ts`):** Switched Shorts defaults cleanly to **Standalone Complete Stories** (`includeEndingChoice === true` opt-in), added **`60s Dramatized Real Fact / Paradox`** (with auto `"The real story:"` description block), **`75s Tight Twist`** and **`150s Viral Mini-Movie`** (5-act structure + Rule of 3 examples), **1-Word Punch Captions**, **Zero-Fade Frame `0.0s` Scroll-Stop Guard**, and a **True Seamless Loop Builder** with live end-to-start loop preview.

### 🗳️ Interactive A/B Serial Mode & Verified Season Math
- **Interactive A/B Serial & `Season Ledger` (`seasonLedgerEngine.ts`, `serialRollUpHud.ts`):** Added the `Interactive A/B Serial` genre with AI concept generation, TypeScript-verified numeric tracking (optional in Horror/Survival, default in Serial), and an exclusive animated **Serial Roll-Up HUD** with floating `+ / -` delta popups and synced SFX.
- **Season Arc & Community Vote Flow (`seasonArcAndVotingEngine.ts`):** Added an 8–10 episode **Season Arc Planner**, `"Viewers Chose A / B"` vote input for `Episode N+1` continuity, and a deterministic 3-second animated **A vs B Voting Outro Card** inside safe zones.

### 🎙️ Unified Audio Pipeline, Own-Voice Studio & Documentary Narration
- **Unified Deterministic Voice DSP (`multiVoiceAudioEngine.ts`, `soundEffects.ts`, `documentaryAudioMixer.ts`):** Consolidated 3 separate voice chains into a single canonical live/export pipeline (`Source → Seamless Loop Edge Trim → Pause Scheduler → Broadcast DSP / Deadpan Warm EQ → Delivery Filter/Squelch → Voice Bus + -8 dB Auto-Ducking`) for 100% preview-to-MP4 audio parity.
- **In-Browser Voiceover Studio (`ownVoiceStudioEngine.ts`):** Added per-shot and teleprompter microphone recording directly in the browser with live VU meter, `IndexedDB` persistence, local WAV/MP3 import, and **Broadcast Vocal DSP** wired into 3D/2D Lip-Sync and 1:1 captions.
- **Deadpan Tactical Documentary Mode (`documentaryNarrationMode.ts`):** Added a calm, minimalist 2nd-person survival narration preset with staccato short-sentence rules, warm de-essed TTS EQ, unified `[pause]` / `[beat]` / `[day_break]` breathing gaps (lifting ambience during silence), a live **Pause Rhythm** slider, and a **15-Second Hook Audition** player.
- **1:1 TTS-to-Caption & Voice Identity Lock (`narrativeSyncAndSanitizer.ts`, `ttsSettings.ts`):** Unified `spokenText` as the single source of truth across TTS, captions, lip-sync, and QA; locked episode protagonist voices to prevent accidental mid-episode gender flips; and added a hook title sanitizer.

### 🛡️ Pre-Render QA Gate & YouTube 2026 Compliance
- **Pre-Render QA Gate & YPP Guard (`preRenderQaGate.ts`, `youtubePackagingAndYppGuard.ts`, `retentionAutoFixer.ts`):** Added a deduplicated zero-API pre-export quality gate with 1-click **Auto-Fix** covering Ledger math, 1:1 captions, voice locks, 3D physics/blackout safety, anti-AI-slop clichés, **YPP 2026 Inauthentic Content** repetitiveness checks, **Shorts >60s Content ID** safety, Frame `0.0s` luminance checks, platform-split **YouTube vs. TikTok Publish Packs**, and **Channel Identity Lock** with niche-drift warnings.

### ✨ Creator Workspace, Showcase & Onboarding UX
- **Decluttered Studio Workspace (`CollapsibleSection.tsx`, `SequenceStage.tsx`, `ShotScriptPanel.tsx`):** Redesigned the Studio with Progressive Disclosure — video-first viewport layout, collapsible accordions with live status pills, collapsible Left/Right sidebars, deduplicated controls, and an accordion Shot List persisted in `localStorage`.
- **Showcase Gallery & Creator Power Tools (`ShowcaseGalleryModal.tsx`, `brandKitAndLocker.ts`, `byokCostTracker.ts`, `sessionAutoSaveAndHistory.ts`):** Added 5 zero-API playable Showcase templates with 1-click **"Open & Remix in Sandbox"**, **Creator Brand Kit** (baked MP4 watermarks & caption themes), **Character Locker**, live **BYOK Cost Meter & Spend Guard**, and silent **IndexedDB Auto-Save + 30-step `Ctrl+Z` / `Ctrl+Y` Undo/Redo**.
- **Landing Tutorial & Interactive Studio Tour (`LandingTutorialSection.tsx`, `StudioOnboardingTour.tsx`):** Added a bilingual (`EN` / `PL`) searchable 5-tab Feature Encyclopedia + 4-step Quick Start and an 8-anchor zero-dependency Spotlight Onboarding Tour inside the Studio.

### 🔧 Architecture Cleanup & WebCodecs Memory Stability
- **Dead Code Removal & Single Authority:** Deleted superseded `src/engine/threePostProcessing.ts`, stripped duplicate lighting/camera overrides from `threeShortsRenderer.ts`, verified zero shadowed core types in `src/types/story.ts`, and fixed server-side director prompt builders and `ByokApiError.status` in `server.ts`.
- **Longform & Full Movie (15–75 min) Flat-RAM Stability (`deterministicMp4Exporter.ts`, `seasonOmnibusCompiler.ts`):** Wrapped every `VideoFrame` and `VideoSample` in guaranteed `try/finally` `.close()` guards, switched Full Movie audio mixing to sequential per-segment streaming (eliminating multi-GB `Float32Array` allocations), added per-episode GPU/cache/offscreen-canvas disposal, and reused scratch `THREE.Vector3` instances to prevent GC pauses.

## [v0.5.0-beta] - 2026-11-25

### 🌍 True Open-World Terrain, Foliage & Elevated Structures (3D Mode)
- **Procedural Heightfield & Road Network (`openTerrainEngine.ts`):** Added continuous seeded terrain elevation with automatic smooth flattening under standalone buildings and road corridors, plus procedural asphalt highways, country roads, dirt trails, and roadside guardrails.
- **Instanced Wind-Swaying Foliage & Open Props (`openFoliageAndProps.ts`):** Added batched `THREE.InstancedMesh` grass (2,500–5,000 tufts) with deterministic `uTime` wind shaders, plus outdoor landmarks (abandoned cars with hazard lights, utility poles, fences, boulders, road signs) registered cleanly into A* navigation.
- **Elevated Vertical Structures (`elevatedStructureBuilder.ts`):** Fixed open-world room spam and added full `elevationY` verticality with anchored support frames, railings, and unified `getWalkableSurfaceY()` height snapping — including 1-click **Fire Watchtower (11m)**, **Rooftop (14m)**, **Cliff Station (10m)**, and **Elevated Bridge** presets.

### 🎬 3D Lookdev, Cinematography, Characters & Micro-FX
- **Cinematic Lookdev Pipeline (`cinematicLookdevPipeline.ts`):** Upgraded rendering to `ACESFilmicToneMapping`, procedural `PMREM` environment reflections, canvas-generated PBR `bumpMap`/`roughnessMap` + wall-bottom AO, zero-cost grounded contact shadows, and deterministic `EffectComposer` post-processing (`UnrealBloomPass`, vignette, grading, micro film grain) tuned to prevent face blowout.
- **Expressive Characters & Audio Lip-Sync (`characterFaceAnimator.ts`):** Upgraded character rigs with sculpted `CapsuleGeometry` silhouettes and layered outfit details, dynamic Canvas facial expressions with deterministic blinking and gaze tracking, secondary motion (breathing, head-lead turns, backpack bob, flashlight tremor), and deterministic 60 Hz RMS audio-driven lip-sync.
- **Interactive Horror Cinematography (`cinematicCameraAndFx.ts`):** Added proximity-swinging & SFX-rattling hinged 3D doors, per-shot lens modes (**CCTV**, **Bodycam**, **Night Vision**), **Crash Zoom**, **Dolly Zoom (Vertigo)**, SFX-synced **Impact Shake**, controlled **Blackout** windows with volumetric flashlight cones, hard camera line-of-sight wall raycasting, and manual **A → B** camera waypoints on the 2D Mini-Map.
- **Interior Polish, Horde & Micro-FX (`interiorPolishAndClutter.ts`, `hordeAndMicroFx.ts`):** Added batched baseboards, doorframes, ceiling beams, utility pipes, animated Canvas monitor screens, instanced micro-clutter, floating dust motes, instanced silhouette hordes (`InstancedMesh`), cold breath vapor, sparks/engine smoke, and deterministic prop pickups.

### ⚡ Dopamine Hook & Retention Engine (9:16 Shorts)
- **Automated Viral Hooks (`dopamineHookEngine.ts`):** Added toggleable **Cold Open + VHS Tape Rewind** (`0.0s–2.2s`), **Hidden Background Anomaly** comment-bait spawns, **Live Tension Telemetry HUD** (`Heart Rate BPM`, `Oxygen %`, `Battery %`, `Distance`, `Countdown`), and 4 one-click Story Director hook archetypes (`Broken Logic`, `Rule Horror`, `Countdown`, `Seamless Loop`).
- **Hyper-Dopamine Pacing & Kinetic Typography:** Upgraded `Retention X-Ray` and Auto-Fix with a `≤2.5s` impulse pacing audit, added elastic **Pop + Shake** kinetic word-by-word captions inside safe zones, and introduced world-space **3D Spatial Typography** with true camera parallax.

### 🎙️ Multi-Voice Audio, Radio DSP & Cross-Engine Story Systems (16:9 & 3D)
- **Multi-Voice Casting & Radio DSP (`multiVoiceAudioEngine.ts`):** Added per-character Gemini TTS casting, deterministic **Radio / Intercom / Phone** bandpass + soft-clip + squelch-click DSP chains, and smooth **`-8 dB` Music Auto-Ducking** mirrored identically between live preview and `OfflineAudioContext` WebCodecs MP4 export.
- **World & Inventory Bible (`seasonBibleEngine.ts`):** Added persistent cross-episode continuity tracking protagonist health/injuries, gear condition (`intact` / `low` / `broken` / `lost`), character survival status, and active mysteries — auto-synced after each episode and injected into `Episode N+1`.
- **1-Click Trailer / Short Extractor (`shortExtractorEngine.ts`):** Convert any 16:9 episode into a vertical `1080×1920` 9:16 Short via **Instant Zero-API Smart-Crop Trailer** or **Native 3D Teaser** generation.

### 🔐 Strict BYOK Security & Firestore Admin Panel
- **Bulletproof BYOK Persistence & Billing Guard (`apiKeyStorage.ts`):** Added synchronous `localStorage` key hydration, opt-in private Google Account Cloud Sync (`users/{uid}/secrets/api`), and a strict centralized `requireUserByokKey()` audit removing all developer/env API key fallbacks for safe Public Beta.
- **Firestore Access Control & Telemetry (`accessControlFirestore.ts`, `adminTelemetryService.ts`):** Migrated **Request Access** and **Allowlist** from Drive to Firestore, added **Studio Access Mode** (`Closed Beta` / `Open Sandbox + Cloud Beta` / `Public Beta` + `Maintenance Mode`), **Invite Codes** with usage caps, **Activity Funnel KPIs** + 7-day chart, **Live Client Error Log** (WebCodecs/WebGL crash tracker), **Global Broadcast Banner**, **Remote Feature Flags**, and a clean 3-tab Admin Panel layout.

## [v0.4.0] BETA - 2026-11-24 BIG UPDATE/FIX 3D THREE.JS

### 🌤️ Outdoor Sky, Weather & Horizon Engine (3D Mode)
- **Procedural Sky Dome & Celestial Lighting:** Added `skyAtmosphereEngine.ts` with a custom gradient sky shader synced to `FogExp2`, sun and moon discs aligned to the shadow-casting `DirectionalLight`, seeded twinkling starfields, and drifting `InstancedMesh` cloud layers.
- **Deterministic 3D Weather & Wind:** Added `weatherAndHorizonEngine.ts` featuring camera-centered 3D rain streaks and falling snow (automatically masked out of interior rooms), deterministic storm lightning flashes, and wind-swaying exterior trees — fully synced frame-for-frame with 30 FPS WebCodecs MP4 export.
- **Distant Horizon Ring:** Eliminated map-edge void drop-offs by generating an extended ground skirt and batched distant silhouettes (`mountains`, `forest`, `city_skyline`) matched to the world theme.
- **Exterior Windows & Atmospheric Details:** Upgraded `proceduralWorldBuilder.ts`, `modularPropKit.ts`, and `proceduralMaterialLibrary.ts` to carve real framed windows on exterior-facing interior walls (keeping sky, weather, and horizon visible from indoors), add fake volumetric light cones under streetlamps, and enable wet reflective asphalt/puddles in rain and storm modes.
- **Atmosphere & Sky Studio Controls:** Added prompt-based weather/time auto-inference plus a collapsible real-time **Atmosphere & Sky** override bar (`Time of Day`, `Weather`, `Horizon`) in 3D Studio — fully usable in **Zero-API Sandbox Mode** and persisted in `My Stories` / `.reelrig.json`.

### 🧭 3D Character Navigation & Prop Collision Fix
- **Sub-Tile Deterministic A* Pathfinding:** Added `obstacleNavigationGrid.ts` with a 0.5m walkability grid and exact prop XZ footprint colliders (`CHARACTER_RADIUS = 0.48m`) so characters cleanly navigate around tables, beds, desks, crates, and shelves instead of clipping through furniture.
- **Path Smoothing & Doorway Guarantees:** Implemented ray-vs-AABB string-pulling smoothing for natural turns, enforced a `1.4m` doorway clearance zone during prop placement, and added `resolveSafeStandingPoint()` snapping so stationary spawns never clip into props or walls while staying 100% deterministic for MP4 export.

## [v0.3.0] - 2026-11-24 BIG UPDATE

### 🗺️ Procedural 3D World Engine (Prompt-to-Map)
- **Dynamic Multi-Location Grid Blueprints:** Added `mapBlueprintSchema.ts` and `proceduralWorldBuilder.ts` so prompts can automatically generate connected 4–16+ zone 3D worlds mixing interiors and exteriors, with automatic shared-wall doorway carving, safe prop slots, and overlap/connectivity validation.
- **Procedural PBR Themes & Modular Prop Kit:** Built `proceduralMaterialLibrary.ts` (8 canvas-generated PBR themes: `hospital`, `school`, `bunker`, `supermarket`, `forest`, `street`, `spaceship`, `office`) and `modularPropKit.ts` (~24 stylized interior/exterior props with zero external `.glb` dependencies).
- **60 FPS Large-Map Optimizations:** Implemented `THREE.InstancedMesh` batching, dynamic shadow Light Pooling (capped at 2–3 active shadow lights), graph-based Zone Culling, and deterministic cross-room BFS pathfinding (`findWorldPath`) with doorway swings and interior camera wall clamping.
- **2D Floorplan Mini-Map:** Added a collapsible interactive 2D Mini-Map and **Regenerate World Layout** (`Compact` / `Medium` / `Large`) controls inside the 3D Studio.

### 🎨 16:9 Survival Chronicle Engine (Editorial & Continuity Upgrade)
- **Zero-Cost Programmatic Editorial Cards:** Added `editorialCardRenderer.ts` to render crisp, deterministic Canvas data cards (`day_intertitle`, `supplies_tracker`, `threat_counter`, `rule_card`, `fact_chart`) with zero image-API cost.
- **Optical Masks & Clean Cinema Mode:** Added `peephole` and `binoculars` framing masks, a snappy hard cut-in pacing preset (`Beanie Cut-In Rhythm`), and **Clean Cinema Mode** (on-screen captions OFF by default for 16:9 while keeping `.srt` bundle export intact).
- **Persistent Room State & Cast Signatures:** Added `roomStateContinuity.ts` so permanent plot changes (barricades, candles, damage) persist across days in the same location, paired with recurring `castSignatures` and grounded survival + mystery story direction.
- **Full Movie Compilation Builder:** Added **Combine Episodes (Full Movie)** in `My Stories` to merge multiple 16:9 episodes into one unified long-form timeline with recalculated YouTube chapter timestamps.

### 📺 Season Continuity ("Continue to Next Episode")
- **Episode Carryover Engine:** Added `seasonContinuityEngine.ts` to extract and inherit ending day counts, remaining water/food supplies, surviving cast + pinned visual references, active room states, established rules, and open cliffhangers across `S1E1 → S1E2 → S1E3`.
- **Series Management:** Added the editable **Next Episode Continuity Brief** modal (with optional 15s *"Previously On"* cold open), series grouping badges in `My Stories`, and 1-click **Stitch Season (Full Movie)**.

### ⚡ Retention X-Ray Auto-Fix, Waveform & Pinpoint SFX
- **1-Click Retention Auto-Fixer:** Extended Retention X-Ray with `retentionAutoFixer.ts` — automatically splits monotonous dead zones, injects zero-cost pattern interrupts/masks, trims weak hooks with 1-click Undo, and offers an optional BYOK-only AI hook rewrite.
- **Mini-Timeline Waveform & Pinpoint SFX:** Added `waveformPeakExtractor.ts` (audio peak strip + silence gap indicators) and `proceduralSfxSynth.ts` (8 zero-404 Web Audio thriller cues including `three_slow_knocks`, `radio_static_burst`, and `music_cut_drop`), allowing click-to-place draggable SFX markers baked cleanly into both live playback and deterministic 30 FPS MP4 export.

### 🛡️ Zero-API Sandbox & UI Polish
- **Try Without API Key (Zero-API Sandbox):** Added `sandboxModeGuard.ts` enforcing a strict zero-outbound-API billing guard when no user BYOK key is present — letting visitors test 3D/2D editing, editorial cards, mic voiceovers, procedural SFX, and local WebCodecs MP4 exports without touching developer quota.
- **UI & Visual Refinements:** Applied layout and styling polish across the Studio interface.

## ReelRig Ai [v0.2.0] - 2026-11-23 usual update

### 🎞️ Deterministic Video Export (WebCodecs + Mediabunny)
- **Frame-by-Frame 30 FPS MP4 Exporter:** Replaced real-time `MediaRecorder` drops with deterministic `1/30s` stepped offline rendering (`deterministicMp4Exporter.ts`) across both Three.js 3D and 2D Ink modes, ensuring smooth MP4 exports even on slower GPUs/laptops.
- **Zero-Drift Audio Muxing:** Added `OfflineAudioContext` rendering to mix TTS, Custom Voiceovers, Music/AI Auto-Score, and SFX cleanly into the MP4 container with exact frame sync, progress counter, cancel support, and automatic `MediaRecorder` fallback on unsupported browsers.

### 👁️ 16:9 2D Ink Vision Director & Consistency
- **Multi-Reference Gemini Anchor Pipeline:** Upgraded `inkAnchorPipeline.ts` to natively pass multiple inline reference images (pinned Canon Character/Style Anchor + Location Master Anchor) on every shot to eliminate style and room drift by Act 3, including a 1-click **"Pin Panel 1 as Style Anchor"** control.
- **AI Glitch Watchdog (Auto-QC):** Added a toggleable, single-call Gemini Flash vision pass (`visionDirectorQc.ts`) that detects extra limbs, garbled text, and broken style — automatically running at most 1 targeted retry to fix glitches while keeping BYOK costs capped.
- **Smart Framing Pop-Cuts:** Used detected `characterFace`, `keyProp`, and `secondaryFocus` bounding boxes to center 16:9 hard cut-ins precisely on subjects with headroom protection and edge clamping instead of blind center crops.

### 🧩 Studio UX, Timeline & Queue Reliability
- **Focus Mode & Mobile View:** Added collapsible left/right sidebars with `ResizeObserver` canvas scaling, replaced blank preview states with interactive demo/action overlays, and built a clean `<768px` mobile preview experience.
- **Showcase "Open & Remix in Studio":** Added 1-click cloning of featured 9:16 3D and 16:9 2D Ink presets directly into an editable Studio workspace.
- **Interactive Proportional Mini-Timeline:** Upgraded the shot strip to proportional duration blocks with Drag & Drop reordering, quick `+` shot insertion, deletion, and per-shot readiness badges.
- **Resilient Generation Queue:** Added centralized batch controls (`resilientGenerationQueue.ts`) with Pause/Resume/Cancel, automatic exponential backoff on `HTTP 429` / `503` rate limits, and subtle background tab completion alerts.

### 🛠️ Pro Creator Workflow & Publishing
- **Channel Brand Kit:** Added reusable channel presets (`brandKitStore.ts`) saving pinned character PNGs, accent color, paper tone, default voice/BGM, captions, and optional corner watermarks for 1-click reuse on new series.
- **Editing Bundle (`.zip`) & Project Backup (`.reelrig.json`):** Added client-side `.zip` export (`projectZipExporter.ts`) with full-res visuals, per-shot audio files, timecoded `.srt` subtitles, and script metadata for DaVinci Resolve/CapCut, plus portable `.reelrig.json` backup/import and a quick Bug Report / Feedback link.
- **Publish Pack & Thumbnail Feed Preview:** Added auto-calculated YouTube chapter timestamps (`0:00`+) with 1-click copy inside `Publish Pack`, plus a live Dark/Light Mobile & Desktop YouTube feed preview inside `Create Thumbnail`.

### 🐛 Bug Fixes
- **Fixed Audio Playback & Export `HTTP 404`:** Implemented a centralized audio asset resolver handling IndexedDB blobs and base64/data URIs directly without blind `fetch()` calls, safely clearing stale `blob:` URLs and dead demo paths so playback and `Export Video` never crash on missing audio.
## ReelRig AI [v0.1.1] - 2026-11-23 minor update

### 🎬 Three.js 3D Diorama Engine Overhaul
- **Cinematic Rendering & Lighting:** Upgraded WebGL pipeline with `ACESFilmicToneMapping`, `PCFSoftShadowMap`, procedural PBR surface textures (walls, scuffed floors, brushed metal), procedural IBL reflections, volumetric light cones, `FogExp2`, and export-safe post-processing (`UnrealBloomPass`, subtle vignette & grain).
- **Expanded Multi-Zone 3D Map:** Upgraded from a single hallway to a 5-zone interconnected interior (`basement_corridor`, `locker_bay`, `security_office`, `elevator_lobby`, `stairwell_landing`) optimized with `THREE.InstancedMesh` for 60 FPS preview and export.
- **Reactive Environmental Cues:** Added deterministic, timeline-synced world events (hinged/sliding doors, locked-door rattles, light flickers, emergency red power drops, live countdown timers, and dynamic flashlight beam tracking).
- **Diverse Characters & Expressive Animation:** Replaced uniform character models with distinct procedural archetypes/outfits and a blended animation state machine (`idle_tense`, `walk_cautious`, `run_panic`, `look_around`, `startled_recoil`, `reach_interact`, `check_item`, `crouch_hide`) with clamped head/flashlight `lookAt` tracking.

### 🖋️ 16:9 Survival Chronicle (2D Ink) Upgrade
- **Visual Consistency & Reference Lock:** Added Episode Visual Bible, Character Reference sheets (with optional custom stickman PNG upload), Location Master Anchors (`locationId`) to prevent mutating rooms/furniture, strict anatomy guardrails, and one-click per-shot glitch regeneration.
- **Dynamic 16:9 Pacing & Framing:** Enforced varied shot compositions (`wide_scene`, `tight_closeup`, `top_down_diagram`, `split_panel`, `impact_text_card`), snappy deterministic pop-cuts, subtle paper grain, and optional living-ink / callout controls.
- **Snappy 1–2s Insert Shots:** Added matching 2D Ink cutaways (`inventory_checklist` synced with Continuity Snapshot, `resource_gauge`, `danger_clock`, `beat_stamp`) to break monotony in longer 2–10m episodes.
- **Sharper Retention Script Engine:** Rewrote 16:9 storytelling prompts to eliminate generic AI clichés, enforce "BUT / THEREFORE" escalation loops, plant open loops, and prioritize concrete survival details.

### 🎙️ Audio, Voiceover & Creator Workflow
- **Custom Voiceover per Shot:** Added direct microphone recording and `.mp3`/`.wav`/`.m4a` upload per shot, automatic shot-duration fitting with silence trimming, and automatic skipping during batch AI TTS generation.
- **Hybrid Music, AI Auto-Score & SFX:** Added background audio controls supporting custom track uploads (including Act 2 tension crossfades) as well as AI-directed procedural dark-ambient scores and synced foley SFX with automatic voiceover ducking — fully muxed into `Export Video`.
- **Ending A/B Choice Toggle:** Added an On/Off switch (`includeEndingChoice`) to generate linear stories or standalone cliffhangers without forced viewer A/B choice cards, while keeping linear episode continuation intact.
- **Pre-Flight API Cost Estimator:** Added transparent approximate BYOK cost estimates before triggering generation (explicitly reflecting `$0.00` visual cost in real-time Three.js 3D mode).

### 🛡️ Compliance, Legal & Stability
- **Legal & OAuth Readiness:** Audited and updated bilingual (PL/EN) Privacy Policy, Terms of Service (Beta "As-Is", BYOK disclaimer, user content responsibility), Google API Limited Use & YouTube API disclosures, honest cookie/storage notices, and EU AI Act transparency notes — accessible before login without losing Studio state.


## ReelRig AI v0.1.0 - BETA 2026-11-22 First beta realease

First public release of **ReelRig AI** — a browser-based AI video studio powered by **Three.js 3D** and **2D Ink** engines for creating 9:16 Shorts/TikToks and 16:9 story videos.

**Live App:** [reelrigai.com](https://reelrigai.com)

### Added
- **Dual Rendering Engines** – Interactive Three.js WebGL 3D engine alongside stylized 2D Ink presets.
- **Multi-Format Video Export** – Native `9:16` (Shorts, Reels, TikTok) and `16:9` (YouTube) export pipelines directly in the browser.
- **New Navigation & Pages** – Dedicated **Studio**, **Showcase** (preset demos with one-click load), and **FAQ** views with persistent Studio state across tabs.
- **Notifications & Privacy Controls** – Dual-layer notification system (in-app toasts + native browser completion alerts) and GDPR-compliant cookie consent settings.
- **Local-First Workflow (BYOK)** – Projects and custom API keys stay locally in the browser.

### Improved & Fixed (Three.js 3D Engine)
- Added floor-grounded walking locomotion and strict joint clamps to prevent erratic arm/limb rotations.
- Enforced minimum scene lighting floor to prevent dark shots from crushing to pitch black.
- Improved 9:16 portrait camera framing, HUD title safe-zone placement, and door interaction physics.
- Toned down floating dust particles and synced shot transitions more tightly with audio cues.

### Known Issues
- Minor shot-pacing edge cases and transition polish are still actively being refined in the Three.js 3D engine.
