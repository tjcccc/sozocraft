# DEVLOG

## 2026-11-29

- Checkpoint release `0.35.0` for Seedance original-image uploads, GPT Image
  2.6 GIF output, and Higgsfield model additions. Synchronized package, Rust,
  Tauri, and Cargo lockfile versions.

- Added Nano Banana 2.1 on Higgsfield with 1K–4K output, three thinking levels,
  and up to 14 image references in desktop and CLI.

- Added animated GIF output on the direct OpenAI route for GPT Image 2.6 Flare
  and Sunburst. Desktop and CLI keep the returned animation bytes intact.
- Added GPT Image 2.6 Flare and Sunburst with PNG and GIF output on Higgsfield.
  The existing 2.5 models and defaults remain selectable.

- Added **Keep original images** to Seedance video. It bypasses local resizing
  and re-encoding for reference images and start/end frames on Ark and
  Higgsfield. The CLI exposes the same choice and keeps originals by default.

## 2026-11-22

- Checkpoint release `0.34.0` for Seedream 5.5 and portable prompt index paths.
  Synchronized package, Rust, Tauri, and Cargo lockfile versions.

- Store prompt index paths relative to the database folder when the two are
  kept together, so scanning a synced library from another checkout no longer
  rewrites unchanged rows. Existing paths are converted on the next scan.

- Added Seedream 5.5 to the Experimental image tab and CLI through
  OpenRouter. It supports 1K, 1.5K, and 2K PNG output, 18 aspect ratios,
  and up to 10 reference images. The Seedream 5.0 tiers remain available.

## 2026-11-21

- Checkpoint release `0.33.0` for GPT Image 2.6 support. Synchronized
  package, Rust, Tauri, and Cargo lockfile versions.

- Added GPT Image 2.6 Flare and Sunburst for OpenAI and OpenRouter in the
  desktop app and CLI. Both platforms default to 2.6 Flare and retain the
  2.5 variants. Higgsfield offers 2.5 Flare and Sunburst only, with Flare as
  the default. Saved GPT Image 2 selections load as the platform's current
  Flare default.

## 2026-10-18

- Checkpoint release `0.32.2` for the Settings version label. Synchronized
  package, Rust, Tauri, and Cargo lockfile versions.
- Added a plain `SōzōCraft v<version>` label above the config file panel in
  Settings, sourced from `package.json` so it follows future version bumps.
- Checkpoint release `0.32.1` for the prompt-index timestamp-only write fix.
  Synchronized package, Rust, Tauri, and Cargo lockfile versions.
- Prompt-library scans and reads now skip SQLite writes for file timestamp-only
  changes. Scans still hash prompt bodies and persist content, metadata, path,
  and availability changes. Added regression coverage for touched files and
  content edits with an unchanged timestamp.

## 2026-10-10

- Checkpoint release `0.32.0` for Fedora RPM packaging. Synchronized package,
  Rust, Tauri, and Cargo lockfile versions.
- Added `pnpm tauri:build:rpm` for Fedora GNOME release packages. The bundle
  now declares the `GraphicsAndDesign` category (desktop `Graphics;`), a launcher
  comment, and explicit RPM runtime requirements (`webkit2gtk4.1`, `gtk3`),
  because Tauri's RPM bundler does not compute library dependencies. Not yet
  built or installed on Fedora.

## 2026-10-08

- Checkpoint release `0.31.0` for Nano Banana 2.1 and the image tab layout
  fix. Synchronized package, Rust, Tauri, and Cargo lockfile versions.

- Added Nano Banana 2.1 (`gemini-nano-banana-2.1`, stable) to the Gemini
  platform for desktop and CLI: 3.1 Flash aspect ratios, `1K/2K/4K` sizes,
  `minimal/medium/high` thinking (default `medium`), and 14 references. Output
  filenames use `nano-banana-2.1`. The docs page does not list the full aspect
  ratio set, so the 3.1 Flash set is assumed. Mock-tested only.
- Changing the image model now resets thinking to that model's default
  (2.1 `medium`, 2 `minimal`); restored settings and tab switches keep the
  saved level.
- Fixed the image mode tabs wrapping the fourth tab (Experimental) onto a
  second row in wide windows; tab columns now follow the tab count.

## 2026-10-04

- Checkpoint release `0.30.0` for Seedream 5.0 Pro, Flash, and Lite in the
  Experimental image mode. Synchronized package, Rust, Tauri, and Cargo
  lockfile versions.

- Added Seedream 5.0 Pro, Flash, and Lite to the Experimental image mode via
  OpenRouter's Images API, using its published parameters: 18 aspect ratios
  sent as `aspect_ratio`, tier-specific `resolution` (Pro/Flash 1K/2K, Lite
  2K/4K), and up to 14 references. The shared model table now declares how
  each model takes aspect ratio (Muse keeps the `size` mapping) and its
  resolutions; desktop and CLI validation share it. Chosen after hands-on tests
  on Higgsfield, where Flux 3 and Ideogram 4.5 failed identity consistency.
  Mock-tested only; no live Seedream calls were made.

- Checkpoint release `0.29.0` for the Experimental image mode with Meta Muse
  Image and the shared OpenRouter platform settings. Synchronized package,
  Rust, Tauri, and Cargo lockfile versions. Also fixed the footer platform
  label and a duplicated provider-platform helper that fell through for
  Experimental.

- Added an Experimental image mode (fourth image tab, flask mark) for trying
  other providers' models before promoting them to their own mode. It starts
  with Meta Muse Image (`meta/muse-image`) through OpenRouter's Images API:
  up to 10 references, nine aspect ratios, no size/quality, one request per
  batch image. One Rust capability table drives desktop and CLI validation;
  `sozocraft-cli image generate --provider experimental` matches the desktop.
- Added a shared Settings > Platforms > OpenRouter section (key, base URL,
  proxy, timeout) used by Experimental models and GPT-Image's OpenRouter route.
  New `[openrouter]` proxy/timeout values fall back once to the old `[openai]`
  values. The Experimental endpoint comes only from Rust settings and must be
  https (http only for localhost).
