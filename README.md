# SozoCraft

SozoCraft is a macOS-first, cross-platform desktop AI visual generation studio and prompt management workspace.

The name comes from Japanese `sōzō` / `souzou`, evoking both imagination
(`想像`) and creation (`創造`).

SozoCraft is now beyond its early MVP stage. The project is in active pre-1.0
product hardening, with the remaining work focused on reliability, packaging,
workflow polish, and completing the video-generation track.

The current app includes:

- Tauri 2 desktop shell
- React + TypeScript frontend
- Rust backend
- Gemini and Higgsfield CLI image generation for Nano Banana / Nano Banana Pro
- OpenAI GPT-Image text-to-image generation
- xAI Grok Imagine text-to-image generation
- Experimental image mode for trying other providers' models through
  OpenRouter, starting with Meta Muse Image
- Seedance, Grok Imagine, and Google Veo text-, image-, and reference-to-video
  generation with local MP4 output
- local output saving
- recent generation history
- plain prompt editing with a future-ready PromptCraft DSL path

## Requirements

- Node.js 24+
- pnpm 12.8.1 (pinned in `package.json`; use Corepack)
- Rust 1.94+
- Tauri desktop prerequisites for your OS

Linux support is intended to target Fedora Wayland first.

On Fedora, install the native Tauri/WebKitGTK development packages before
running `pnpm tauri:dev`:

```bash
sudo dnf install webkit2gtk4.1-devel \
  openssl-devel \
  curl \
  wget \
  file \
  libappindicator-gtk3-devel \
  librsvg2-devel \
  libxdo-devel
sudo dnf group install "c-development"
```

## Run Locally

Install dependencies:

```bash
pnpm install
```

Run the desktop app:

```bash
pnpm tauri:dev
```

Build a debug macOS `.app` bundle for local testing:

```bash
pnpm tauri:build:app
```

The debug bundle is written to:

```text
src-tauri/target/debug/bundle/macos/SozoCraft.app
```

Build an optimized release macOS `.app` bundle:

```bash
pnpm tauri build --bundles app
```

The release bundle is written to:

```text
src-tauri/target/release/bundle/macos/SozoCraft.app
```

The release command creates the production-optimized application binary. Code
signing and Apple notarization are separate packaging requirements when the app
will be distributed to other Macs.

Build a release Fedora `.rpm` package (run on Fedora; Linux bundles cannot be
cross-built from macOS):

```bash
pnpm tauri:build:rpm
sudo dnf install ./src-tauri/target/release/bundle/rpm/SozoCraft-*.rpm
```

The package installs the binaries to `/usr/bin`, a `SozoCraft.desktop` launcher
for GNOME Activities, and hicolor icons, and requires `webkit2gtk4.1` and `gtk3`
at runtime. The launcher's `StartupWMClass` matches the binary name so GNOME
groups the running window under the launcher icon. Remove it with
`sudo dnf remove sozo-craft` (Tauri kebab-cases the product name).

Frontend-only development:

```bash
pnpm dev
```

## Agent CLI

