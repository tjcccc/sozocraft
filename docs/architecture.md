# SozoCraft Architecture

## Frontend

- `src/App.tsx` wires app-level layout, toolbar actions, panel composition, and status footer.
- `src/components/` contains UI panels and shared primitives.
- `src/hooks/` contains reusable state/effect workflows:
  - `useAppState` loads and saves app settings/state.
  - `useQuickPrompts` owns the separate eight-tab scratchpad and explicit library handoff.
  - `useGeneration` owns image option state and image request construction.
  - `useVideoGeneration` owns per-provider video state and video request construction.
  - `useGenerationQueue` serializes image and video tasks through one queue and cancellation path.
  - `useHistoryDate` filters batches by selected history date.
  - `useImagePreviews` loads saved image files into data URLs.
  - `useVideoPreviews` prepares exact history-backed MP4 paths for native playback.
  - `useModelOptions` clamps generation options to the selected model.
- `src/models/geminiImageModels.ts` is the frontend Gemini image model capability catalog.
- `src/models/imageProviders.ts` is the frontend provider catalog for Nano Banana,
  GPT-Image, and Grok Imagine.
- `src/models/videoProviders.ts` is the capability catalog for Seedance, Grok
  Imagine, and Google Veo.
- `src/utils/` contains pure formatting, validation, and numeric helpers.

## Backend

- `src-tauri/src/bin/sozocraft-cli.rs` is a headless binary. `cli/arguments.rs`
  and `cli/image_arguments.rs` own its command contracts. `cli/image_request.rs`
  validates image models, platform options, and decoded references; `cli/image.rs`
  reuses desktop provider dispatch without desktop history or prompt-index writes.
  `cli/input.rs` and `cli/output.rs` share input reading and atomic file publication.
  `cli/video_models.rs` maps models, platforms, reference limits, and safe job IDs.
  `cli/video.rs` validates inputs, loads shared provider config, dispatches
  Veo/Omni, Seedance (Ark/Higgsfield), and Grok video requests, monitors existing jobs,
  and publishes MP4 files without overwriting, using the shared desktop output
  template by default. It does not load or modify desktop
  history or the prompt SQLite index. See `docs/agent-cli.md`.

- `src-tauri/src/models.rs` contains serializable app/request/history types.
- `src-tauri/src/video_provider.rs` shares video clients, config routing, credential
  loading, and normalized polling between the desktop workflow and agent CLI.
- `src-tauri/src/gemini_models.rs` contains Gemini image model capability constants.
- `src-tauri/src/gemini.rs` builds Gemini requests, parses responses, and guards model-specific options.
- `src-tauri/src/openai_image.rs` builds OpenAI Image API generation requests,
  routes OpenRouter model API page URLs through OpenRouter chat completions, and
  parses OpenAI Image API, OpenAI Responses API, and OpenRouter chat image
  payloads.
- `src-tauri/src/xai_image.rs` builds xAI Grok Imagine generation requests and
  parses base64 image responses.
- `src-tauri/src/xai_video.rs` starts and polls xAI Grok Imagine video jobs,
  validates result URLs, and downloads bounded MP4 output.
- `src-tauri/src/google_omni.rs` maps Gemini Omni Interactions URI delivery,
  frame/reference roles, and file readiness, reusing the bounded Google MP4
  downloader. URI video delivery enables Google interaction storage, as required
  by the API. Google Video routes by validated model ID while retaining the
  persisted `google-veo` provider ID for compatibility.
- `src-tauri/src/google_veo.rs` maps Gemini API Veo long-running operations and
  validates Google-hosted output downloads.
- `src-tauri/src/seedance_video.rs` maps Volcengine Ark Seedance content tasks
  and validates Volcengine-hosted output downloads.
- `src-tauri/src/higgsfield_video.rs` maps the shared Seedance UI models to
  Higgsfield CLI job types, materializes validated local media inputs for CLI
  auto-upload, polls jobs, and downloads bounded HTTPS MP4 results.
- `src-tauri/src/higgsfield_output.rs` owns the optional atomic secondary archive
  for raw Higgsfield image and video results, including original provider
  filenames and archive-root path validation.
- `src-tauri/src/video_generation.rs` owns text-, image-, and reference-to-video
  job orchestration, local MP4 and JSON metadata persistence, history state
  (saved before submission and again once a job ID exists), and failure logging.
- `src-tauri/src/experimental_image.rs` owns the Experimental image mode: the
  trial-model capability table shared by desktop and CLI validation, and the
  OpenRouter Images API client with settings-owned, https-only endpoints.
- `src-tauri/src/video_recovery.rs` settles batches interrupted by a restart and
  resumes stored Higgsfield video jobs by batch ID without resubmitting them.
- `src-tauri/src/image_meta.rs` handles PNG conversion and metadata embedding.
- `src-tauri/src/local_config.rs` manages `~/.sozocraft/config.toml`.
- `src-tauri/src/macos_app_icon.rs` keeps the running macOS Dock icon synchronized
  with the current system light or dark appearance.
- `src-tauri/src/app_state.rs` manages local app state under the platform data directory.
- `src-tauri/src/prompt_library.rs` manages markdown prompt files, prompt
  rendering, and the local SQLite prompt index.