- Documented the desktop/CLI parity rule in AGENTS.md and CLAUDE.md.
- Validation: all Rust tests pass, including a mock end-to-end CLI run, plus
  45 frontend tests and the production build. Live checks ($0.02, approved):
  OpenRouter refuses chat completions for Muse (now uses `/api/v1/images`) and
  requires an 18+ account confirmation. Text-only 16:9 returned 1920x1280
  (3:2) in 14 s; a reference edit at 9:16 returned 1280x1920 (2:3) in 53 s and
  preserved the source. OpenRouter's `aspect_ratio` only snaps to 1:1, 2:3,
  or 3:2 (four more calls, $0.04), while a `WxH` `size` is honored (1920x1080
  returned 2048x1152, $0.01), so the aspect-ratio control now sends `size`,
  with `auto` as default. Meta's moderation rejects suggestive prompts with
  HTTP 400. Requests send `provider.options.meta.moderation: "low"`, but probes
  ($0.04, harmless prompts) showed OpenRouter ignores it: `none`, and an
  invalid value either nested or top-level, all returned 200. Moderation cannot
  be adjusted through OpenRouter today; `low` is kept for parity with GPT Image.

- Checkpoint release `0.28.0` for restart-safe Higgsfield video recovery.
  Synchronized package, Rust, Tauri, and Cargo lockfile versions; TODO.md now
  reflects verified status, and the remaining TODO items are postponed.

- Added restart-safe Higgsfield video recovery. Video batches are now saved
  before submission and again once the provider job ID is known, along with a
  resume context (platform, rendered prompt, input mode, input-image names and
  MIME types, options); no image bytes are stored. Polling, download, and
  finalize are shared by fresh and resumed jobs, so resume never calls create.
- On launch, interrupted Higgsfield jobs auto-resume. Jobs on other platforms
  are marked failed with their request ID. Jobs interrupted before the provider
  confirmed them are marked failed with a warning not to resubmit blindly.
  Failed, stopped, or running Higgsfield jobs with a stored ID show a Resume
  action in history.
- The `resume_video` command accepts only task and batch IDs. Rust checks
  media type, status, platform, and job ID, pins Higgsfield routing even if
  Settings changed, and rejects duplicate monitoring of one batch. Higgsfield
  job IDs may no longer start with `-`, because they are passed as CLI
  arguments.
- Video history writes now reload state before inserting or updating the
  batch, and are serialized with each other, instead of writing back the state
  loaded when the job started. This keeps long video jobs from reverting
  settings or history changed meanwhile. Settings, prompt, and image-history
  writes do not share that lock yet. The prompt is updated only at submission.
- Resume is hidden on a running batch while this process is still monitoring a
  new video submission. A duplicate resume of a completed batch does nothing.
- Validation: 192 Rust tests passed (7 new), plus 44 frontend tests (2 new)
  and the production build. Changed Rust code passes rustfmt. Not exercised
  against a live interrupted Higgsfield job; no paid generations were made.

## 2026-10-03

- Checkpoint release `0.27.0` for the PixelLab agent CLI. Synchronized package,
  Rust, Tauri, and Cargo lockfile versions. Updated the repository's pnpm pin
  and package-manager lockfile to `12.8.1` and documented the Corepack setup.
  Checkpoint validation: 185 Rust tests, 42 frontend tests, and the frontend
  production build passed. Reused the implementation's live read-only balance
  check and formatting checks; no paid API calls were made.

- PixelLab support is intended primarily for AI-agent automation through the
  CLI. Human users can use the official PixelLab website; the desktop UI has
  no PixelLab provider controls. README and agent guidance make this scope explicit.
- Added CLI-only `pixellab` balance, paginated character listing/details, v3
  character creation with optional PNG reference, character animation (including
  v3 and skeleton-v3), job status, and public ZIP export. Ported the Python
  workbench into a focused Rust provider, with a locally validated subset of
  the official REST schemas and no Python subprocess or desktop configuration.
- PixelLab uses the raw `PIXELLAB_API_KEY` environment token, verified HTTPS,
  bounded requests/downloads, disabled retries/redirects, redacted JSON events,
  resumable per-direction job IDs, and atomic ZIP publication without replacing
  existing outputs. Added offline provider/CLI regression tests and agent usage
  guidance. Source workbench/game projects remain untouched; no paid generations,
  version changes, commits, or pushes were performed during implementation.
- Validation: all 185 Rust tests passed (10 new PixelLab tests), including API
  mocks, dry runs, timeout/no-retry behavior, credential redaction, PNG validation,
  and public-download headers. Changed PixelLab/parser/test files pass rustfmt;
  `git diff --check` and projnavi verification pass. The original workbench's
  character example passes a Rust dry run. A live read-only balance check
  succeeded; paid creation/animation and real ZIP exports remain untested live.

## 2026-10-02

- Bumped to `0.26.0` for the expanded headless image/video CLI. Synchronized
  package, Rust, Tauri, and lockfile versions and documented checkpoint versioning.

- Added CLI `--version` / `-V` using the app's package version, with regression
  coverage that verifies both flags work even with malformed local config.
  All 175 Rust tests passed; reinstalled the release CLI and verified both flags
  print `sozocraft-cli 0.25.1`. Changed files pass formatting checks; the full
  formatting check still reports existing differences elsewhere in the repo.

- Added `pnpm cli:install` / `npm run cli:install` for release CLI updates.
  The installer works from any directory, supports custom roots, verifies the
  installed binary, and reports missing/stale PATH entries without editing
  shell startup files or local app configuration. Validated Node syntax, pnpm
  and npm entry points, isolated installer smoke checks, and a real release
  reinstall from outside the repository. No generation APIs were called.

- Extended `video generate/status/wait` to all four existing Seedance models
  through Ark or Higgsfield and Grok Imagine Video 1.5 through xAI. Added
  model-specific defaults, reference limits, audio control, provider-aware
  output filenames, and explicit platform recovery. Extracted shared video
  provider dispatch for desktop/CLI reuse and added local API/process mocks.
  Validation: 174 Rust tests passed; reinstalled and hash-verified the release
  CLI. Twelve installed video route/model dry runs and an image regression
  dry run passed. No paid generation calls were submitted.