PixelLab support is CLI-only and intended primarily for AI agents automating
character rotation and animation workflows. Human users can work directly on
[the official PixelLab website](https://pixellab.ai). SozoCraft's desktop UI has
no PixelLab controls. Agent setup, commands, and job recovery are documented in
[the PixelLab CLI guide](docs/agent-cli.md#pixellab-characters-and-animation-cli-only).

Install or update the release CLI with `pnpm cli:install` (or `npm run cli:install`).
The installer verifies the command and reports PATH setup issues. For Rust-only
setup without Node, use the Cargo command in [the agent CLI guide](docs/agent-cli.md).

Agents can generate images with `sozocraft-cli image generate`, using the app's
configured Gemini, OpenAI/OpenRouter, xAI, or Higgsfield route and credentials.
Model selection, reference images, PNG output, and dry-run validation are supported.
For example:

```bash
sozocraft-cli image generate \
  --model gemini-3.1-flash-image-preview \
  --prompt "Pixel-art character contact pose, fixed camera, solid background" \
  --size 1K --aspect-ratio 1:1 --output ./outputs/contact.png --dry-run
```

Agents can also generate videos with Google Veo/Omni, Seedance through Ark or
Higgsfield, and Grok Imagine Video through xAI. The CLI reads the same
`~/.sozocraft/config.toml`, including provider credentials, platform routing,
base URL, proxy settings, timeout, and output directory. Save the returned
model/platform/operation tuple; Seedance recovery requires `--platform`.

```bash
pnpm cli:build
./src-tauri/target/debug/sozocraft-cli video generate \
  --model veo-3.1-generate-preview \
  --prompt "Pixel-art character walking in place, fixed camera, solid background" \
  --output ./outputs/pixel-walk.mp4
```

Use `--dry-run` to validate without a paid request. See
[the agent CLI guide](docs/agent-cli.md) for image generation, reference inputs, Omni examples,
newline-delimited JSON output, and resuming existing jobs.

## Configuration

Open the settings button in the top toolbar to switch to the full-page settings view and configure:

- Gemini API key
- OpenAI API key
- xAI API key
- Seedance video platform and default model (Volcengine Ark or Higgsfield CLI)
- Volcengine Ark API key when Seedance uses Ark
- default image model per provider
- output directory
- optional Gemini-compatible base URL
- optional OpenAI-compatible base URL
- optional xAI-compatible base URL
- optional Volcengine Ark base URL
- optional Higgsfield CLI path and API platform routing for supported image and Seedance video providers
- optional proxy URL, for example `http://127.0.0.1:7890`
- provider proxy toggles
- provider timeouts
- prompt library directory
- prompt editor-only mode and prompt preview placement

The Settings sidebar includes links under Providers for Nano Banana, GPT-Image,
Grok Imagine, and Seedance Video. Shared Higgsfield CLI configuration lives
under Platforms. Each link jumps directly to its configuration section.

SozoCraft stores local configuration in:

```text
~/.sozocraft/config.toml
```

Generation failures are appended to:

```text
~/.sozocraft/error.log
```

The log is JSON-lines formatted and is local-only. It records timestamps, batch
ids, model/proxy settings, failure class, and sanitized provider error details;
it does not record API keys or prompt text.

Example:

```toml
[gemini]
api_key = "your_gemini_api_key_here"
default_model = "gemini-3-pro-image-preview"
base_url = "https://generativelanguage.googleapis.com/v1beta/models"
proxy_url = "http://127.0.0.1:7890"
proxy_enabled = true
timeout_seconds = 180

[openai]
api_key = "your_openai_api_key_here"
api_platform = "openai"
default_model = "gpt-image-2.6-flare"
base_url = "https://api.openai.com/v1"
proxy_enabled = true
timeout_seconds = 180

[openrouter]
api_key = "your_openrouter_api_key_here"
base_url = "https://openrouter.ai/api/v1"
proxy_enabled = true
timeout_seconds = 180

[experimental]
default_model = "meta/muse-image"

[xai]
api_key = "your_xai_api_key_here"
default_model = "grok-imagine-image-2.0"
base_url = "https://api.x.ai/v1"
proxy_enabled = true
timeout_seconds = 180

[ark]
api_key = "your_ark_model_api_key_here"
api_platform = "ark"
default_model = "doubao-seedance-2-0-260128"
base_url = "https://ark.cn-beijing.volces.com/api/v3"
proxy_enabled = true
timeout_seconds = 180

[higgsfield]
cli_path = "higgsfield"
proxy_enabled = true
proxy_url = "http://127.0.0.1:7890"
output_enabled = false
output_directory = "/Users/you/Pictures/Higgsfield"
output_template = "{yyMMdd} {id:3} {higgsfield_filename}"

[output]
directory = "/Users/you/Pictures/SozoCraft"
template = "{yyMMdd}/{provider}_{model}_{datetime:yyyyMMdd_HHmmss}_{id}.{extension}"

[prompts]
directory = "/Users/you/.sozocraft/prompts"
dsl_enabled = true
editor_only = false
preview_placement = "bottom"
```

The config file is local-only and must not be committed. API keys are never stored in project files.

Non-secret app state is stored in the platform local data directory under `SozoCraft/state.json`. Generated images and videos are saved to the configured output directory.

## Prompt Library

SozoCraft can work as a standalone local prompt editor. Prompt files are
markdown files stored in the configured prompt directory, which defaults to:

```text
~/.sozocraft/prompts
```

Prompt files are stored as UUID-named markdown files, for example
`3e2f...a91.md`. The markdown file contains the editable prompt body only.
Title, tags, timestamps, and search metadata are stored in:

```text
~/.sozocraft/prompts.sqlite
```

The database can be rebuilt by rescanning the prompt folder. Legacy prompt files
with YAML frontmatter are still readable; SozoCraft strips that frontmatter from
the editor and imports its metadata into the database when possible.

Scans and prompt reads skip database writes when only a file's modification
timestamp changes; content and library metadata changes still update the index.
When the prompt directory is stored alongside the database, scans store paths
relative to the database folder so the library can be synced between checkout
locations. Existing absolute paths are converted on the next scan.

```markdown
character = cinematic portrait of a young woman
location = neon street at night
style = soft rim light, shallow depth of field, highly detailed

prompt = {
A realistic photo.
{character}. She is in a {location}.
{style}.
}
```

The preview and generation path render the first `prompt = { ... }` or
`prompt { ... }` block, replacing simple `{variable}` placeholders from
`name = value` lines above it. If a file has no prompt block, the markdown body
is used as plain prompt text. Generated PNG metadata stores the rendered model
prompt in `prompt` and the markdown source in `sozocraft.promptSnapshot`.

DSL mode also supports prompt includes with `{# ... }` references:

```text
{#identify_ref}
{# title with spaces}
{# nano-banana/identity:identify_ref}
{# "nano banana"/sub1/sub2:"ai girl"}
```

The text after `#` is trimmed. Slash-separated references such as
`{# nano-banana/identity}` match an exact prompt tag path. Scoped references use
a colon between the tag path and prompt title, such as
`{# nano-banana/identity:identify_ref}`. Use single or double quotes around tag
segments or titles that contain spaces. Plain references first match prompt
titles, then tag leaf names, then the first library search result. If multiple
prompts match, the most recently updated one is used. If no prompt matches, the
include marker is left unchanged. The older `{# tag/path/title}` scoped form is
still accepted as a deprecated fallback.

DSL mode omits `//` line comments from rendered prompts, so
`// {# identify_ref}` comments out the include directive.

Prompt tags support slash-separated nesting such as
`#nano-banana/aigirl/outdoor-photo`, which the library displays as expandable
folders.

The Prompt Editor header includes a DSL toggle. When DSL is on, the preview and
generation path use the variable/block renderer described above. When DSL is
off, SozoCraft sends the editor text exactly as written.

While editing a prompt, `Cmd+F` / `Ctrl+F` opens editor search and `Cmd+R` /
`Ctrl+R` opens replace. Prompt editor search, replace, title, and prompt-list
search fields disable autocorrect, autocapitalize, and spellcheck.

## Gemini Models

The Gemini provider enables these models:

- `gemini-nano-banana-2.1`
- `gemini-3.1-flash-image-preview`
- `gemini-3-pro-image-preview`
- `gemini-2.5-flash-image`

The backend uses the Gemini `generateContent` REST API and extracts image bytes from inline image response parts.

Generation controls are model-aware:

- Gemini 3.1 Flash Image Preview supports aspect ratios `1:1`, `1:4`, `1:8`,
  `2:3`, `3:2`, `3:4`, `4:1`, `4:3`, `4:5`, `5:4`, `8:1`, `9:16`, `16:9`,
  and `21:9`; image sizes `512`, `1K`, `2K`, and `4K`; and thinking levels
  `minimal` or `high`. The UI accepts up to 14 reference images.
- Nano Banana 2.1 (`gemini-nano-banana-2.1`) uses the 3.1 Flash aspect
  ratios; image sizes `1K`, `2K`, and `4K` (no `512`); and thinking levels
  `minimal`, `medium` (default), or `high`. The UI accepts up to 14
  reference images.
- Gemini 3 Pro Image Preview supports aspect ratios `1:1`, `2:3`, `3:2`,
  `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, and `21:9`; image sizes
  `1K`, `2K`, and `4K`; thinking is model-managed. The UI accepts up to 14
  reference images.
- Gemini 2.5 Flash Image supports aspect ratios `1:1`, `2:3`, `3:2`, `3:4`,
  `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, and `21:9`; image size is
  model-managed. The UI accepts up to 3 reference images.

Reference images are selected with the native file picker and sent to Gemini as
inline image data. Supported picker formats are PNG, JPEG, and WebP.

When the Nano Banana API platform is set to Higgsfield CLI, SozoCraft routes
generation through the installed `higgsfield` command and follows the
CLI-reported model options. The app forwards its configured provider proxy to
the CLI process, saves returned result images locally, and keeps generated PNG
metadata compatible with the rest of the output workflow.

On Higgsfield, **Nano Banana 2.1** (`nano_banana_2_1`) supports still images
at 1K, 2K, and 4K, up to 14 image references, wide and tall aspect ratios,
and `minimal`, `medium`, or `high` thinking. The other Nano Banana models
and the platform's existing default remain available.

Before provider requests, SozoCraft optimizes large PNG/JPEG reference images
into high-quality JPEGs when the image has no alpha channel. The default keeps a
maximum long edge of 1600 px and JPEG quality 85, which reduces upload size and
timeout risk while preserving recognizability for photo references. WebP and
transparent PNG inputs are left unchanged. Optimized reference images are cached
under:

```text
~/.sozocraft/cache/reference-images
```

The cache is content-addressed, so reusing the same reference image can reuse
the same optimized bytes across generation runs. Cache entries older than about
30 days are cleaned up opportunistically.

## GPT-Image Models

The GPT-Image tab is wired for OpenAI text-to-image and reference-image
generation:

- `gpt-image-2.6-flare` (default)
- `gpt-image-2.6-sunburst`
- `gpt-image-2.5-flare`
- `gpt-image-2.5-sunburst`

All four models support `auto`, `low`, `medium`, `high`, `xhigh`, and `max`
quality. SozoCraft requests PNG output. The size menu offers `auto`,
`1024x1024`, `1536x1024`, `1024x1536`, `2048x2048`, `2048x1152`,
`3840x2160`, and `2160x3840`. The backend accepts custom sizes within the
documented constraints. Edges must be divisible by 16 and no longer than 3840
pixels, the long-to-short ratio must be at most 3:1, and total pixels must be
between 655,360 and 8,294,400. Resolutions above 2560x1440 are experimental
with 2.5. See the [OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation).

The UI labels fixed sizes with their aspect ratios, such as `2:3 (1024x1536)`.
SozoCraft accepts OpenAI Image API `data[].b64_json` responses, OpenAI Responses API `image_generation_call.result` image payloads,
and OpenRouter chat image outputs under `choices[].message.images[]`. When an
OpenRouter model API page URL such as
`https://openrouter.ai/openai/gpt-5.4-image-2/api` is configured as the OpenAI
base URL, SozoCraft routes the request through OpenRouter's
`/api/v1/chat/completions` endpoint with image modalities, maps selected OpenAI
sizes to OpenRouter `image_config` aspect-ratio and 1K/2K/4K size buckets, and
uses the model slug from that page URL.

GPT-Image reference-image runs support up to 16 PNG, JPEG, or WebP inputs. For
OpenAI-compatible Image API endpoints, SozoCraft sends reference-image runs to
`/images/edits` as multipart `image[]` inputs. OpenRouter models
use the dedicated Image API described below.

On Higgsfield, the GPT-Image tab offers 2.6 Flare (`gpt_image_2_6_flare`) and
2.6 Sunburst (`gpt_image_2_6`) alongside both 2.5 variants. The 2.6 models
support PNG and animated GIF output. PNG supports 1K, 2K, and 4K resolution.
Existing 2.5 defaults still load as before. See the
[Higgsfield CLI model catalog](https://github.com/higgsfield-ai/skills/blob/main/higgsfield-generate/references/model-catalog.md).

OpenRouter offers both 2.6 and both 2.5 variants through its dedicated JSON
`/api/v1/images` endpoint. SozoCraft sends aspect ratios, quality through
`max`, and reference-image inputs via `input_references`.

Saved GPT Image 2 selections load as 2.6 Flare on OpenAI and OpenRouter and
2.5 Flare on Higgsfield. The same OpenRouter migration applies to saved
GPT-5.4 Image 2 model IDs. An OpenAI base URL pinned to an OpenRouter model
page continues to select the model in that URL. Update the URL when the pinned
model retires.

GPT-Image generation and editing use `moderation: "low"` on the direct OpenAI
API and the OpenRouter Image API (via `provider.options.openai.moderation`).
This is fixed in the request, independent of quality. The API offers no `none`
value; provider safety checks still apply.

See [OpenRouter image generation](https://openrouter.ai/docs/guides/overview/multimodal/image-generation).

## Experimental Models

The Experimental tab is a staging area for image models from other providers.
Pick a model from its Model list; a model that proves useful can later become
its own image mode. Every Experimental model uses the shared Platforms >
OpenRouter settings (API key, base URL, proxy, and timeout), which GPT-Image
also uses when its platform is OpenRouter. Older configs without OpenRouter
proxy/timeout values inherit the GPT-Image (OpenAI) values once.

- `meta/muse-image` (Meta Muse Image): text-to-image and editing with up to 10
  reference images, aspect ratios `auto` (default), `1:1`, `2:3`, `3:2`, `3:4`,
  `4:3`, `9:16`, `16:9`, `21:9`, and `9:21`, no size or quality controls, and
  $0.01 per image.
  Requests use OpenRouter's `/api/v1/images` endpoint; batches run one request
  per image. SozoCraft sends each aspect ratio as Muse's `size` (`WxH`), which
  sets the shape while Muse picks its own resolution (16:9 returned 2048x1152).
  OpenRouter's `aspect_ratio` field only snaps to 1:1, 2:3, or 3:2, so it is not
  used. Requests set Meta's `moderation` to `low` through OpenRouter provider
  options to match the GPT Image policy, but OpenRouter does not currently
  forward it: `low`, `none`, and invalid values all returned 200, so Meta's
  default moderation applies. Reference edits preserved
  the source composition. Generation took 14-53 seconds. Meta applies strict
  content moderation (HTTP 400 "content management policy"), including to
  suggestive but non-explicit prompts. OpenRouter requires an 18+ age
  confirmation in the account's preferences before the model can be used. See
  [Meta's Muse Image docs](https://dev.meta.ai/docs/image-generation) and
  [OpenRouter's model page](https://openrouter.ai/meta/muse-image).

- Seedream 5.5 (ByteDance), `bytedance-seed/seedream-5-5`, supports text-to-image
  and reference edits with up to 10 inputs. Choose 1K, 1.5K, or 2K and any of the
  18 Seedream aspect ratios below. [OpenRouter model page](https://openrouter.ai/bytedance-seed/seedream-5-5)

- Seedream 5.0 (ByteDance) in three tiers: `bytedance-seed/seedream-5-0-pro`,
  `-flash`, and `-lite`. All accept up to 14 reference images and 18 aspect
  ratios (`auto`, `1:1`, `1:2`, `2:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`,
  `9:16`, `16:9`, `9:19.5`, `19.5:9`, `9:20`, `20:9`, `9:21`, `21:9`), sent as
  OpenRouter `aspect_ratio`. Resolution is 1K/2K for Pro and Flash and 2K/4K
  for Lite. In hands-on tests, all three tiers were good for text-to-image,
  while only Pro held identity well from references.

The OpenRouter base URL must use https (plain http is accepted only for
localhost gateways), and the desktop renderer cannot override it for this route.

## Grok Imagine Models

The Grok Imagine tab enables xAI text-to-image generation through
`/v1/images/generations`:

- `grok-imagine-image-2.0`

Older saved xAI image model selections migrate to 2.0. See the official
[xAI image generation guide](https://docs.x.ai/developers/model-capabilities/images/generation).

The current implementation requests `b64_json` responses so generated images
can be saved locally with the same SozoCraft PNG metadata path as other
providers. The Grok Imagine tab supports xAI aspect ratios, `1k`/`2k`
resolution, `auto`/`low`/`medium` quality (default `auto`), and up to 5 uploaded reference
images through xAI's JSON image edit endpoint. Mask editing is intentionally not
implemented yet.

Grok Imagine can also be routed through Higgsfield CLI. In that mode SozoCraft
uses the CLI-supported Grok Image aspect ratios and maps Standard/Quality to the
CLI `std`/`pro` modes. Higgsfield's website advertises Grok Imagine 2.0;
the CLI route retains its unversioned `grok_image` identifier, whose underlying
version is not guaranteed by its published schema. The separate xAI video route
uses Grok Imagine Video 1.5.

## Video Providers

Video mode reuses the existing prompt library/editor and presents providers in
the order Seedance, Grok Imagine, and Google Veo. Each provider keeps its own
controls and input-image selection when switching tabs. One shared Input Images
interaction uses per-thumbnail roles: uploads default to Reference (Lite assigns frame roles), and a hover
or keyboard-focus menu can assign Start frame for every provider plus End frame
for Seedance and Veo. Reference thumbnails remain unlabelled; explicit Start and
End assignments receive compact badges. Start/end-frame pairs and reference
workflows stay mutually exclusive.

In Video mode, enable **Keep original images** on the **Seedance** tab to
send the selected reference images and start/end frames without resizing or
re-encoding them. The switch is off by default and works with Volcengine Ark
and Higgsfield CLI.

Seedance can use Volcengine Ark directly or route through the authenticated
Higgsfield CLI. The Settings view persists both the Seedance API platform and
the default video model. The UI model ids are `doubao-seedance-2-0-260128`,
`doubao-seedance-2-0-fast-260128`, and `doubao-seedance-2-0-mini-260615`.
Seedance 2.5 is also available as `doubao-seedance-2-5-260628` on Ark and
`seedance_2_5` on Higgsfield. It supports 4–30 seconds, 480p/720p/1080p,
up to 30 reference images, start/end frames, and the audio-generation toggle.
Higgsfield uses `t2v` for prompt-only runs and `omni_reference` for image inputs.
The existing 2.0 default is retained. Video/audio reference uploads, video editing,
and extension are outside the current UI. The Ark ID follows
[ByteDance's official sample](https://github.com/bytedance/agentkit-samples/blob/main/skills/byted-seedance-video-generate/scripts/video_generate.py),
and the limits follow [BytePlus's model capabilities](https://github.com/byteplus-sa/ark-mcp/blob/main/docs/models.md)
and Higgsfield's live `model get seedance_2_5 --json` schema.

The three 2.0 models support up to nine reference images or a strict start/end-frame pair,
4–15 second output, six aspect ratios, and an audio-generation toggle. The
flagship model offers 480p/720p/1080p; Fast and Mini offer 480p/720p. Configure
the separate Ark API key in Settings for direct Ark use. Higgsfield maps these
choices to `seedance_2_0 --mode std`, `seedance_2_0 --mode fast`, and
`seedance_2_0_mini`; local Start, End, and Reference images are auto-uploaded by
the CLI. Higgsfield requires a selected billing workspace (`higgsfield workspace set`).
The direct Ark, xAI, and Gemini API video routes form the supported common-API
checkpoint. Higgsfield Seedance video routing is currently experimental: the
Standard path and CLI job/result handling have initial coverage, while broader
end-to-end Standard/Fast/Mini and recovery-path testing remains.
If Higgsfield accepts a video create but its CLI loses the response, SozoCraft
does not retry the paid create. It searches recent video jobs and resumes only
when one newly created job exactly matches the request signature. Stop is
disabled for every running Higgsfield CLI image or video job because the CLI has
no cancellation command.
Submitted video jobs are saved to history with their provider job ID before
polling starts. If SozoCraft closes while a Higgsfield video job is running, it
resumes monitoring that job on the next launch. Failed or stopped Higgsfield
video jobs that have a job ID show a Resume action in history. Resume checks
the existing job and downloads its result; it never submits a new paid job.
Interrupted jobs on other video platforms are marked failed with their provider
request ID, and a job interrupted before the provider confirmed it is never
resubmitted.
[Higgsfield CLI](https://github.com/higgsfield-ai/cli) documents the command
workflow and [its model schemas](https://github.com/higgsfield-ai/cli/blob/main/MODELS.md)
document the Seedance media inputs. Soul IDs are currently image-model inputs,
not Seedance video parameters.
[Seedance 2.0's official API launch notes](https://developer.volcengine.com/articles/7628567056649125942)
describe its multimodal reference workflow; real-person inputs may additionally
require a [trusted, authorized Ark asset](https://www.volcengine.com/docs/82379/2315856?lang=zh).

Ark asset-management support remains implemented behind the native boundary,
but its Settings controls and Seedance picker are currently hidden because
virtual identity assets require an enterprise-verified Volcengine account.
Regular uploaded Seedance references remain available.

Google Veo reuses the configured Gemini API key and base URL. The first model is
`veo-3.1-generate-preview`, with 4/6/8-second output at 720p, 8-second output at
1080p or 4K, landscape or portrait ratios, one starting image, a start/end-frame
pair, and up to three reference images. Reference-image runs are fixed to eight
seconds, and Veo's native audio is always enabled. See Google's
[Veo 3.1 Gemini API guide](https://ai.google.dev/gemini-api/docs/veo).

Veo 3.1 Lite (`veo-3.1-lite-generate-preview`) is also available in Google
Video and the agent CLI. It supports 4/6/8 seconds at 720p, eight seconds at
1080p, and starting/end frames. It does not support 4K or asset references.
Uploads automatically receive frame roles when Lite is selected. Standard
Veo remains the default.

Google Video also offers `gemini-omni-1.1-flash` (Gemini Omni Flash 1.1) through
Google's [Interactions API](https://ai.google.dev/gemini-api/docs/omni), using the
same Gemini credentials. It supports 3–10 seconds, landscape/portrait, 360p/720p
and upscaled 1080p/4K, start/end frames, and up to six reference images in
SozoCraft. Audio is generated automatically. This integration covers text and
image inputs; conversational editing and video/audio uploads are not exposed.
Omni uses synchronous URI delivery (with at least a 15-minute request timeout),
then polls the returned file and downloads the MP4. Stop takes effect after the
initial generation request returns. Interaction storage is enabled because
Google requires `store=true` for URI video delivery.

Grok Imagine now uses `grok-imagine-video-1.5` with the xAI configuration.
It supports 1–15-second clips, up to seven references, start/end frame pairs,
and audio control. Text and single-start-frame runs offer 480p/720p/1080p;
references and frame pairs are capped at 720p. See xAI's
[generation guide](https://docs.x.ai/developers/model-capabilities/video/generation)
and [reference/frame guide](https://docs.x.ai/developers/model-capabilities/video/reference-to-video).

Video generation is asynchronous. SozoCraft starts the provider job, polls its
status, downloads the temporary result URL immediately, and saves the MP4 to
the configured output directory. The shared generation queue serializes image
and video tasks. Stopping a video task ends local monitoring only; the remote
provider job may keep processing and charging.

For playback, SozoCraft grants Tauri's asset protocol access only to the exact
generated MP4 selected from local history. The generated video is accompanied
by an `.mp4.json` metadata file containing the input mode, input-image filenames
and MIME types when applicable, prompt snapshot, rendered prompt, model options,
ids, timestamps, and sanitized provider metadata. Input-image bytes
are not persisted in the metadata.

## Output Metadata

Generated images default to PNG. GPT Image 2.6 Flare and Sunburst offer
**Output Format → Animated GIF** on OpenAI and Higgsfield for prompts with or
without still references. The app saves the animation bytes as `.gif` and
shows the animation in image previews. GIFs use provider defaults for frame
count and timing. Higgsfield also uses its default frame size. Prompts remain
available in app history.

PNG outputs embed UTF-8 `iTXt` metadata:

- `prompt`: final rendered prompt sent to the image model
- `sozocraft`: JSON metadata with `schemaVersion`, `promptSnapshot`,
  `renderedPrompt`, provider/model/options, batch/image ids, timestamps, and
  provider response metadata

Generated videos are saved as MP4 files with adjacent `.mp4.json` metadata.
Temporary provider URLs and API credentials are not retained in video metadata.

`promptSnapshot` is the original SozoCraft source prompt. Today it matches the
plain prompt text; when the PromptCraft DSL is added, it will store the DSL
source while `prompt` and `renderedPrompt` store the rendered output prompt.

## Output Filename Template

Default:

```text
{provider}_{model}_{datetime:yyyyMMdd_HHmmss}_{id}.{extension}
```

Supported variables:

- `{provider}`
- `{model}`
- `{datetime}` or `{datetime:yyyyMMdd_HHmmss}`
- date folder tokens such as `{yyMMdd}` and `{yyyyMMdd}`
- `{id}` or a custom numeric width such as `{id:2}` or `{id:4}`
- `{batch_id}`
- `{extension}`

Provider and model values are sanitized for filesystem safety. For Gemini generation, filename aliases use `gemini` as provider and names such as `nano-banana-2` as model. `{id}` is the batch-local image order, for example `001`. Existing files are not overwritten; SozoCraft appends a numeric suffix when needed.

General Settings also offers an optional Higgsfield Output archive. When enabled,
successful Higgsfield CLI image and video jobs keep their normal SozoCraft output
and write a second copy in the configured Higgsfield directory. Image archives
preserve the raw provider bytes before SozoCraft converts them to PNG; video
archives preserve the downloaded MP4. Its template supports the variables above
plus `{higgsfield_filename}`, which is the sanitized basename supplied by
Higgsfield, for example:

```text
{yyMMdd} {id:3} {higgsfield_filename}
```

The secondary directory must be absolute and its template cannot escape that
directory. A secondary-copy failure is logged and recorded in output metadata but
does not turn an otherwise successful generation into a failure.
For templates containing `{id}` or `{id:N}`, SozoCraft scans matching files in
the rendered date/folder scope and continues after the highest existing serial;
for example, an existing `004` makes the next archive use `005`.

The Higgsfield CLI settings include their own Use proxy toggle and optional
Proxy URL. When enabled with an empty dedicated URL, Higgsfield falls back to
the General Proxy URL. The effective proxy is applied only to Higgsfield child
processes and result download clients; it is not exported into the parent shell.

## Validation

```bash
pnpm typecheck
pnpm test:frontend
pnpm build
cd src-tauri && cargo test
```

## Roadmap Notes

- PromptCraft DSL parsing/rendering and validation
- Prompt Bridge local HTTP server for external tools
- ComfyUI local backend
- provider-specific mask editing flows for GPT-Image and Grok Imagine
- Grok Imagine video editing and extension workflows
- restart-safe recovery for in-flight video jobs

## Quick prompts

Enable **Quick** beside DSL in the Prompt Editor for up to eight plain-text tabs.
DSL and tag-saving controls are disabled in Quick mode; literal `#` characters
remain ordinary text. Tabs autosave under `~/.sozocraft/quick-prompts/` and restore
with the active tab and mode on restart. Model settings and references are shared
across tabs. Closing a nonempty tab asks before discarding it.

Turn Quick off or choose **Save to Library…** to prepare the active tab as an
unsaved library draft. Give it a name and optional tags, then explicitly save it.
Saving clears that Quick tab only; returning to Quick without saving retains its
latest text. **Back to Library** restores your previous library selection while
keeping the Quick draft. Your other library edits and Quick tabs are preserved.

Image metadata imported while Quick is on opens a new temporary tab. At the
eight-tab limit it replaces Prompt 8 and selects it. Cmd+Z (Ctrl+Z on other
platforms) restores the replaced text; Shift+Cmd+Z redoes it. Undo history is
kept per tab for the current session and is not restored after restart.