## Data Contract

- Generated image outputs default to PNG. GPT Image 2.6 on OpenAI or Higgsfield can also
  return animated GIFs, which are validated and saved byte-for-byte. Generated
  video outputs are saved as MP4 files with adjacent `.mp4.json` metadata.
- When enabled, Higgsfield CLI results are also copied to a separate absolute
  archive root. Images retain the unconverted provider bytes and videos retain
  the downloaded MP4; archive failures are non-fatal and recorded in metadata
  and the local error log. Archive `{id}` tokens continue from the highest
  matching existing file in the active rendered template scope.
- PNG metadata stores `prompt` and `sozocraft` as uncompressed UTF-8 `iTXt` chunks so non-Latin prompt text round-trips without mojibake.
- The `sozocraft` JSON chunk includes `schemaVersion`, `promptSnapshot`, `renderedPrompt`, provider/model/options, ids, timestamps, and response metadata.
- Until PromptCraft DSL rendering exists, `promptSnapshot` and `renderedPrompt` carry the same prompt text.
- Prompt markdown files live under the configured prompt directory and use
  UUID filenames for stable identity. SQLite metadata lives at
  `~/.sozocraft/prompts.sqlite` and stores titles, tags, timestamps, and search
  data.
- Prompt generation sends the rendered prompt to providers and stores the full
  markdown source as `promptSnapshot`.
- Persisted generation batches carry an `image` or `video` media discriminator;
  missing discriminators in pre-video state files default to `image`.

## Boundaries

- Frontend option clamping improves UX, but backend request building is the source of safety for API payloads.
- Image-generation references and role-assigned video reference, starting, and
  ending images are selected in the frontend, stored as browser data URLs/base64
  payloads for the current run, and sent to the backend as inline image data.
- Video input mode is derived from per-image roles: no images is text, any
  Start assignment is image-to-video, a Start/End pair is frame-to-video, and
  otherwise the images are references. Frontend transitions keep provider role
  combinations valid; Rust validates the same boundary authoritatively.
- Reference images are enabled for Nano Banana, GPT-Image, and Grok Imagine.
  GPT-Image reference-image runs use OpenAI-compatible multipart
  `/images/edits` requests for OpenAI Image API endpoints and chat
  `image_url` data URLs for OpenRouter. Grok Imagine reference-image runs use
  xAI's JSON `/v1/images/edits` endpoint with data URI image objects and no mask
  support.
- Keep frontend and backend Gemini model capability catalogs synchronized when the official API changes.
- Video result URLs must use HTTPS on the selected provider's allowlisted hosts;
  downloads are size- and MP4-signature-checked, and temporary URLs are removed
  from persisted metadata.
- Grok Imagine image-to-video accepts one validated PNG, JPEG, or WebP starting
  image under xAI's singular `image` field. Reference-to-video accepts one to
  seven validated images under `reference_images`, caps duration at 10 seconds,
  and cannot be mixed with the starting-image mode.
- Google Veo uses the existing Gemini credential and supports 4/6/8 seconds at
  720p, eight seconds at 1080p/4K or with up to three references, and always-on
  native audio. Veo 3.1 Lite uses the same client with 720p/1080p only,
  eight seconds required for 1080p, and frame inputs instead of asset references.
  Requests explicitly use `personGeneration: allow_all` for text
  input and `allow_adult` for workflows containing images.
- Seedance routes through either a separate local Ark credential or the
  authenticated Higgsfield CLI. Both routes accept one starting frame, a
  start/end-frame pair, or up to nine references and expose the same shared
  duration, ratio, resolution, and generated-audio controls. Higgsfield local
  media paths are auto-uploaded by the CLI; Soul IDs are not accepted by the
  current Seedance CLI schemas. The direct Ark route is supported; the
  Higgsfield video adapter remains experimental until Standard, Fast, Mini, and
  interrupted-job recovery receive broader end-to-end validation. An ambiguous
  create transport failure triggers a read-only recent-job lookup rather than a
  paid retry; recovery requires one exact match across creation time, job type,
  prompt, options, and media count.
- Higgsfield has a dedicated proxy toggle and optional URL with a General Proxy
  URL fallback. The effective value is scoped to CLI child-process proxy
  environment variables and explicit image/video result-download clients.
- The asset protocol starts with an empty scope. A preview command validates an
  exact regular MP4 against saved generation history before allowing that file.
- Avoid adding global state libraries, generated schemas, or routing until the app has a concrete need.

## Quick draft persistence

Quick tabs use `~/.sozocraft/quick-prompts/`, never the prompt directory or SQLite
index. `quick_prompts.rs` validates a maximum of eight UUID-keyed tabs (1 MB each),
loads regular files only, and serializes writes behind a mutex. Timestamped Markdown
files are written before atomically replacing `workspace.json`; only then are the
previous manifest’s files removed. Tab selection, mode, and pending library-draft
metadata survive restart. Errors preserve the last committed manifest.

The main-window capability includes `core:window:allow-destroy` so the close-request
handler can flush Quick drafts before closing the window. Failed flushes keep the
window open. No filesystem or shell permissions are added to the renderer.