- Added `sozocraft-cli image generate` with configured image-provider/platform
  routing, local credentials, PNG/JPEG references, model-specific options, and
  dry-run validation. Reused desktop provider adapters and filename templates;
  publish decoded PNGs without overwriting or changing desktop history. Added
  agent guidance and local mock coverage for Gemini, OpenAI, OpenRouter, and xAI.
  Validation: 169 Rust tests passed; reinstalled the release CLI and verified
  its hash, current-config dry run, seven image route dry runs, and three video
  model dry runs. No paid generation calls were submitted.

## 2026-10-01

- Allowed the Omni CLI to combine starting/ending keyframes with up to six
  asset reference images. Shared validation checks every reference and keeps
  Veo's restrictions. Added mixed-role payload and dry-run regression coverage.
  Validation: 161 Rust tests and six installed release CLI dry runs passed;
  reinstalled the CLI and verified its hash matches the release build. No paid
  generation calls were submitted.

- User confirmed live Omni generation works with the updated installed CLI.
  Checkpoint validation: 160 Rust tests, 42 frontend tests, frontend/release
  builds, and installed dry runs for Veo 3.1, Veo Lite, and Omni.

- Fixed Omni URI delivery to send `store=true`, as required by the provider's
  HTTP 400 diagnostic, while retaining synchronous generation and the documented
  duration field. CLI default video filenames now reuse the desktop output
  template with Google/model names, local date folders, and collision handling.
  Added install/update guidance for keeping the PATH binary current.

- Added Veo 3.1 Lite to Google Video and the agent CLI with model-specific
  resolution, duration, and frame-only input validation. Lite uploads receive
  start/end roles, and asset references/4K are unavailable. Retained standard
  Veo as the default; added frontend, native, and CLI regression coverage.

- Replaced opaque Gemini Omni HTTP errors with bounded, redacted Google status,
  message, and field-violation diagnostics. Added regression coverage for HTTP
  400 details, credential/prompt/media redaction, and non-JSON upstream errors.

- Added the headless `sozocraft-cli video generate/status/wait` commands for
  Veo 3.1 and Gemini Omni Flash 1.1, using the same local Gemini credentials,
  base URL, proxy, timeout, and output directory as the desktop app. Added dry-run
  validation, frame/reference inputs, flushed JSON events, resumable operation
  IDs, and MP4 publication that never overwrites an existing destination.
- Added an agent CLI guide and build/run scripts. CLI outputs are separate from
  desktop history. Normalized shared Gemini `/models` base URLs for both Google
  video adapters and disabled redirects on Veo API requests.

## 2026-09-20

- Bumped app/package/crate versions to `0.25.1` for Quick image-prompt imports
  and undoable replacement at the tab limit.

- Image-prompt imports in Quick mode now open a new tab, or replace Prompt 8
  at capacity, with per-tab undo/redo for restoring overwritten text.

- Bumped app/package/crate versions to `0.25.0` for Quick prompt mode.
  Polished its controls with 12px labels and previous/next tab arrows.

- Added Quick prompt mode with eight persistent plain-text tabs, disabled DSL,
  a separate temporary Markdown store, restart recovery, and an explicit
  unsaved-draft handoff to the library. Preserved existing library edits.

- Removed the toolbar brand icon's enclosing background in both themes;
  native Dock and bundle icons retain their existing backgrounds.

- Bumped app/package/crate versions from `0.23.0` to `0.24.1`: accounts for
  the missed `0.24.0` provider-feature bump in `482a2db` and the `0.24.1`
  icon refresh checkpoint. The earlier commit is unchanged.

- Applied the approved layered-picture light/dark icons with rounded play
  triangles to the toolbar and macOS Dock, and regenerated desktop bundle icons.
  Preserved system appearance switching. Kept original transparent artwork in
  `assets/app-icon/` and added
  a reproducible Pillow compositor for backgrounds, spacing, masks, and exports.
  The light enclosure uses a subtle white-to-silver gradient; dark uses charcoal.

## 2026-09-19

- Fixed GPT-Image moderation to `low` for direct OpenAI generation/edits and
  OpenRouter Image API requests, including both GPT Image 2.5 variants.

- Upgraded xAI video to Grok Imagine Video 1.5 with audio control, start/end
  frames, 15-second references, and mode-aware 1080p validation.
- Added Gemini Omni Flash 1.1 alongside Veo in Google Video using Interactions
  URI delivery, bounded response parsing, safe file IDs, and the existing Google
  MP4 downloader. Supports text/images and frame roles; editing/video uploads
  remain outside the current UI. Added capability, validation, and URI tests.

- Added Seedance 2.5 to Ark and Higgsfield generation and Settings model pickers,
  with 4–30-second clips, 480p/720p/1080p, up to 30 image references, and
  start/end frames. Retained the existing 2.0 models and default; Higgsfield
  selects text or omni-reference mode and checks the new media fields during
  ambiguous-create recovery. Added capability, persistence, payload, and CLI tests.
- Moved shared Higgsfield CLI settings into a separate Platforms section.

- Added nested provider links in the Settings sidebar to jump directly to each
  image provider and Seedance Video configuration.

- Added GPT Image 2.5 Flare and Sunburst to OpenAI and Higgsfield image model
  pickers, including extended quality controls and explicit CLI variant flags.
  Retained GPT Image 2.
- Switched OpenRouter GPT Image 2 to the direct `openai/gpt-image-2` model,
  including migration of saved GPT-5.4 Image 2 selections.
- Added OpenRouter Flare and Sunburst through its dedicated Image API, with
  reference-image inputs, documented aspect-ratio/quality controls, persisted
  model choices, and routing/payload regression coverage.
- Replaced legacy xAI image models with Grok Imagine Image 2.0, migrated saved
  model selections, and aligned quality and aspect ratios with current xAI docs.
  Retained the unversioned Higgsfield Grok route; video models are unchanged.
- Added regression coverage for model selection, configuration migration,
  native model/quality validation, API payloads, and Higgsfield variant routing.

## 2026-08-02

- Bumped app/package/crate version metadata to `0.23.0` for the system dark
  theme and appearance-aware macOS Dock icon checkpoint.
- Documented separate debug and optimized release macOS application build
  commands, output locations, and the remaining signing/notarization step.
- Added a system-synchronized dark application theme covering the workspace,
  prompt editor, generation controls, output history, settings, provider marks,
  status states, and native form controls while preserving the existing light
  appearance.
- Added a native macOS appearance listener that selects the matching light or
  dark Dock icon at app startup and whenever the system theme changes while
  SozoCraft is running.
- Bumped app/package/crate version metadata to `0.22.2` for the bundled-app
  Higgsfield CLI discovery fix and Seedance settings hint polish.
- Resolve a bare Higgsfield CLI name from common macOS user-tool locations,
  including NVM/FNM installations, and give child processes the resolved CLI
  directory in their scoped `PATH` so signed or bundled GUI builds can launch
  the Node-based CLI. Also reduced the Seedance Higgsfield account hint to the
  standard secondary-help size.
- Bumped app/package/crate version metadata to `0.22.1` for the appearance-aware
  brand icon and corrected native Dock icon checkpoint.
- Replaced the SozoCraft brand and bundle icons with the new structured-prompt
  artwork. The toolbar selects light or dark SVG artwork from the system color
  scheme and applies its rounded-square mask in CSS. Native bundle assets use a
  padded, rounded source so the Dock renders the icon at the standard visual
  size instead of as a full-bleed square.
- Canonicalized existing prompt-library roots before indexing so symlinked
  prompt directories no longer alternate stored path forms and rewrite
  `prompts.sqlite` whenever the app opens the selected prompt.
- Bumped app/package/crate version metadata to `0.22.0` for the Higgsfield CLI
  video, secondary output archive, proxy controls, and persistent archive
  numbering checkpoint.
- Added dedicated Higgsfield proxy controls with a General Proxy URL fallback,
  scoped CLI child-process environment variables, and explicit proxying for
  image/video downloads and the curl fallback.
- Changed secondary Higgsfield `{id}` numbering to scan matching files in the
  rendered template/date scope and continue after the highest existing serial,
  so an existing `004` produces `005` across app launches and media types.
- Added a default-off secondary Higgsfield output archive in General Settings.
  Successful Higgsfield CLI image/video jobs can now keep both the normal
  SozoCraft output and an atomic raw-provider copy, with sanitized
  `{higgsfield_filename}` naming, configurable `{id:N}` width, path-containment
  validation, and non-fatal archive diagnostics in metadata and the error log.
- Recover Higgsfield video creates when the CLI reports an ambiguous transport
  failure such as `request failed (no response received)`: SozoCraft now queries
  recent video jobs without resubmitting, requires one exact job-type,
  timestamp, prompt, option, and media-count match, then resumes normal polling
  and local MP4 download.
- Disable Stop for every active Higgsfield CLI image or video task because the
  CLI exposes no cancellation command, and replace the generic video
  local-monitoring note with a Higgsfield-specific explanation.
- Match the Generate audio label weight to the other video field labels.

## 2026-08-01

- Bumped app/package/crate version metadata to `0.21.0` for the first complete
  common-API video-generation checkpoint. Direct Volcengine Ark, xAI, and
  Google Gemini API routes cover the current Seedance, Grok Imagine, and Veo
  workflows; Higgsfield CLI video routing remains experimental pending broader
  end-to-end Standard/Fast/Mini and recovery-path validation.
- Fixed Higgsfield video job creation parsing for the CLI's top-level one-item
  UUID array response. The created job now enters normal polling/download instead
  of being recorded as an unidentifiable failed request.
- Added Higgsfield CLI as a selectable Seedance video platform. Standard, Fast,
  and Mini map to the official CLI job types/modes; text, Start, End, and local
  Reference inputs use asynchronous CLI jobs, bounded HTTPS MP4 downloads, and
  the existing local history/metadata pipeline.
- Replaced Seedance's disabled Settings model display with a persisted Default
  Video Model selector for Seedance 2.0, Fast, and Mini. The default initializes
  the main video panel and applies to both Ark and Higgsfield routing.
- Added Seedance 2.0 Fast and Seedance 2.0 Mini to the Ark video model selector,
  with model-aware 4–15 second duration and 480p/720p resolution limits while
  retaining 1080p on the flagship Seedance 2.0 model.
- Added Ark Assets API management for Seedance with separate local AK/SK
  credentials, Volcengine HMAC-SHA256 request signing, strict public-HTTPS URL
  import, default AIGC group creation/reuse, asset-ID return, Active asset
  selection, and validated `asset://asset-…` reference requests. The UI keeps
  local image upload separate because Ark imports assets from URLs rather than
  accepting local bytes.
- Hid Ark asset credentials and the Seedance asset picker because Volcengine
  currently requires enterprise verification to activate virtual identity
  assets; retained the native implementation for future entitled accounts.
- Send Veo's documented `personGeneration` value explicitly: `allow_all` for
  text-to-video and `allow_adult` for every workflow containing input images.
- Replaced the shared video single-image toggle with accessible per-thumbnail
  Reference/Start/End role menus across providers. Added strict Seedance and Veo
  start/end-frame request support, automatic valid role pairing, and Start/End
  badges while leaving ordinary references unlabelled.
- Fixed Google Veo starting-frame and reference-image requests to use the
  `bytesBase64Encoded` wire shape emitted by Google's Gen AI SDK; the live API
  rejects the `inlineData` shape shown in the REST guide.
- Surface Google Veo Responsible AI filtering reasons in failed video results
  and retain the sanitized provider response in the local error log.
- Added Google Veo 3.1 video generation through the existing Gemini API key,
  including text, starting-image, and up-to-three-reference workflows,
  provider-specific 4/6/8-second rules, 720p/1080p/4K output, async polling,
  allowlisted download validation, and native-audio messaging.
- Added Volcengine Ark Seedance 2.0 video generation with separate local Ark
  credentials, text/starting-image/up-to-nine-reference workflows, 5–15 second
  output, provider ratios and resolutions, generated-audio control, async task
  polling, and allowlisted MP4 downloads.
- Added provider-specific Video state and capability mapping with tab order
  Seedance, Grok Imagine, Google Veo while keeping Grok initially selected for
  compatibility with existing setups.

- Added the first video-generation vertical slice using xAI Grok Imagine Video,
  with text-to-video duration, aspect-ratio, and 480p/720p controls that reuse
  the existing prompt library and editor.
- Added Grok Imagine image-to-video with one official starting-image slot,
  shared upload/preview/removal UI, native file drops, validated inline image
  data, and metadata that records the input mode without retaining image bytes.
- Added one automatic video Input Images workflow: zero images selects text,
  one defaults to a starting frame with a contextual Reference override, and
  two to seven select reference-to-video. Reference mode caps duration at 10
  seconds, sends xAI's `reference_images` payload, and records non-secret input
  metadata.
- Added one shared frontend queue for image and video tasks, asynchronous xAI
  job polling, explicit local-only Stop semantics, local MP4 download, separate
  image/video history, and native video playback.
- Added backward-compatible media-aware batch persistence, adjacent video JSON
  metadata, bounded and host-validated xAI downloads, and exact-file Tauri asset
  protocol scoping for MP4 previews.
- Added focused frontend queue/request tests and Rust validation, response
  parsing, MP4, metadata-sanitization, and preview-boundary tests.

## 2026-05-14

- Fixed provider settings base URL handling so legacy OpenRouter URLs are moved out of the OpenAI field and Grok Imagine shows a default xAI API placeholder.
- Fixed output image gallery sizing so single portrait images keep their intrinsic aspect ratio without covering the image index and dimensions footer.
- Updated README project status from early MVP language to active pre-1.0 product hardening.
- Bumped app/package/crate version metadata to `0.20.1` for the output preview and provider settings fix checkpoint.

## 2026-05-13

- Added global/repo agent guidance for product-grade engineering standards and created a SozoCraft repo `AGENTS.md` with Tauri/React quality, security-boundary, validation, and documentation rules.
- Tightened Tauri security posture with a concrete CSP, native file read validation by extension/size, prompt-library path containment checks, and safer Higgsfield CLI executable validation/temp-file cleanup.
- Changed generation startup to render the current prompt source on demand so immediately clicking Run after an edit does not use stale debounced preview text.
- Split the prompt editor and native file-access boundary into focused modules, added a frontend Vitest regression suite for editor search/replace, and documented the new validation command.
- Polished narrow prompt editor/preview layouts and reorganized provider settings so config status, Higgsfield status, and Higgsfield timeout controls scan more cleanly.
- Added a TODO architecture roadmap for incremental module splitting before video generation and future provider work.
- Bumped app/package/crate version metadata to `0.20.0` for the product hardening and architecture cleanup checkpoint.
- Bumped app/package/crate version metadata to `0.19.1` for the prompt editor search/replace checkpoint.
- Added a compact prompt editor find/replace panel opened with `Cmd+F`/`Cmd+R` on macOS or `Ctrl+F`/`Ctrl+R` on Windows/Linux.
- Disabled autocorrect, autocapitalize, and spellcheck for prompt search, replace, title, and prompt-list search inputs so typed prompt/file terms are preserved.
- Bumped app/package/crate version metadata to `0.19.0` for the Higgsfield CLI image-generation checkpoint.
- Added Higgsfield CLI as an image-generation platform for Nano Banana, GPT-Image, and Grok Imagine, with CLI install/auth status checks and app-configured proxy forwarding.
- Added Higgsfield model-aware controls for CLI-supported aspect ratios, resolutions, quality/mode settings, reference-image limits, and Nano Banana Pro's optional Unlimited preference.
- Hardened Higgsfield result handling with retries for transient CloudFront reachability failures, robust result downloads with curl fallback, JSON-like prompt string encoding, and failure diagnostics that include job status/code when available.
- Fixed Higgsfield failure paths so uploaded reference-image URLs are not mistaken for successful output images when a job returns no real result URL.
- Bumped app/package/crate version metadata to `0.18.0` for the contextual drag/drop import checkpoint.
- Added contextual native file drops: Image Generation imports reference images, Prompt Editor imports dropped `.md`/`.txt` files as new prompts, and Output Images imports reusable prompt metadata from images.
- Added SozoCraft PNG metadata restore so dropped output images can recreate the prompt snapshot, restore provider/model/options, and switch to the matching image provider tab.
- Added prompt-list drag-to-editor includes, inserting scoped `{# tag/path:title}` references at the drop point.
- Show real loaded output dimensions next to image indexes, such as `#1 (1024 x 1536)`.

## 2026-05-12

- Bumped app/package/crate version metadata to `0.16.6` for the image-provider tab icon checkpoint.
- Added provider SVG icons to the Image Generation tabs with compact responsive labels that collapse inactive tab names at narrow panel widths.
- Bumped app/package/crate version metadata to `0.16.5` for the macOS Dock icon sizing checkpoint.
- Adjusted the macOS-specific `icon.icns` footprint so Dock/Finder sizing matches neighboring app icons while keeping full-bleed PNG and toolbar assets unchanged.
- Bumped app/package/crate version metadata to `0.16.4` for the refreshed SozoCraft icon checkpoint.
- Replaced the Tauri bundle icons and in-app toolbar icon with the adjusted full-bleed creative icon asset.
- Bumped app/package/crate version metadata to `0.16.3` for the prompt editor alignment and prompt index stability checkpoint.
- Fixed DSL prompt editor overlay alignment by synchronizing textarea/highlight viewport metrics, scrollbar gutters, scroll position, and IME composition visibility.
- Changed prompt-library indexing so unchanged prompt files do not rewrite `~/.sozocraft/prompts.sqlite` during startup scans or prompt reads.

## 2026-05-11

- Bumped app/package/crate version metadata to `0.16.1` for the output gallery layout checkpoint.
- Fixed active batch gallery alignment so generated images use stable grid columns, keep their index labels below the image, and avoid stretching tall rows in large windows.
- Bumped app/package/crate version metadata to `0.16.0` for the GPT-Image platform routing checkpoint.
- Added a GPT-Image API Platform setting with separate OpenAI and OpenRouter credentials/base URLs; OpenRouter routes through chat completions with image modalities and keeps provider proxy behavior independent.
- Stopped autosaving API keys during general settings autosave so provider keys persist only through their Save Key buttons.
- Fixed DSL highlighting so JSON `"prompt"` keys are not highlighted; only `prompt = { ... }` block declarations are treated as DSL keywords.
- Changed prompt-library startup expansion so only the restored prompt's tag folder path opens while unrelated tag folders start collapsed.
- Added an OpenRouter HTTP/1.1 transport compatibility path for local proxies that close TLS streams without `close_notify`.

## 2026-05-10

- Bumped app/package/crate version metadata to `0.15.0` for the provider-option, GPT-Image sizing, and prompt-rendering checkpoint.
- Updated GPT-Image size handling for OpenAI's current `gpt-image-2` guidance: the UI now lists the documented popular 1K/2K/4K sizes, and the backend accepts any size matching the documented constraints.
- Added aspect-ratio labels to GPT-Image size options, such as `2:3 (1024x1536)`, while preserving exact size values for direct OpenAI requests.
- Added OpenRouter `image_config` mapping for GPT-Image requests so selected OpenAI sizes are forwarded as OpenRouter aspect-ratio and 1K/2K/4K size buckets instead of being dropped.
- Preserved generation model/options per provider tab so switching away from GPT-Image, Nano Banana, or Grok Imagine and back restores the provider's previous controls.
- Separated reference-image selections per image provider so Nano Banana, GPT-Image, and Grok Imagine keep independent upload lists when switching tabs.
- Tightened prompt-list row spacing while preserving the existing compact desktop tool styling.
- Fixed DSL plain-body rendering so `// {# ... }` comments out include directives instead of appearing in Preview.

## 2026-05-09

- Updated the Grok Imagine default model to `grok-imagine-image-quality` per xAI's May 2026 image-generation guidance, while keeping `grok-imagine-image` selectable as the standard model.
- Bumped app/package/crate version metadata to `0.14.1` for the app icon checkpoint.
- Added cross-platform Tauri bundle icons from the prepared SozoCraft assets, with macOS/Windows icon formats and resized transparent padding for Dock fit.
- Replaced the toolbar letter badge with the SozoCraft app icon asset.
- Bumped app/package/crate version metadata to `0.14.0` for the prompt tag rename and scoped include checkpoint.
- Added prompt tag-folder renaming from the library sidebar, including descendant tag paths and legacy frontmatter tag updates.
- Changed scoped prompt includes to the canonical `{# tag/path:title}` form with quoted tag/title support, while keeping deprecated `{# tag/path/title}` resolution as a fallback.
- Removed `include`, `true`, `false`, and `null` from DSL syntax highlighting; includes are represented by `{# ... }` markers and the DSL is not JSON/code.
- Removed bold DSL highlight styling so the overlay text metrics match the textarea caret more closely.

## 2026-05-05

- Bumped app/package/crate version metadata to `0.13.0` for the prompt editor workflow and generation queue checkpoint.
- Added queued generation submissions, active-task cancellation, Stop/queue toolbar hints, and cancelled task status handling.
- Reworked Settings into autosaved General, Prompts, and Providers sections with provider-specific proxy toggles, provider timeouts, top config status, and output filename template placement under General.
- Added Prompt Editor-only mode, DSL syntax highlighting, rendered prompt export by chosen path, preview placement controls, and right/hidden/bottom preview layout fixes for the prompt tags row.
- Changed history row clicks to expand inline history thumbnails without replacing the active output preview.
- Added explicit prompt include cycle detection in addition to the existing include depth cap.

## 2026-05-02

- Bumped app/package/crate version metadata to `0.12.1` for the UTF-8 PNG metadata checkpoint.
- Changed generated PNG metadata embedding from Latin-1 `tEXt` chunks to UTF-8 `iTXt` chunks so Chinese and other non-Latin prompt text round-trips correctly.

## 2026-05-01

- Bumped app/package/crate version metadata to `0.12.0` for the Fedora setup, prompt metadata portability, and reference-image drag/drop checkpoint.
- Bumped app/package/crate version metadata to `0.11.0` for the prompt library and DSL editor checkpoint.
- Fixed prompt-library rescans so synced SQLite metadata survives when the prompt directory root changes across machines, such as macOS `~/.sozocraft/prompts` to Fedora `~/.sozocraft/prompts`.
- Added drag-and-drop image import on the reference-image add tile, using Tauri's native file-drop event so it works in Linux desktop webviews while reusing the existing picker validation and per-model image limits.
- Added the first real prompt-library/editor milestone: markdown prompt files live under the configurable prompt directory, defaulting to `~/.sozocraft/prompts`, with a rebuildable SQLite metadata index in app data.
- Added YAML-style prompt file frontmatter for `name`, `tags`, `description`, `createdAt`, `updatedAt`, and `schemaVersion`; prompt files intentionally do not use a user-facing version counter.
- Added ComfyUI Banana Studio-compatible prompt rendering for simple `name = value` variables and the first `prompt = { ... }` / `prompt { ... }` block, with plain markdown-body fallback.
- Replaced the placeholder prompt sidebar with create/search/select/refresh/delete actions and debounced autosave state.
- Changed generation to send the rendered prompt to providers while preserving the full markdown source in `promptSnapshot` metadata.
- Revised prompt storage so new prompt files are UUID-named markdown bodies, while title/tags/timestamps live in `~/.sozocraft/prompts.sqlite`; legacy YAML frontmatter files are stripped in the editor and indexed for migration.
- Added title and tags inputs, nested slash-tag library grouping, updated/name sort controls, a resizable prompt-library pane, last-open prompt restoration, and auto-creation of an `Untitled Prompt` file when the library is empty.
- Fixed empty `prompt = {}` blocks so they render to an empty prompt instead of falling back to the original block text.
- Added a persisted Prompt Editor DSL toggle under `[prompts].dsl_enabled`; when off, the rendered prompt is the exact editor text.
- Simplified the prompt sidebar controls by removing refresh, compacting sort controls to icon buttons, and moving delete to a hover action on prompt rows.
- Changed prompt title saving so title edits commit on blur instead of during typing.
- Removed tags from prompt list item rows and added DSL prompt includes by title with `{#prompt title}` syntax.

## 2026-04-30

- Bumped app/package/crate version metadata to `0.10.0` for the reference-image compression and prompt race fix checkpoint.
- Fixed a prompt race where pressing Run immediately after editing could send the previous prompt; the Run path now reads from a live prompt ref updated directly by the textarea change handler.

## 2026-04-29

- Added backend reference-image optimization before provider dispatch: large non-alpha PNG/JPEG uploads are cached as quality-85 JPEGs with a 1600 px max long edge under `~/.sozocraft/cache/reference-images`, with opportunistic cleanup for entries older than about 30 days. WebP and transparent inputs pass through unchanged.
- Bumped app/package/crate version metadata to `0.9.0` for the completed GPT-Image OpenRouter and reference-image checkpoint.
- Enabled GPT-Image reference images with a 16-image limit. OpenAI-compatible endpoints use multipart `/images/edits` `image[]` inputs; OpenRouter endpoints use chat message image data URLs.
- Fixed GPT-Image response parsing for OpenRouter/OpenAI shape mismatches: OpenAI Image API `data[].b64_json`, OpenAI Responses `image_generation_call.result`, and OpenRouter `choices[].message.images[]` data URLs are now accepted. OpenRouter model API page URLs are routed through `/api/v1/chat/completions` with image modalities.
- Bumped app/package/crate version metadata to `0.8.0` for the multi-provider image generation checkpoint. GPT-Image generation is wired but remains unfinished until live endpoint validation passes.
- Added active GPT-Image and Grok Imagine image provider tabs alongside Nano Banana, with text-to-image generation routed through provider-specific Rust clients.
- Added OpenAI and xAI API key/base URL settings in the full-page Settings view; settings now replaces the workspace instead of expanding inline.
- Changed `Save Settings` to also persist any non-empty provider API key fields so users do not have to click each per-key save button first.
- Fixed OpenAI/xAI API key saves by avoiding a frontend name collision where React state setters shadowed the Tauri persistence functions.
- Aligned Grok Imagine options with xAI image docs: full aspect-ratio list, `1k`/`2k` resolution, no-op `quality` selector, API `n` usage for batches, and up to 5 reference images through `/v1/images/edits` without masks.
- Changed the status bar provider label for Grok Imagine from `Grok Imagine` to `xAI` while keeping the tab/model label as `Grok Imagine`.
- Updated the output preview gallery so single images scale down to fit the available preview height instead of creating an internal vertical scrollbar.
- Removed the Seed generation option and stopped sending Gemini `seed`, since current Nano Banana image generation does not expose a supported seed control.
- Narrowed GPT-Image to `gpt-image-2` only, with documented `size` and `quality` controls; live generation remains marked unfinished until tested against the target OpenAI-compatible endpoint.
- Initially kept GPT-Image reference-image editing out of scope before enabling it in the follow-up fix.
- Added an in-app image lightbox for reference images, output gallery images, and output history thumbnails with Esc/backdrop close and subtle arrow-key/click navigation.
- Added append-only generation failure logging to `~/.sozocraft/error.log` with JSON-lines entries for client setup, request, and no-image failures.
- Added Gemini REST `safetySettings` with `BLOCK_NONE` for the adjustable sexually explicit category.
- Expanded the `Gemini returned no image data.` failure path to include prompt feedback, candidate finish reasons/messages, safety ratings, and text response snippets when Gemini returns them without inline image parts.

## 2026-04-28 (session 4)

- Bumped app/package/crate version metadata to `0.6.0` for the reference-image and architecture checkpoint.
- Implemented reference image upload in the generation panel with a compact add tile, thumbnail tiles, per-model max counts, and inline Gemini request payloads.
- Split frontend UI out of `App.tsx` into panel components, shared UI primitives, focused hooks, utilities, and a Gemini image model catalog.
- Split backend Gemini model capability constants into `gemini_models.rs`, leaving `models.rs` focused on serializable app/request/history types.
- Added `spec/ui.md` and `docs/architecture.md` to document current UI conventions and module boundaries.
- Updated Gemini image option controls from the current official Gemini image-generation docs: model changes now clamp aspect ratio, image size, and thinking options to the selected model's supported profile.
- Enforced PNG as the saved output format for generated images so metadata embedding is always available.
- Updated PNG metadata schema: `prompt` stores the rendered model prompt, and the `sozocraft` JSON chunk now includes `schemaVersion`, `promptSnapshot`, and `renderedPrompt`.
- Added `promptSnapshot` to generation requests for future PromptCraft DSL source retention; current UI sends the plain prompt as both source and rendered prompt.

## 2026-04-28 (session 3)

- Bumped app/package/crate version metadata to `0.4.0` for the SozoCraft rename checkpoint.
- Completed the repository/package/product rename to SozoCraft / `sozocraft`.
- Updated Tauri product name, window title, bundle identifier, Rust crate/lib names, npm package name, visible UI copy, docs, and config examples.
- App UI name/logo uses the stylized `SōzōCraft` spelling while repo/package identifiers remain ASCII.
- New local config/state paths use `~/.sozocraft/config.toml` and `SozoCraft/state.json`.
- New PNG metadata tEXt chunks use `sozocraft` as the app metadata key.

## 2026-04-28 (session 2)

- Preview area is blank on startup; only shows a batch after the user explicitly generates or clicks a history row. Replaced `expandedBatch ?? filteredBatches[0]` fallback with a dedicated `previewBatchId` state (null on startup). Generation sets it to the new batch; history-row click sets it to that batch.
- Resize handle for the history drawer is now `position: absolute` and transparent — no longer renders as a visible extra bar above the History toggle.
- Removed card border/border-radius from preview gallery image tiles; image fills full tile width. Gallery `align-content` changed to `flex-start`.
- Single-image batch uses `gallery-single` class: tile takes 100% gallery width instead of 50%.
- Batch info bar moved from top heading to bottom-center of the preview area with 16 px bottom padding (`batch-info-bar`).

## 2026-04-28

- Removed `mimeType: "image/png"` from `imageConfig` request — API returned 400. Client-side JPEG→PNG conversion (`image_meta::to_png`) is the only path now.
- Removed sidecar `.json` file output; metadata is embedded directly in the PNG tEXt chunks only.
- History panel converted to a collapsible bottom drawer: collapsed = 32px bar showing "History" label; click to open at 280px default; height is resizable by dragging the top handle.
- Preview area (upper section) now follows the selected history batch: clicking a row updates the gallery above. Falls back to the latest batch for the current date when nothing is selected. `expandedBatchId` is cleared on date change and after each new generation.
- Error messages from failed generation are shown inline in the output preview area (red banner) in addition to the status bar.
- Added `image` crate (JPEG/PNG codec only) for client-side format conversion.
- Output images are now always PNG: non-PNG responses (JPEG/WebP) are converted via `image_meta::to_png` before saving.
- Changed PNG tEXt embedding from a single `sozocraft` chunk to two chunks: `prompt` (raw prompt text as sent to the API) and `sozocraft` (generation metadata without `promptSnapshot`, `filename`, `outputTemplate`, `path`).

## 2026-04-27 (session 3)

- Fixed status bar Provider/Model alignment: switched `.statusbar` to `display: grid; grid-template-columns: 1fr auto 1fr` so the center item is geometrically centered.
- Removed `−1 = model default` hint below the Temperature field.
- Removed live template example preview from the Output panel (validation warnings still shown).
- Refactored Output panel layout: preview area is `flex: 0 0 40%` fixed height; history section is `flex: 1` with `overflow-y: auto` inside `.history-section` wrapper — expanding rows no longer shift the gallery.
- History item click now expands inline thumbnails within the row instead of updating the top preview; `failedImagePaths` tracked in App shows "File not found" for missing files.
- Batch title format changed to `2026-04-27 23:44:23 - Gemini / Nano Banana 2 - bc6ae5` (with `(batch)` suffix for multi-image results).
- History list defaults to today's tasks only; date navigation bar (`‹ Today ›`) lets users browse other days.
- History row text reduced to `11.5px`/`32px` rows; list scrolls within its section.
- Lifted `historyDate` to App state so `previewBatch = filteredBatches[0]`; preview and history always show the same date's data.
- Gallery images centered via `flex-wrap: wrap; justify-content: center; align-content: center`.
- Model select field spans full width of the 2-column form grid (`grid-column: 1 / -1`).

## 2026-04-27 (session 2)

- Added `save_output_template` Tauri command that write-modify-writes only the `output.template` key in `~/.sozocraft/config.toml`; hooked to `onBlur` on the filename template input in the Output panel.
- Restructured toolbar to a 3-column grid (`toolbar-left` / `toolbar-center` / `toolbar-right`): brand stays left, Run/Stop are centered, Image/Video mode switch + Settings button are right-aligned.
- Removed batch stepper and StatusPill from the toolbar; StatusPill and Provider/Model info now live exclusively in the status bar.
- Added Image/Video mode switch (Video disabled, placeholder for v0.2) to the right side of the toolbar.
- Replaced flat `MODELS` / `ASPECT_RATIOS` / `IMAGE_SIZES` constants with per-model `MODEL_CONFIGS` record that controls available aspect ratios, image sizes (null = hidden), and whether the Thinking field is shown.
- Changed generation option defaults: aspect ratio → 4:3, image size → 2K, temperature → −1 (model default / not sent to API), thinking → HIGH.
- Fixed temperature guard in `gemini.rs`: values < 0 are no longer forwarded to the Gemini API.
- Auto-generate random seed when seed input is empty at generation time; populated value shown in the seed field after run.
- Added `src-tauri/src/image_meta.rs`: PNG tEXt chunk embedding with inline CRC32 (IEEE 802.3, no external deps); sidecar JSON is now also embedded in PNG output files as a `sozocraft` tEXt chunk for future drag-drop metadata loading (ComfyUI-style).
- Added `field-hint` style shown below Temperature input when value is −1.

## 2026-04-27

- Made `{extension}` optional in output filename templates; the MIME-detected extension is appended automatically when the token is absent.
- Removed the corresponding validation gate that previously rejected templates without `{extension}`.
- Added per-image sidecar JSON files (`<image>.png.json`) saved alongside each output image, containing prompt source/snapshot, provider, model, generation options, filename template, batch/image timestamps, and Gemini response metadata.
- Added `get_config_status` Tauri command returning the active `~/.sozocraft/config.toml` path, Gemini API key presence, and proxy configuration status.
- Added config status panel inside SettingsPanel showing the three config indicators as coloured badges.
- Added live template validation feedback in the Output Images panel: flags unsupported/uppercase date tokens and shows a rendered example of the current template.
- Made failed batch history entries expandable to show the full provider error text inline.

## 2026-04-26

- Scaffolded SozoCraft `0.1.0` MVP plan into a Tauri 2 + React + TypeScript + Rust desktop app.
- Added Rust backend modules for state persistence, local Gemini config, Gemini generation, filename template resolution, and output image saving.
- Added a three-column desktop UI for prompt editing, Nano Banana generation controls, and output gallery/history.
- Kept PromptCraft DSL, Prompt Bridge, ComfyUI, GPT-Image, Grok Imagine, reference image upload, and video generation as roadmap items.
- Switched local configuration to `~/.sozocraft/config.toml`, including Gemini API key, model, output path, proxy, and timeout.
- Added resizable workspace columns and a resizable prompt preview pane.
- Updated filename handling to use Unicode-style date tokens such as `yyyyMMdd_HHmmss`, local-time output names, batch-local image ids like `001`, and Gemini-friendly filename aliases.
- Added `TODO.md` with the next stabilization and PromptCraft integration plan.
