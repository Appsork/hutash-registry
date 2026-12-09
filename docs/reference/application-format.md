# Application (`.hutash`) authoring — schema reference

Audit-based reference, produced 2026-09-12. Every claim below traces to
a file:line in this workspace or to a real shipped package; nothing
here is invented or "how it should work." This is Phase 1 source
material for a future coding-agent-facing `AGENTS.md` — not that
document itself.

**This is not a tutorial.** For a walkthrough of writing a new vertical
from scratch, use `docs/reference/create-vertical.md` (this repo) — it
is accurate and already good; this document does not replace it. What
this document adds:

1. The **complete, exhaustive schema** of `vertical.yaml` — every
   top-level key, every page field, every widget-entry field — cross-
   checked against the actual parser, not just the common case.
2. The **full runtime trace** of capability resolution: how
   `${settings.stt_model}` in a workflow step turns into a real
   `POST /packages/{id}/infer/{capability-id}` call, end to end.
3. **One real, complete, shipped `vertical.yaml`** (hutash-subs),
   quoted in full and annotated section by section — not the
   `create-vertical.md` guide's intentionally minimal "hello" example.
4. The `.hutash` package structure as independently confirmed by this
   session's own byte-level audit of a real, shipped `.hutash` file.
5. A list of concrete gaps and inconsistencies found during this audit
   — the friction points a future authoring agent will actually hit.
6. The **complete, exhaustive schema** of a `workflows/*.yaml` file —
   every step type the runner actually dispatches, every output field,
   and the SSE progress event shape a run streams to the frontend —
   cross-checked against the loader/runner source (`hutash_workflow`),
   not inferred from one example.
7. The **field-by-field `manifest.yaml` schema for an application**, at
   the same detail level `pipeline-format.md` gives
   the pipeline side — verified against the same shared Go parser, plus
   the separate `application/config/app.yaml` merge an application
   install actually goes through that a pipeline install never does.

For the widget catalogue's exhaustive prop-by-prop tables, this
document does not re-transcribe them — `packages/hutash_vertical_ui/
REGISTRY.md` (this repo) already has them, is the widget code's own
declared source of truth, and would drift from a second copy the first
time a prop changed. Read it directly. `hutash-subs/docs/reference/
VERTICAL-UI-DESIGN-SPEC.md` covers the design-token/layout-system level
above individual widgets. This document is the connective tissue: the
YAML schema those widgets slot into, and the capability system that
gets them their data.

---

## 1. `vertical.yaml` — complete schema

**Parser:** `packages/hutash_workflow/server/services/vertical_config.py`
is the single place this file is read (`_load()`, lines 28-32). The
frontend never parses YAML directly — it only ever consumes the JSON
`GET /api/v1/vertical` returns, built by `get_vertical_config()` (lines
151-192).

**There is no schema validation for `vertical.yaml`.** `_load()`
swallows any parse error or missing file into `{}`, and every getter
below defaults silently on a missing or malformed key. Contrast this
with `hutash_workflow`'s own workflow-YAML loader (`loader.py`), which
raises a `WorkflowValidationError` with a specific message on a bad
file. A vertical.yaml with a typo'd key, or a value of the wrong shape,
produces no error at all — just a page, setting, or workflow that
silently isn't there. **A future authoring agent must not rely on any
error signal from a malformed vertical.yaml; there isn't one.**

### Top-level keys

| Key | Read at | Required? | Default if absent |
|---|---|---|---|
| `app` | vertical_config.py:159 | no | `{}` |
| `pages` | vertical_config.py:163 | no | — (renderer falls back to the legacy `layout:` key if `pages` is absent) |
| `generated_pages` | vertical_config.py (`get_vertical_config`) | no | `{}` |
| `workflows` | vertical_config.py:41,168 | no | `[]` |
| `layout` | vertical_config.py:169 | no | `{}` (legacy, pre-`pages` single-workspace shape) |
| `settings` | vertical_config.py:187 | no | `{}` |
| `project` | vertical_config.py:62,104,140 | no | see below |
| `hanu_operations` | vertical_config.py (`get_hanu_operations`) | no | absent: the read operations; `[]`: none; at most 8 are offered |
| `models` | vertical_config.py (`get_model_locks`) | no | `{}` (no locks) |
| `setup` | vertical_config.py:195-228 | no | `{}` |
| `ui_overrides` | vertical_config.py:191 | no | `{}` — legacy, superseded by widget-level `customWidgets` |

`generated_pages`: `{models?: boolean, settings?: boolean}`. `models: false`
or `settings: false` leaves that GENERATED page out of the app altogether
(`withGeneratedPages`); absent or `true` is what every app already has. It
is not `pages:`, which lists the pages the vertical declares itself.

`settings`: merged over a generated base, one `model_selector` per
capability in the manifest's `capabilities_needed`, keyed `<capability>_model`.
A key declared here is used as written (replaced whole); an undeclared one is
generated. See `REGISTRY.md` → `settings_page`.

`models`: `{<capability>: {lock: [model package id, ...]}}`. A lock limits that capability to the named model
packages: the Models page lists only them, a run uses only a locked model that is installed, and the setup gate names a
locked model that is missing. Read by `hutash_workflow/model_locks.py`; a lock on a capability the manifest does not
declare is dropped at run time and is an error (`models.capability-unknown`) in `package check`. Absent means no lock.

`app`: `{title?: string, description?: string}` — the OS shell's app
chrome (window/tab title, subtitle). Nothing else reads it.

`project`: `{subfolders?: string[], transcript_path?: string,
working_file?: string}`. Every path value is sanitized against `..`,
absolute paths, and backslashes (vertical_config.py:44-148) before use.
Defaults: `subfolders` → framework's own default list if absent or
invalid; `transcript_path` → `"transcripts/subtitles.srt"`;
`working_file` → `""` (empty = the working-file feature is off for
this vertical — it's opt-in, not a placeholder).

`setup.required_capabilities`: a list that can only ever be a subset of
what `manifest.yaml`'s own `capabilities_needed` already declares — an
entry naming a capability the manifest doesn't declare is dropped
(vertical_config.py:195-228). This block *refines presentation* of an
already-declared requirement; it cannot add a new one. The requirement
itself lives one file up, in the package's `manifest.yaml`
(`create-vertical.md` §1), not here.

**`capabilities` in the served JSON config is not a `vertical.yaml`
key at all** — it's derived live, on every request, from the app's own
`manifest.yaml` `capabilities_needed` field
(`get_declared_capabilities()`, `engine_client.py:439-452`). Don't look
for it in the YAML file; it isn't there to find.

### Page object

Backend passes pages through structurally; the authoritative shape is
the frontend contract, `PageDef` (`packages/hutash_vertical_ui/src/
types.ts:103-138`):

| Field | Type | Required? | Meaning |
|---|---|---|---|
| `id` | string | **yes** | Stable page identifier; also the navigation target other widgets' `to:` refer to |
| `label` | string | no | Nav label |
| `icon` | string | no | Nav icon name |
| `default` | boolean | no | This page is the landing page |
| `hidden` | boolean | no | Not in primary nav; reachable only via an explicit `navigate` action |
| `reset_inputs` | boolean | no | `false` means this overlay is a panel over live work and must not clear its own form on open/close |
| `overlay` | boolean | no | Opens on top of whatever's open; the underlying page stays mounted (never unmounted by opening an overlay) |
| `overlay_size` | `"md"` \| `"lg"` | no, only meaningful with `overlay: true` | `md` = 40rem, `lg` = 52rem panel width |
| `dialog` | boolean | no | Overlay draws its own content with no title bar (vs. a titled overlay panel) |
| `confirm_leave` | string | no | Shown as a leave-guard prompt when navigating away with unsaved state |
| `layout` | string | no, default `"single"` | See Layout types below — **anything not in the closed set silently falls back to `single`**, no error |
| `left_width`, `right_width`, `top_height`, `middle_height` | number \| string | no | Panel sizing for multi-panel layouts (`"auto"` is valid alongside a fixed unit like `"26rem"`) |
| `widgets` | `WidgetDef[]` | no | The page's actual content |

### The vertical frame

Every vertical is drawn in one frame by the shared kit; a manifest does not choose it.

- **Header:** the app's name and the open project. No page buttons.
- **Left sidebar, on every page** (the project list too): every page that is not `hidden` (the chat page excepted), then
  the items any `sidebar` widget adds, with Settings and the collapse chevron at the foot. Above Settings it says
  `Saved`, `Saving…` or `Not saved`: the app saves by itself, so an `action: save` item is not drawn. Open by default; collapsed is remembered with the app's settings.
- **Models and Settings** (and other titled `overlay` pages) open inside the frame, beside the sidebar, over a page that
  stays mounted. A `dialog: true` page is still a dialog over everything.
- **Hosted by the OS** (`hutash_hosted=1`): the app draws no chat icon of its own; the shell's bar has it. Stand-alone,
  the header keeps one chat icon. Ctrl+Shift+H works in both.

**Layout types** (`PageLayoutType`, types.ts:93): `single` |
`two-panel` | `three-panel` | `editor`. **This is a closed set distinct
from two other, unrelated "layout" vocabularies in this codebase** —
see Friction points below; do not assume any layout string works
everywhere just because it appears in some YAML file somewhere in the
workspace.

### Widget entry

`WidgetDef` (types.ts:85-90):

| Field | Type | Required? | Meaning |
|---|---|---|---|
| `type` | string | **yes** | Selects from the registered-widget catalogue (29 entries as of this writing — see §4) |
| `position` | string | no | Layout slot the page's `layout` type defines (e.g. `main`, `left`, `center`, `right`) |
| `bind` | string | no, input widgets only | Names the **workflow input id** this widget's value reads/writes — see §3, "the whole connection, no mapping layer" |
| `props` | object | no | Widget-specific configuration — see `REGISTRY.md` for the exact shape per widget type |

### Legacy `layout:` block (pre-`pages`)

`LayoutConfig` (types.ts:37-44): `{type: "three-panel"|"two-panel"|
"single", left?, center?, right?: PanelConfig}`.
`PanelConfig = {content: "project_list"|"workflow_view"|
"output_panel"|"settings", width?, height?, label?}`. `content` names
one of four hardcoded slots the renderer fills directly — this is the
older, less flexible shape `pages` superseded; every shipped vertical
this session inspected uses `pages`, not this.

### Settings field

`SettingFieldDef` (types.ts:68-76): `{type: string, label?: string,
description?: string, capability?: string (model_selector only),
options?, default?}`. Confirmed real `type` values in shipped
settings blocks: `model_selector`, `dropdown`, `folder_picker` (see §3
worked example) — the settings page is generated entirely from this
block; there is no separate settings-page-layout YAML.

---

## 2. Capability / `model_selector` resolution — full runtime trace

> **Order of precedence (run 5B).** For a capability step with no explicit model: the app's `models:` lock (filters the choice), then the app's own `<capability>_model` setting when the user chose one, then the OS default (`default_model.<capability>`, Hutash OS Models > Defaults), then Automatic: the first installed model, in the engine's catalogue order. A saved choice that is not installed counts as Automatic. `hutash_workflow/os_defaults.py` reads the OS default; `capability_step.execute` applies the order.

How a vertical asks for "whatever is installed that can transcribe"
without ever naming a specific model, traced end to end:

1. **Package-level declaration** — `manifest.yaml`'s
   `capabilities_needed: [stt, translate]` (top-level, package root,
   NOT `vertical.yaml`). This is what gates first launch
   (`setup_guard`, mounted automatically by `VerticalApp`) and what
   `get_declared_capabilities()` reads.

2. **Settings-level declaration** — `vertical.yaml`'s `settings:` block
   declares a `model_selector` field per capability the user might want
   to pin (`capability: stt`). This is what the generated Settings page
   renders as a picker. Leaving it on "Automatic" means the field
   resolves to nothing, which triggers step 4 below.

3. **Workflow-level reference** — a workflow step declares
   `type: capability`, `capability: stt`, `model: ${settings.stt_model}`.
   The model is *never* named directly in the workflow file — always a
   template reference to whatever the Settings page holds (or empty).

4. **Runtime resolution** — `packages/hutash_workflow/steps/
   capability_step.py`:
   - `execute()` (line 660) resolves `${settings.stt_model}`. If empty
     (line 674), it calls `_only_installed_model()` (line 798).
   - `_only_installed_model()` calls the ONE shared implementation,
     `installed_with_capability()` (`packages/hutash_workflow/
     capabilities.py`), and takes the first match in the engine's own
     catalogue order — **a fallback, never a preference**; an explicit
     Settings choice always wins over this (capability_step.py doc
     comment, lines 806-820).
   - `installed_with_capability()` intersects two engine facts:
     `GET /packages` (authoritative for *installed*, but knows nothing
     about capability) and `GET /catalogue?capability=X`
     (authoritative for *capability*, but knows nothing about
     install state). Note: **being listed by `/packages` is not being
     installed** — a completed uninstall leaves an `installed: false`
     tombstone row (this session's own earlier `handleDelete` reading
     confirms this daemon-side; `is_installed()` on the Python side
     reads the flag, never row presence, for exactly this reason).
   - Once a model id is resolved, the step calls it at the capability id:
     **a capability is served at `/{capability-id}`, whatever the model's
     Python method is called, and a manifest declares no `endpoint`.** The
     step still reads the model's manifest first, so an older package that
     declares a different `endpoint` keeps working (it is served at both,
     the extra route as a deprecated alias); with none declared, the
     capability id is the path. This is what retired the old special case
     of `improve` being served at `/generate`.
   - The actual call: `POST /packages/{model}/infer/{capability-id}` — the
     engine's transparent inference proxy.

5. **The Settings picker's own options** —
   `server/routers/settings.py`'s `GET /models` groups installed models
   by every capability the vertical's `settings:` block names, so each
   `model_selector` widget's dropdown is populated from real installed
   state, never a static list.

**Pickers get their groups too.** `GET /models` serves a group for every
capability a `model_selector` names, not only the ones `capabilities_needed`
declares — so a vertical offering Hanu's Assistant picker (`capability: llm`)
gets an `llm` group whether or not it needs a language model to run. A
language model's capability is `llm`; the `chat` pseudo-capability and its
expansion were removed on 2026-09-14.

**`featureRegistry.ts` (hutash-studio) is unrelated** — it's Studio's
own private sidebar/feature-identity registry (display name, icon,
color, per-feature project subfolders), not a shared capability
resolution mechanism. It has no bearing on how Subs/Podcast/Dub resolve
`${settings.X_model}`.

**A step can pick its model by a rule.** `model:` may be a mapping instead of a
string, and the framework routes it from the installed models' own manifests
(`hutash_workflow/model_rule.py`, reading `capability_options.py`, the same
lookup the language picker uses, so a language the picker offers is one the run
can serve):

```yaml
model:
  capability: translate                # optional, defaults to the step's capability
  control: target_lang                 # optional, defaults to target_lang
  by: ${inputs.target_lang}        # required: the value to route
  prefer: ${settings.translate_model}  # optional: a model the user chose wins
```

A language no installed model offers is an error naming the capability, control,
value and what is offered; there is no silent fallback. A malformed rule (unknown
field, missing `by`) is refused when the workflow loads. A plain `model: id` or
`${settings.X}` works as before, and `settings_resolver` still works for apps
that use it. The rule replaces the resolver for the "which model serves this
language" case.

---

## 3. Worked example — hutash-subs, in full

`hutash-subs-files/hutash-subs/application/vertical.yaml`, complete,
annotated section by section. This is a real, shipped, working
vertical — not a teaching skeleton.

**A note on which copy this is, and why:** checked against
`hutash-registry`'s actually-published `apps/hutash-subs.hutash` for
this revision, and **the two are not the same file** — unlike the
pipeline packages (§7 of the model-pipeline authoring reference), this
is not a case of "identical mirrors." The published package's
`vertical.yaml` is 367 lines against this repo's 440, has **no `hanu`
page at all**, has no `llm_model` entry in `settings:`, and lays its
editor out with separate top-level `export`/`styles` pages rather than
the `tabbed_panel` composition shown below. The version quoted here is
the current `hutash-subs` repo source — chosen deliberately over the
stale published copy, because it's the one that actually demonstrates
`hanu_panel` and `tabbed_panel`, both real, currently-registered
widgets (§4 of `REGISTRY.md`) that a from-scratch authoring reference
needs to show working. **This means what's live in `hutash-registry`
right now is missing a real, shipped feature (Hanu) relative to this
repo's own source** — worth treating as an actual product gap, not
just a documentation discrepancy; flagged again in §5's friction points.

```yaml
app:
  title: Hutash Subs (Beta)
  description: Transcribe and translate video subtitles locally

project:
  subfolders: [media, transcripts, translations, exports]
```
`subfolders` extends the framework's `[media, exports]` default with
the two folders this app's own workflows actually write into
(`transcribe` → `transcripts/`, `translate` → `translations/`). The
file's own comment notes these four subfolders used to be compiled
into the shared package, which is why Podcast and Dub were both given
a `translations/` folder neither ever writes to — a real, historical
bug this per-vertical declaration fixed.

```yaml
pages:
  - id: projects
    label: Projects
    default: true
    layout: single
    widgets:
      - type: section_header
        position: main
        props: {title: Your Projects, action_label: New Project, action: navigate, to: new_project}
      - type: project_grid
        position: main
        props: {show_thumbnail: true, show_status: true, create_button: false, create_opens: new_project, opens: editor}
```
Landing page. `create_button: false` on the grid is deliberate — the
`section_header` above it already offers "New Project"; a second
button with the same label would be a duplicate control on the same
page.

```yaml
  - id: new_project
    label: New
    hidden: true
    overlay: true
    dialog: true
    layout: single
    widgets:
      - type: file_upload
        bind: media_file
        props: {label: Drop video or audio here, accept: [video/*, audio/*]}
      - type: text_input
        bind: project_name
        props: {label: Project name, placeholder: Untitled project, autofill_from: media_file}
      - type: dropdown
        bind: source_lang
        props: {label: Spoken language, options_from: "workflow:transcribe.inputs.source_lang"}
      - type: dropdown
        bind: target_lang
        props:
          label: Subtitle language
          options_from: "api:/available-languages"
          prepend: [{value: same, label: "Same as source (transcription only)"}]
      - type: action_button
        props:
          label: Generate Subtitles
          action: run_workflow
          requires: [media_file]
          workflow: transcribe-translate
          routes: [{when: {target_lang: same}, workflow: transcribe}]
          create_project: "${inputs.project_name}"
          then_navigate_to: editor
          navigate_params: {projectName: "${inputs.project_name}"}
      - type: progress_steps
        props: {visible_during: workflow_run}
```
The single most instructive page in this file. Three things worth
naming explicitly:

- **`bind:` is the entire data-binding mechanism.** Every control's
  value lands under that exact key in the workflow's `inputs`; there
  is no separate mapping/adapter layer anywhere.
- **`target_lang`'s `options_from: api:/available-languages`** is
  deliberately narrower than the workflow's own full language list —
  the endpoint filters to languages an actually-installed translation
  model can produce, by reading that model's manifest. The comment in
  the real file is explicit that the alternative (offering the
  workflow's full menu) would let a user pick a language whose model
  isn't installed, and fail on Run instead of failing to appear at all.
- **`routes:` is conditional workflow dispatch from one form.** The
  user never picks a workflow by name — picking `target_lang: same`
  silently routes the SAME button to `transcribe` instead of
  `transcribe-translate`. `create_project` + `then_navigate_to` fire
  before the workflow even runs, so the created project has somewhere
  for the transcript to land the moment it exists.

```yaml
  - id: editor
    label: Editor
    hidden: true
    layout: three-panel
    left_width: auto
    right_width: 26rem
    confirm_leave: "Leave this project? Unsaved subtitle edits will be lost."
    widgets:
      - type: sidebar
        position: left
        props:
          label: Sections
          items:
            - {label: Projects, icon: folder, action: navigate, to: projects}
            - {label: Models, icon: marketplace, action: navigate, to: models}
            - {label: Hanu, icon: chat, action: navigate, to: hanu}
            - {label: Settings, icon: gear, action: navigate, to: settings}
      - type: video_player
        position: center
        props: {show_subtitles: true}
      - type: waveform_timeline
        position: center
        props: {show_segments: true, draggable: true, click_to_seek: true}
      - type: tabbed_panel
        position: right
        props:
          label: Editor panels
          default_tab: subs
          tabs:
            - id: subs
              label: Subs
              widgets:
                - type: subtitle_list
                  props:
                    editable: true
                    show_timestamps: true
                    click_to_seek: true
                    follow_playback: true
                    save_endpoint: "api:/projects/{project_id}/transcript"
                    working_path: transcripts/subtitles.ass
            - id: style
              label: Style
              widgets:
                - type: dropdown
                  bind: platform
                  props: {label: "Where will this be posted?", options_from: "api:/platforms", persist: true}
                - type: style_picker
                  bind: style_id
                  props: {styles_from: "api:/styles", persist: true, default: classic}
            - id: export
              label: Export
              widgets:
                - type: export_controls
                  props:
                    filename: subtitles
                    save_folder: exports
                    styled_format: mp4
                    preview_lines: 5
                    formats:
                      - {value: srt, label: "SRT (SubRip)"}
                      - {value: vtt, label: "VTT (WebVTT)"}
                      - {value: txt, label: "Plain Text"}
                      - {value: mp4, label: "Video with Subtitles (MP4)"}
```
The main work surface, and the widget catalogue's one genuinely
recursive structure: `tabbed_panel` is itself a widget, and each of its
`tabs` entries carries its OWN `widgets:` list. Everything else in this
schema is a flat page → widgets list; this is the only place a widget
contains widgets.

The `sidebar` widget here only declares the extra items and icons of the app's one sidebar (see "The vertical frame"
below); it makes no column of its own.
`confirm_leave` is per-page, not global — Settings and Models both
still open as overlays over this same editor and do NOT trigger it,
because an overlay never unmounts the page underneath it.

The `subtitle_list` widget's `working_path` pointing at `.ass` (not
`.srt`) is a real, load-bearing decision documented in the file's own
comment: SRT can only encode a cue's start/end time, so round-tripping
through it silently discarded the per-word timings and style
information this app actually produces. `.ass` is the working format;
`.srt` is written alongside it purely because every external player
and upload form expects one.

`style_picker`'s `default: classic` is pinned to equal
`registry.DEFAULT_STYLE` by a real test
(`tests/unit/frontend/verticalContract.test.ts`) — not a coincidence,
a checked invariant.

```yaml
  - id: models
    label: Models
    overlay: true
    overlay_size: lg
    layout: single
    widgets:
      - type: models_page
        position: main
        props: {capability_labels: {stt: Transcription, translate: Translation}}

  - id: hanu
    label: Hanu
    overlay: true
    overlay_size: md
    layout: single
    widgets:
      - type: hanu_panel
        position: main
```
`models_page` and `hanu_panel` are each a single widget filling the
whole page — `capability_labels` on the former is the only thing this
vertical customizes (`show_all: false` removes its "Show all models"
switch, `show_all_label` renames it); the widget itself sources the actual marketplace
data. `hanu_panel` (the standalone panel; embedded in the shell, the shell's one Hanu replaces it, see create-vertical.md) takes no props at all — Hanu reads the open
project, the visible transcript, and the current page from context
server-side rather than being told anything here.

```yaml
workflows:
  - {id: transcribe, file: workflows/transcribe.yaml, label: Transcribe, icon: mic, description: Convert speech to subtitles}
  - {id: translate, file: workflows/translate.yaml, label: Translate, icon: globe, description: Translate existing subtitles to another language}
  - {id: transcribe-translate, file: workflows/transcribe-translate.yaml, label: "Transcribe + Translate", icon: languages, description: Transcribe and translate in one step}

settings:
  stt_model:
    type: model_selector
    capability: stt
    label: Transcription Model
    description: Leave on Automatic to use the best installed model
  translate_model:
    type: model_selector
    capability: translate
    label: Translation Model
    description: Leave on Automatic to pick the model for the chosen language
  llm_model:
    type: model_selector
    capability: llm
    label: Assistant Model
    description: Which model answers Hanu. Automatic uses the first installed model that can serve a chat turn.
  default_format:
    type: dropdown
    options: [{value: srt, label: "SRT (SubRip)"}, {value: vtt, label: "VTT (WebVTT)"}, {value: txt, label: "Plain Text"}]
    default: srt
    label: Default Export Format
  output_dir:
    type: folder_picker
    default: null
    label: Output Folder
    description: Leave empty to save in the project folder
```
`workflows:` is a lookup table `pages` widgets reference by `id` (see
the `new_project` page's `routes:`, above). A set `output_dir` is where
finished exports are written (never over an existing file); a folder that
does not exist or cannot be written is refused. `settings:` shows all four
real field types this session confirmed: three `model_selector`
entries (each tied to a capability, per §2 above), a plain `dropdown`,
and a `folder_picker` — confirming `model_selector` is one of several
settings field types, not the only shape that block supports.

---

## 4. The `.hutash` package structure (applications)

Confirmed by this session's own byte-level audit of a real, shipped
package (`apps/hutash-studio.hutash` in `hutash-registry`, ~43.7 MB,
self-contained). Matches `HUTASH_FORMAT.md` §2.2/§4 exactly:

```
<app-id>.hutash (zip)/
├── manifest.yaml                 ← identity ONLY: name, version,
│                                    type: application, license, gpu.
│                                    No ui:/capabilities: block — an
│                                    app renders its own UI.
└── application/
    ├── config/
    │   └── app.yaml              ← source: (git/self-bootstrap/pypi/
    │                                local), entrypoint, ports, health
    └── packages.yaml             ← shape depends on source.type — a
                                     frozen `uv pip freeze` snapshot for
                                     a git-sourced app, hand-written for
                                     a `local`-sourced one (Studio
                                     itself)
```

No `resources/` — forbidden for this type
(`HUTASH_FORMAT.md` §2.4's requirements table). No `launch.yaml` —
that file name is `model_pipeline`-only; every real shipped
`application` package folds the same information (`entrypoint`/
`ports`/`health`) into `application/config/app.yaml` instead. The 29
widget-type list, the capability-resolution mechanism (§2 above), and
`vertical.yaml` itself all live *inside* `application/` for a vertical
specifically — they are additional content this package type carries,
not a change to the three-layer shape itself.

For the `.hutash` vs `.hutashm` distinction (why an application stays
`.hutash` while a model pipeline is now `.hutashm`), see
`package-types.md` in this same directory.

---

## 5. `workflows/*.yaml` — complete schema

**Parser:** `hutash_workflow/loader.py`'s `load_workflow()` (this repo,
`packages/hutash_workflow/`) — the same package `vertical_config.py` (§1)
belongs to. **Unlike `vertical.yaml`, a malformed workflow file is a hard
error at load time**, not a silent default: `load_workflow` raises
`WorkflowValidationError` for a missing required field, a dangling
`${...}` reference, or a workflow-composition cycle/over-deep nesting —
this is the asymmetry §1 already flags from the other side.

### Top-level keys

| Key | Required? | Notes |
|---|---|---|
| `id` | **yes** | Also the filename stem — the runner loads `<workflows_dir>/<id>.yaml`. |
| `name` | **yes** | Display name; not otherwise used by the runner. |
| `version` | **yes** | Any scalar — coerced to `str()`. |
| `inputs` | no (default `{}`) | Map of input id → input spec (below). |
| `steps` | **yes, non-empty** | List of steps (below) — zero steps is a load-time error. |
| `outputs` | no (default `{}`) | Map of output id → output spec (below). |

### `inputs.<id>`

| Field | Required? | Meaning |
|---|---|---|
| `type` | **yes** | One of `file`, `text`, `dropdown`, `slider`, `toggle`, `number`, `model_selector`, `folder_picker` (`models.py`'s own comment) — this is metadata for validating/defaulting a run's inputs, not a widget catalogue; the workflow file never renders anything itself. |
| `label` | **yes** | Informational (`GET /workflows/{id}` exposes it); not read by the runner. |
| `required` | no, default `true` | Enforced by `WorkflowRunner._resolve_inputs`: a required input with no value and no `default` raises before any step runs. |
| `default` | no | Fills an unsupplied input. |
| `options` | no | A plain inline list for a `dropdown`-shaped input — no `options_from`-style dynamic loading; that's `vertical.yaml`'s own dropdown widget, a different layer. |
| `accept` | no | MIME patterns, `file`-typed inputs only. |

**This id list is a contract, not a form.** A `vertical.yaml` page's
widgets `bind:` to these same ids, and `action_button`'s `requires:` plus
its "filter inputs to what the chosen workflow declares" behaviour
(REGISTRY.md) is what actually connects the two files — the workflow
YAML itself never renders UI.

### Steps — `steps[]`

| Field | Required? | Meaning |
|---|---|---|
| `id` | **yes**, unique per workflow | What `${id.output}` / `${id.outputs.x}` reference. |
| `name` | no, defaults to `id` | Shown in progress events. |
| `type` | **yes** | `capability`, `ffmpeg`, `ffmpeg_recipe`, `picture`, `formatter`, `workflow`, `file_read`, or `file_write` — `runner.py`'s `_STEP_HANDLERS` dispatch table. Anything else fails at RUN time (not load time) with `unknown step type`. |
| *everything else* | step-specific | Collected into `step.config` (every raw key except `id`/`name`/`type`) — each handler reads what it needs by key. |

Every step's `config` values may contain `${...}` references, resolved
recursively through dicts and lists before the handler runs (see
"Variable resolution" below).

#### `type: capability` (`steps/capability_step.py`)

Calls a model through the engine's transparent inference proxy:
`POST /packages/{model}/infer/{capability-id}`.

| Config key | Required? | Meaning |
|---|---|---|
| `capability` | **yes** | e.g. `stt`, `translate`, `tts`, `llm`. |
| `model` | no | Usually `${settings.<x>_model}` — see "Model resolution" below. Left unresolved, the step calls `_only_installed_model()`: the first model the engine reports installed for this capability, in catalogue order. Zero installed is a hard failure naming the capability. |
| `params` | **yes** | Every parameter, BY NAME, using the names in `capability-interfaces.md` (`file`, `text`, `language`, `source_lang`, `target_lang`, `voice`, `prompt`, ...). A value that is a file — a step's `{"path": ...}` output or raw bytes — is sent as that file. |

A capability step has no `input:` key. A step that carries one is refused, because a bare value has no name for the model to receive it under (see "Contract validation" below).

**The route is the capability id.** A manifest declares no `endpoint`, so
the step posts to `/infer/{capability-id}`. It still honours a legacy
`capabilities.<name>.endpoint` in the resolved model's own
`GET /packages/{model}/manifest` (cached per engine+model), for a package
published before that rule; with none declared, or when the manifest can't
be read, it uses the capability id.

**Wire shape** (`hutash_workflow/wire.py`) — ONE format, the one Studio
sends: a single JSON body `{"fields": {...}}`. Each value rides under the
name the model's manifest declares; a file is base64-encoded under its
input's name; every control the step does not set takes its manifest
`default`; and an audio input that declares `target_sample_rate` and
`target_channels` is decoded to PCM first. A model that works in Studio
therefore works in a workflow. A binary response (e.g. TTS audio) is
written to `work_dir` and returned as a file-shaped
`{path, format, content_type, size_bytes}` — never raw bytes — so it
flows into a following `ffmpeg` step unchanged.

**Contract validation** (`hutash_workflow/contracts.py`) — checked when an
app STARTS (every workflow in its folder) and again on each run, against
the model the settings resolve to. A capability step is refused when it:

1. carries a bare `input:` instead of `params:`;
2. names a parameter the capability does not declare under `inputs:` or
   `controls:` (the error lists what is available); or
3. leaves out an input the capability declares `required: true`.

A model whose manifest cannot be read has nothing to check rules 2 and 3
against, so they are skipped for that step; rule 1 never needs the
manifest. An app that fails the check at start does not start.

**Response unwrapping** picks ONE field from the model's full JSON
response, richest first: `segments` (has timing) → `text` → the whole dict
if neither is present. `text` is the output of every `stt`, `translate`
and `llm` model (`capability-interfaces.md`).

**`capability: translate` with segment-shaped `text`** (a
`{start,end,text}` dict list, or a formatted SRT/VTT string from an
upstream `transcribe` sub-workflow) takes a SEPARATE path: contextual
sliding-window translation, one call per segment with up to 2 neighbors
either side (shrinking to fit a ~400-token budget; sentences are split
first, since Marian-family models translate one sentence at a time),
emitting its own intermediate progress events between the step's own
0%/100%. Free-text (quick-translate) input skips this and goes through
the plain single-shot path.

#### `type: ffmpeg` (`steps/ffmpeg_step.py`)

| Config key | Required? | Meaning |
|---|---|---|
| `action` | **yes** | `extract_audio`, `convert_format`, `get_duration`, `get_metadata`, `burn_subtitles_ass`, `replace_audio`. |
| `input` | **yes** | File-shaped (`{"path": ...}`) or a literal path string. |
| `params` | action-specific | See below. |

| Action | `params` | Returns |
|---|---|---|
| `extract_audio` | `format` (default `wav`), `sample_rate` (default `16000`), `channels` (default `1`) | `{path, format, sample_rate, channels}` |
| `convert_format` | `format` (**required**) | `{path, format}` |
| `get_duration` | — | a float (seconds), via ffprobe |
| `get_metadata` (also the fallback for any action not otherwise matched) | — | the full ffprobe JSON dict |
| `burn_subtitles_ass` | `subtitles` (**required**, path to a `.ass` file), `height` (optional, scales before burn-in) | `{path, format: "mp4"}` — uses the `ass` libass filter (never `subtitles`, which also accepts a style-flattening `force_style`); H.264 encoder auto-probed per host |
| `replace_audio` | `audio` (**required**, path), `audio_codec` (default `aac`), `format` (default `mp4`), `shortest` (bool, default off) | `{path, format}` — `-c:v copy` (frames untouched), explicit stream mapping (`-map 0:v:0 -map 1:a:0`), and deliberately does NOT truncate to the shorter stream unless `shortest: true` |

`extract_audio` also takes `no_sound_message` (beside `action`, not in `params`): the sentence for a file with no
sound track, in the app's own words. Default: "This file has no sound, so there is nothing to work with."
A failed ffmpeg step reports that kind of plain sentence on its first line and the program's own output after it;
screens show the first line and keep the rest under "Show details". A `stt` answer with no words at all ends the run
with "No speech was found in this file." (`empty_result` in the capability catalogue).

#### `type: ffmpeg_recipe` (`steps/ffmpeg_recipe_step.py`)

A named recipe run by the bundled ffmpeg with a FIXED argument list: nothing the workflow or a person types is ever put in a shell string or read as an ffmpeg option, and the file names are separate arguments after `-i` and at the end.

| Config key | Required? | Meaning |
|---|---|---|
| `recipe` | **yes** | `audio_mp3`, `audio_wav`, `audio_cut_silence` (mp3 with quiet of 0.7 s or more below -35 dB removed), `video_mp4`, `video_compress`, `video_gif` (first 10 seconds). |
| `input` | **yes** | File-shaped or a literal path. |
| `preset` | for two recipes | `video_compress`: `smaller` (720 high) or `tiny` (480 high); `video_gif`: `small` (320 wide) or `medium` (480). Variables allowed; the recipe's first preset is the default; anything else is refused. |
| `no_sound_message` | no | The sentence for a file with no sound track. |

Returns `{path, format}`, a new file in the run's scratch folder; the shell saves it beside the source and never over anything.

#### `type: picture` (`steps/picture_step.py`)

Resize or convert a picture without a model (Pillow, imported only when the step runs). Operation `resize` takes a preset (`large` 2048, `medium` 1280, `small` 640 pixels on the long side, or `half`) and never makes a picture bigger; operation `convert` takes `format` (`jpg`, `png` or `webp`; a picture with transparency saved as jpg is put on white). Returns `{path, format}`.

#### `chunk:` on a `capability` step (`steps/chunked.py`)

`chunk: {param, max_chars, clean}` makes the step read a long text in pieces: the text of `param` is cut at paragraph and sentence ends (about `DEFAULT_MAX_CHARS` characters a piece), the ordinary capability step runs once per piece, and the sound answers are joined into ONE wav. `clean: markdown` leaves out markdown marks so they are not spoken.

#### `type: formatter` (`steps/formatter_step.py`)

| Config key | Required? | Meaning |
|---|---|---|
| `format` | **yes** | `srt`, `vtt`, `txt`, `json` (built in), or a name a HOST app registered via `register_format()` (a caption-styling `ass` renderer is the real example — the styling catalogue is a product decision, never generic runner code). |
| `input` | **yes** | A segment list, a capability response dict (its `segments` field is used), or an SRT/VTT string (auto-parsed). |
| `params` | no | Passed through to a registered renderer only. |

Rendering a TIMED format (`srt`/`vtt`/any registered one) from input that
parses to zero cues but is non-empty text is a hard error (a model
returned a flat transcript, not timed segments) — never a silently empty
file.

#### `type: workflow` (`steps/workflow_step.py`) — composition

| Config key | Required? | Meaning |
|---|---|---|
| `workflow` | **yes** | The sub-workflow's `id`, loaded from `<workflows_dir>/<id>.yaml`. |
| `inputs` | no | Map of the CHILD workflow's input ids → `${...}` expressions resolved against the PARENT's context. |

Runs through the SAME `WorkflowRunner` instance (shares
`engine_url`/`settings`/`workflows_dir` — not a separate execution
context). The child's full `outputs` dict becomes this step's `.output`
AND is threaded into `.outputs.<name>` (only `type: workflow` steps
populate `.outputs` — see "Variable resolution"). Circular references
and nesting deeper than **3 levels** (`MAX_WORKFLOW_NESTING_DEPTH`) are
rejected at LOAD time, recursively, before anything runs.

#### `type: file_read` / `type: file_write` (`steps/file_step.py`)

| Type | Config keys | Notes |
|---|---|---|
| `file_read` | `input` (**yes**, file-shaped or literal path), `parse` (no; `srt`, `vtt`, `json`, `auto`, or omitted for raw text) | `auto` sniffs the extension, then a `WEBVTT` header, defaulting to `srt`. |
| `file_write` | `input` (**yes**), `path` (**yes**, resolved), `format` (`srt` default, `vtt`, `txt` for a segment list — a plain string input is written as-is regardless of `format`) | A `${project.<subfolder>}` reference in `path` is **not yet wired** (the module's own docstring) — it resolves through the ordinary "no such step" error today; none of the shipped subs/podcast/dub workflows use `file_write`, for exactly this reason. |

### Outputs — `outputs.<id>`

| Field | Required? | Meaning |
|---|---|---|
| `type` | **yes** | `file`, `text`, or `subtitle_editor` (`models.py`'s comment) — a HOST-app value; the runner itself only acts on `words_from`/`primary` below. `subtitle_editor` is what `_transcript_output` (`routers/workflows.py`) looks for to decide which output is written to the project's `project.transcript_path` and shown by the editor. |
| `source` | **yes** | A `${...}` reference, resolved once all steps complete. |
| `label` | **yes** | Display name. |
| `formats` | no | Which export formats this output can render to (informational — consumed by `export_controls`, REGISTRY.md). |
| `primary` | no, default `false` | At most ONE output per workflow may set this — a second `primary: true` is a load-time error. Decides which output an editor opens / an export defaults to when a workflow declares several. |
| `words_from` | no | The id of ANOTHER output of this SAME workflow carrying this cue list's per-word timings (SRT/VTT can't encode a word time, so the rendered `source` output has already lost them — `words_from` points at the pre-formatting segments that still have them). Validated at load time: naming a non-existent output is an error. |

**`type` here is a different vocabulary from a model pipeline's
`ui.capabilities.<name>.outputs.<name>.role: primary`**
(`pipeline-format.md` §6) — same word "primary" even,
but one is a workflow-output flag `_resolve_outputs`/`_transcript_output`
actually check, the other is an opaque field inside a pipeline
manifest's `ui:` tree that only Studio/a vertical interprets. A value
valid in one means nothing in the other.

### Variable resolution — `${...}` (`resolver.py`)

Context available to every step, built up as the run progresses:

```
{
  "inputs":   {<input_id>: <value>, ...},
  "settings": {<setting_id>: <value>, ...},
  "<step_id>": {
    "output":  <that step's raw output>,
    "outputs": {<name>: <value>, ...}   # only for type: workflow steps
  },
  ...
}
```

- `${inputs.<id>}` — the resolved run input.
- `${settings.<key>}` — looked up in the `settings` dict the
  `WorkflowRunner` was built with (the vertical's persisted Settings, or
  whatever a per-run resolver returned — see below). **Never validated
  at load time** (`loader.py` accepts any `settings.*` reference
  unconditionally, since settings live in `vertical.yaml`/user prefs,
  invisible to the workflow loader) — a typo'd setting key is only
  caught at RUN time, as `VariableResolutionError`.
- `${<step_id>.output}` — that step's raw result.
- `${<step_id>.outputs.<name>}` — only resolvable for a `type: workflow`
  step, and `<name>` must be an output that step's sub-workflow declares.
- **These four are the only shapes.** Anything else — `${separate.vocals}`,
  `${step.output.text}`, `${inputs.file.name}`, `${step.outputs.x}` on a
  capability step — cannot resolve, and the loader refuses it at load with
  a message naming the reference and the allowed forms, so an app fails to
  start instead of failing on its first run. A capability step has ONE
  result, `${step.output}`; there is no way to pick a field out of it.
- A string that is EXACTLY one `${...}` reference resolves to the
  referenced value's real type (a list, dict, bytes) — this is what lets
  a step's `params:` value (or a formatter's `input:`) carry a segment list through unchanged, not a
  stringified version of it. A `${...}` embedded alongside other text is
  stringified and substituted in place.

**Load-time reference validation** (`loader.py`, workflows only —
`vertical.yaml` has no equivalent, per §1): every `${...}` in a step's
config or an output's `source` must resolve to a known input, an
(unchecked) `settings.*`, or a PRECEDING step's id — referencing a step
that runs AFTER the current one, or a name matching nothing at all, is a
`WorkflowValidationError` raised before the workflow ever executes,
naming exactly which step/output and which reference.

### `${settings.X_model}` resolution, and the per-run override seam

The engine-facing half of this — how a resolved model id turns into a
real `POST .../infer/{capability-id}` call — is documented in full in §2
above ("Capability / `model_selector` resolution"). This section covers
the OTHER half: how `context["settings"]` itself gets built for one run.

By default it's exactly what `GET /settings` returns — the vertical's
persisted Settings page values, unchanged. But **a vertical may register
a per-run override**
(`hutash_workflow.server.routers.workflows.set_settings_resolver`,
called once from the app's own `api/main.py` at startup — the module's
own docstring calls this "the one app-specific seam"): an async
`(settings, inputs) -> settings` hook, awaited before every run, that
can change what a `${settings.X}` reference resolves to based on THIS
run's own inputs.

Real example, now retired — hutash-subs used this hook for exactly one decision,
"which installed model serves the target language the user picked", until audit
rank 6 (2026-11-28) moved that decision into the workflow YAML as a `model:` rule
(see "A step can pick its model by a rule" above). Subs registers no resolver any
more and `api/services/translation_languages.py` is gone. The rule's behaviour is
the one the hook had:

1. A model the user chose in Settings wins (`prefer: ${settings.translate_model}`).
2. Otherwise the installed model that offers the run's own `target_lang`.
3. Otherwise an error naming the language and what IS offered. (The hook left the
   model unset and the step fell back to the first installed model, which could
   translate into the wrong language; the rule refuses instead.)

The hook itself still works for an app whose per-run settings change for a reason a
`model:` rule cannot express.

Without a registered resolver, `${settings.X_model}` is simply whatever
Settings holds — right for a vertical whose model choice never depends
on the run itself.

### SSE progress — `POST /workflows/{id}/run`

Request: `multipart/form-data` (file fields saved to a run-scoped
scratch dir under a `{"path", "filename"}` context value; non-file
fields as form strings) or a plain JSON body. Two keys are popped out of
`inputs` before the workflow ever sees them: `project_name` (creates a
project) / `project_id` (attaches to an existing one) — never real
workflow inputs.

Response: `text/event-stream`. Every line is `data: <json>\n\n`; exactly
one final event always arrives, even if the runner itself crashes (a
queued `None` sentinel in a `finally` guarantees it — the router's own
comment calls out the earlier bug where this hung the request forever).

**`{"type": "progress", ...}`** — zero or more, per step:

```json
{"type": "progress", "workflow_id": "...", "step_id": "transcribe",
 "step_name": "Transcribe Speech", "progress": 0.0,
 "message": "Transcribe Speech…", "state": "running"}
```

`state` is `running` (emitted once, `progress: 0.0`, before the step
starts), `complete` or `error` (once, `progress: 1.0`, after). Only
`type: capability` steps can emit MORE than these two — the contextual
translation path reports `progress` per segment translated, since it
makes many engine calls inside one step.

**`{"type": "result", ...}`** — exactly once, last:

```json
{"type": "result", "run_id": "<32-hex>", "workflow_id": "...",
 "outputs": {"subtitles": {"path": "...", "file": "subtitles.srt", "run_id": "..."}},
 "steps": [{"step_id": "...", "output": "...", "state": "complete", "error": null}],
 "state": "complete", "error": null,
 "project": {"id": "...", "name": "..."},
 "saved_to": {"subtitles": "transcripts/subtitles.srt"},
 "working_file": "notes.json"}
```

- `outputs` — every declared output, resolved. A file-shaped one gets
  `file` (its name under this run) and `run_id` added ONLY when it
  actually lives inside the run's own scratch dir — fetch it at
  `GET /runs/{run_id}/files/{file}`. Run directories, and every such
  URL, do not survive a restart.
- `project` / `saved_to` / `working_file` are present only when the
  request named or created a project. `saved_to` maps each output id to
  where it landed inside the project; `working_file` (present only when
  `vertical.yaml`'s `project.working_file` is set) is the path to the
  ONE JSON record holding every text output the run produced, keyed by
  output id.
- **A FAILED run (`state: "error"`) still carries a partial
  `outputs`/`saved_to`** — every output whose source steps completed
  before the failure is resolved and persisted; only outputs that
  genuinely can't be reached (their step never ran) are dropped. A
  four-step dub that dies on the final mux still keeps its transcript,
  translation, and generated voice-over on disk — deliberate (see
  `runner.py`'s own comment on `_resolve_outputs`), not a bug to route
  around.

Related, narrowly-scoped endpoints: `GET /workflows` (registered
workflow ids), `GET /workflows/{id}` (its `id`/`name`/`version`/
`inputs`/`outputs` — never its `steps`, which are not exposed over the
wire), `POST /runs/save-to-project` (a server-side copy of a run's own
file into a project, for a binary deliverable like a dubbed MP4 that a
browser should never have to round-trip).

### Complete annotated example — hutash-subs's `transcribe-translate.yaml`

The same workflow §3's worked `vertical.yaml` wires up (`new_project`'s
`action_button` names `workflow: transcribe-translate`), quoted in full:

```yaml
id: transcribe-translate
name: Transcribe + Translate
version: 1.0

inputs:
  media_file:
    type: file
    accept: [video/*, audio/*]
    label: Drop your video or audio here
    required: true
  source_lang:
    type: dropdown
    options:
      - {value: auto, label: Auto Detect}
      - {value: en, label: English}
      - {value: hi, label: Hindi}
      - {value: ta, label: Tamil}
    default: auto
    label: Source Language
  target_lang:
    type: dropdown
    options:
      - {value: hi, label: Hindi}
      - {value: ta, label: Tamil}
      - {value: te, label: Telugu}
      - {value: kn, label: Kannada}
      - {value: ml, label: Malayalam}
      - {value: bn, label: Bengali}
      - {value: mr, label: Marathi}
    label: Translate To
    required: true

steps:
  # Reuse the transcribe workflow as a sub-step
  - id: transcribe
    name: Transcribe Speech
    type: workflow
    workflow: transcribe
    inputs:
      media_file: ${inputs.media_file}
      source_lang: ${inputs.source_lang}

  - id: translate
    name: Translate Segments
    type: capability
    capability: translate
    model: ${settings.translate_model}
    params:                               # everything by name — see capability-interfaces.md
      text: ${transcribe.outputs.subtitles}
      source_lang: ${inputs.source_lang}
      target_lang: ${inputs.target_lang}

  - id: format_translated
    name: Format Translated Subtitles
    type: formatter
    format: ${settings.default_format}
    input: ${translate.output}

outputs:
  original:
    type: subtitle_editor
    source: ${transcribe.outputs.subtitles}
    label: Original Subtitles
    formats: [srt, vtt, txt]
  translated:
    type: subtitle_editor
    source: ${format_translated.output}
    label: Translated Subtitles
    formats: [srt, vtt, txt]
    primary: true
    words_from: translated_segments
  translated_segments:
    type: file
    source: ${translate.output}
    formats: [json]
    label: Translated Segments (JSON)
```

Annotated:
- **`transcribe` is `type: workflow`, not a copied set of steps.** It
  reuses the standalone `transcribe.yaml` (its own `ffmpeg` →
  `capability: stt` → `formatter` chain) so "transcription-only" and
  "transcribe + translate" run the exact same transcription — one
  implementation, two entry points.
- **`translate.input` reads `${transcribe.outputs.subtitles}`**, not
  `${transcribe.output}` — because the parent-side `transcribe` step
  here is `type: workflow`, its `.output` IS its child's whole outputs
  dict, and `.outputs.subtitles` is how the parent reaches one named
  member of it (see "Variable resolution" above).
- **`translate.model` is `${settings.translate_model}`**, resolved
  through hutash-subs's registered `resolve_translate_model` — which,
  for THIS run, ignores whatever is literally stored in Settings and
  instead picks a model supporting `target_lang`, unless the user
  explicitly turned on "Choose Translation Model."
- **Three outputs, one `primary`.** `translated` is what an editor opens
  and an export defaults to; `original` is kept for reference, never
  defaulted to, because handing back the untranslated transcript would
  read as "translation didn't happen" even though it did.
- **`translated.words_from: translated_segments`** — SRT (what
  `format_translated` rendered `translated` to) can't carry a per-word
  time, so the animated caption styles need the pre-formatting
  `translate` step's own output, which still has them (proportionally
  re-derived across each cue, since a translation model returns words
  with no timings of their own — see `capability_step.proportional_words`).
- **No `file_read`/`file_write`/`ffmpeg` step appears in THIS file** —
  they live one level down, inside the `transcribe` sub-workflow it
  composes. A `full-dub`-style workflow (hutash-dub) is the shape that
  uses `ffmpeg`'s `replace_audio` directly, at its own top level, for
  its final mux step.

---

## 6. Application `manifest.yaml` — field-by-field schema

**There is only one `manifest.yaml` parser in the engine.**
`daemon/ext/packages/reader.go`'s `applyManifest()` → `PackageSpec`
(`spec.go`) is the SAME function documented field-by-field in
`pipeline-format.md` §1 — `type: application` and
`type: model_pipeline` are read by identical code. What differs between
the two package types is which fields an application actually
populates, and that installing an application additionally goes through
a SEPARATE Go subsystem afterward.

### Two install paths, two Go packages

| | Model pipeline | Application |
|---|---|---|
| Install call | `POST /packages/{id}/install` | `POST /apps/install` |
| Go package | `ext/packages` (`PackageSpec`, `reader.go`) | `pavaka` (`Manifest`, `manifest.go`/`request.go`) |
| What it reads | `manifest.yaml` directly, as the whole identity source | `manifest.yaml` merged with a SECOND file (below) into one flat spec before Pavaka ever sees it |

An application's `manifest.yaml` is read at least twice in practice:
once, minimally, by whatever needs its declared `type:` before an
engine call is even made (Developer Mode's own
`dev_packages.declared_type`/`parse_local_application` read it directly
with Python's `yaml.safe_load`), and again — merged with
`application/config/app.yaml` — as the flat JSON body
`pavaka.ParseInstallRequest` actually installs from. The shared Go
`applyManifest()`/`PackageSpec` reader (§ below) is written generically
enough to parse either package type's `manifest.yaml`, but this session
did not confirm it is what an INSTALLED application is tracked by
afterward — this machine's own engine storage root keeps app installs
under a separate `environments/` directory (Pavaka's own `<envDir>/
application` convention) alongside, not inside, the pipeline-oriented
`packages/` vault. Treat `ext/packages.PackageSpec` and `pavaka.Manifest`
as two independent readings of the same file for two different
purposes, not one canonical parse feeding two subsystems.

### `manifest.yaml` — the shared parser's fields, applied to `type: application`

(Same parser `pipeline-format.md` §1 documents in
full; this table calls out what changes for an application.)

| Field | Application usage |
|---|---|
| `id` | **Required** — the only field whose absence fails parsing outright. |
| `name`, `version` | Same as a pipeline. |
| `type: application` (or `app`) | Routes hutash-os's own dispatch to the app-install path rather than a pipeline install — `dev_packages._APPLICATION_TYPES = {"application", "app"}`. |
| `runtime`, `gpu`, `min_vram_gb`, `recommended_vram_gb`, `min_ram_gb`, `required_cpu_features` | Parsed identically, but meaningless for an app that never loads a model into its own process — every real shipped vertical (subs/podcast/dub) leaves these unset. **`runtime` here is NOT the field Pavaka's install request also calls `runtime`** — that one maps to `Manifest.Backend` (`"venv"`/`"container"`) and comes from the SEPARATE merged install spec below, not from this key. Two same-named, differently-scoped fields. |
| `capabilities` (`[{id, modality}]`) | **Not what an application declares its needs with.** This is the pipeline-side "what do I PROVIDE" list; a real application manifest (`hutash-subs/manifest.yaml`) leaves it empty — see `capabilities_needed` below. |
| `description` | Falls back to the Setup gate's Welcome-screen sentence when `vertical.yaml`'s own `app.description` is absent (REGISTRY.md's `setup_guard`). |
| `license` | Bare SPDX string — hutash-subs/podcast/dub all declare `MIT` here with no license TEXT anywhere in the package (a separately audited finding — see this workspace's `AGENTS.md`, Architecture Protection). |
| `min_os_version` | Same as a pipeline — relayed, never compared, by design. |
| `requires` (`{kit, widgets}`) | What the app needs from the shell that hosts it. `kit` is the shared screens' API number (the one integer in `packages/hutash_vertical_ui/kit.json`); `widgets` are the widget ids its `vertical.yaml` uses. **Generated, never typed:** `python scripts/validate_package.py <folder> --requires` prints the block, and `validate` warns when a hand-written list differs from what the app uses. The engine relays the block unchanged and never compares it; the shell's install gate does. Absent means no requirement, so every package published before the field existed keeps installing. Not the same thing as `requires:` on an `action_button` widget in `vertical.yaml` — that is a different file. |
| `source` (`{repo, commit}`) | An application's actual code pin, for a git-sourced app. **Developer Mode always overwrites this** to `{type: local, path: <picked folder>}` regardless of what the file declares (`dev_packages.parse_local_application`) — loading a local folder always means "run THIS folder," never whatever the manifest's own `source:` says. |
| `ui` (opaque map) | **Not the pipeline's UI contract.** `package-types.md` calls a `ui:`/`capabilities:` block "Forbidden" for an application — but the real, currently-shipped `hutash-subs/manifest.yaml` declares `ui: {display_name, icon, category}` anyway. The shared parser stores it into `PackageSpec.UI` regardless of type (nothing rejects it), and this session found no code path on the hutash-os side that reads those three keys back out for an app — an open question (consumed somewhere, or vestigial) rather than one resolved here. |

### Shell-facing manifest fields (run 5D)

The shell reads these from `manifest.yaml`; it keeps no list of apps. All are optional.

| Field | Meaning |
|---|---|
| `dock: {label, order}` | Pins the app to the dock under that label, in that order. Studio is pinned this way; nothing else about it is special. |
| `ui.frame_query` | A query string added to the app's frame address (Studio declares `managed=1`), beside the shell's own `hutash_hosted=1`. Default: none. |
| `ui.ready_path` | The path the shell polls before it shows the app. Default `/`. |
| `cli_name` | The word after `hutash` on the command line and in the app's tool names. Default: the id without a leading `hutash-`. One shared rule (`hutash_workflow/cli_name.py`, `daemon/pkg/cliname`): lowercase letters, digits and hyphens, 1 to 32 long, not a built-in command word, and not taken by another installed app. `package_check` reports a bad one as `manifest.cli-name`. |
| `python_exception: "<reason>"` | A vertical that genuinely needs its own Python says why here (20 characters at least). Without it the contract test refuses any `api/` code in the package. |

**`capabilities_needed` — a completely different mechanism, same file,
unrelated to the Go parser above.** This is what a real application
manifest actually uses to declare what it needs
(`hutash-subs/manifest.yaml`'s own
`capabilities_needed: [stt, translate, llm]`). It is read ONLY by
hutash-os's own Python, `get_declared_capabilities()`
(`packages/hutash_workflow/server/services/engine_client.py:437-450`) —
`yaml.safe_load`ing the manifest file directly and pulling the flat
`capabilities_needed` list straight out, entirely independent of the Go
engine's `applyManifest`/`PackageSpec.Capabilities` field (a
differently-shaped `[{id, modality}]` list meant for a PIPELINE's
declared capabilities). Two keys, two shapes, two separate parsers (one
Go, one Python), one file — this is what `setup_guard`, the Models
page's grouping, and `vertical.yaml`'s `setup.required_capabilities` all
actually key off of; the Go-side `capabilities` field plays no part in
it for an application.

### Tool sets: `surface: actions` (run 9C)

A package that is only quick actions: no window, no project. It installs and runs like any application (the same
generated backend runs its workflows), and declares:

```yaml
type: application
surface: actions
capabilities_needed: [upscale]
quick_actions: [...]          # at least one (docs/design/quick-action-template.md)
```

`application/vertical.yaml` holds `app:` and `workflows:` only. The package check refuses any other `surface` value, a
tool set with no quick action (`surface.no-actions`), and one with `pages:` or `tasks:` (`surface.has-window`). The
shell gives it no Home tile and no tab; the Store lists it under "Quick actions".

### `application/config/app.yaml` (or legacy `application/config.yaml`) — application-only

Merged on top of `manifest.yaml` (`dev_packages.parse_local_application`,
mirroring `catalogue_reader._merge_package_zip`'s precedence for a
zipped install) into the flat JSON body `pavaka.ParseInstallRequest`
(`daemon/pavaka/request.go`) reads for `POST /apps/install`:

| Field | Required? | Meaning |
|---|---|---|
| `entrypoint` | not enforced by the parser | The FULL command Pavaka execs — never a bare script path. `hutashd` passes this string straight to `fork/exec` (`ext/appmanager.parseEntrypoint`) with no interpreter of its own, so `entrypoint: api/main.py` fails at first launch, not at install (`%1 is not a valid Win32 application` on Windows — confirmed live, hutash-karaoke's first Developer Mode install). See the caveat right after the shipped example below for why hutash-subs's own repo file looks like it gets away with the bare form. |
| `workdir` | no | Working directory for the launched process. |
| `health` | no | A bare string (`/health`) OR `{endpoint: "/health"}` — both forms are tolerated and normalized to the plain string internally. |
| `port` | no | `0` means "engine assigns from its pool" (the real hutash-subs value) — int, string, or a list of ints all parse; a `.hutash` catalogue package may also use `{internal: N}` (confirmed against `hutash-studio.hutash`), normalized the same way. |
| `python` (or nested `environment.python`) | no | The interpreter version; a top-level `python` wins if both are present. |
| `runtime` | no, defaults `"venv"` | `"venv"` \| `"container"` — becomes `Manifest.Backend`. |
| `env` | no | Map of strings, passed to the launched process. |
| `managed` | no | `true` only for a first-party engine backend (Studio, a vertical) — never for a community app. |
| `packages` | no | A LIST of package entries (each may carry `variant`/`index_url`/`no_deps`/`force_reinstall`), resolved against host hardware at install time. **A different shape from `application/packages.yaml`'s `common`/`variants`/`system_packages` map that a PIPELINE's own `packages.yaml` uses** — same filename, two incompatible schemas, read by two different Go packages. |
| `requirements` / `extra_requirements` | no | `requirements.txt` filename(s), relative to the cloned/copied source. Real hutash-subs value: `requirements.txt`. |
| `frozen` | no | `true` layers `packages`/`requirements` as a locked `--constraint` rather than installing them directly. |
| `preserve` | no | Paths carried forward across a reinstall of the same app id (e.g. ComfyUI's `custom_nodes`). |
| `build` | no | A shell command run after dependencies install, before the app is considered ready (Studio's frontend bundle step). |
| `source` | conditionally required | `{type: git\|local\|pypi\|self-bootstrap\|url, url, ref, commit, path, venv_dir_env_var, bootstrap_cmd, shell, inference, manifest, assets}` — **`commit` is required, and parsing fails without it, when `type` is `git` or `self-bootstrap`** — a `ref` alone (a branch/tag) is rejected, since two installs of "the same" entry could otherwise resolve to different upstream commits. |

Real, complete, shipped example — hutash-subs's own three files, in full:

```yaml
# manifest.yaml (repo root)
id: hutash-subs
name: Hutash Subs (Beta)
version: 1.0.0
type: application
description: Transcribe and translate video subtitles locally using AI models
author: Hutash          # not read by the Go parser at all — decorative only
license: MIT

capabilities_needed:
  - stt
  - translate
  - llm                  # Hanu's Models-page section, marked optional in vertical.yaml's setup:

ui:
  display_name: Hutash Subs
  icon: resources/icon.svg
  category: Video Tools
```

```yaml
# application/config.yaml
port: 0                    # 0 = engine assigns a port (dynamically assigned by the OS)
health: /health
managed: true
entrypoint: api/main.py
```

```yaml
# application/packages.yaml (application shape — NOT the pipeline shape)
requirements: requirements.txt
python: "3.12"
```

`author` in the real manifest above is not one of `applyManifest`'s
fields, and Pavaka's `installRequest` doesn't read it either — present
in the shipped file, read by nothing this session found. Not harmful,
just worth knowing before assuming every key in a real file is
load-bearing.

**This shipped `config.yaml`'s bare `entrypoint: api/main.py` never actually
reaches Pavaka in that form.** hutash-subs is a first-party vertical:
`hutash-os/scripts/stage-verticals.ps1` builds its real catalogue package
from scratch and writes its OWN `application/config/app.yaml` (higher
precedence — see the section heading above), synthesizing
`entrypoint: python -m uvicorn api.main:app --host 127.0.0.1 --port
$($v.DevPort)` plus a matching `ports: [{internal: $($v.DevPort)}]`,
regardless of what this repo file says. A real install of hutash-subs never
reads this file's `entrypoint` at all.

Developer Mode (`dev_packages.parse_local_application`) has no equivalent
staging step — it reads exactly this file and installs it verbatim. An app
loaded through Developer Mode that copies this shipped example literally
will install successfully and then fail at first launch with the
Win32-application error above. Write the full command directly instead —
see `getting-started.md` Step 3 for the corrected, Developer-Mode-safe
shape.

---

## 7. Friction points found during this audit

0. **`hutash-registry`'s published `hutash-subs.hutash` is stale
   relative to the `hutash-subs` repo's actual current source** — not a
   documentation problem, a real distribution gap. The published
   package's `vertical.yaml` (367 lines) is missing the entire `hanu`
   page, has no `llm_model` setting, and uses an older editor-page
   layout (separate `export`/`styles` pages) instead of the current
   `tabbed_panel`-based one (440 lines, quoted in full in §3 above).
   Confirmed by direct extraction and diff of both files at
   documentation time (2026-09-12). Whatever real users installing
   Hutash Subs from `hutash-registry` today are running, it does not
   have the Hanu assistant feature that exists in this repo's current
   source and current widget registry. This should be looked at as a
   release/publishing gap, separately from this documentation task.

1. **`REGISTRY.md`'s own widget count was stale** — its "Creating new
   widgets" section said "Twenty-three widgets exist" against an actual
   count (verified against `src/widgets/builtins.ts`'s `registerWidgets`
   call) of **29**. Fixed directly in `REGISTRY.md` in this pass; noted
   here so a future audit knows this one is closed rather than
   re-discovering it.

2. **No schema validation exists for `vertical.yaml`** (see §1's own
   note). A future package-authoring agent generating a malformed file
   gets silence, not an error — every downstream default just quietly
   activates. Contrast with the workflow-YAML loader, which validates
   strictly. This asymmetry is worth fixing before an agent is trusted
   to generate `vertical.yaml` unsupervised.

3. **Three unrelated "layout" vocabularies share loose terminology in
   this workspace**, and nothing enforces which applies where:
   - `vertical.yaml` page `layout:` — closed set `single` |
     `two-panel` | `three-panel` | `editor` (types.ts:93)
   - The legacy top-level `layout:` block's own `type:` — a
     differently-scoped `three-panel`|`two-panel`|`single` (types.ts:37)
   - `aggregator-3panel` — a Studio **model-pipeline** manifest.yaml
     layout hint (e.g. opus-mt-en-hi's `manifest.yaml`), for Studio's
     own model-detail page — **has nothing to do with `vertical.yaml`
     at all**, despite the naming similarity.

   An authoring agent that has seen `aggregator-3panel` in a pipeline
   manifest and reaches for it in a `vertical.yaml` page's `layout:`
   will silently get `single` instead (per the "anything else falls
   back to single" rule) with no error explaining why.

4. **`hutash-app`'s `CONTRIBUTING.md` (step 5) references
   `docs/HUTASH_FORMAT.md`** — that path does not exist in that repo.
   The real, actively-maintained file is `hutash-os`'s
   `docs/reference/HUTASH_FORMAT.md`. A stale cross-repo pointer.

5. **The widget/design reference itself is split across two repos in a
   way that isn't obvious from either one**: the widget *code* and
   `REGISTRY.md` live in `hutash-os` (`packages/hutash_vertical_ui/`),
   but the design-token/layout-system-level spec
   (`VERTICAL-UI-DESIGN-SPEC.md`) lives in `hutash-subs`, not
   `hutash-os` — a vertical repo, chosen presumably because it was
   authored while building that vertical, not because it's
   conceptually scoped to it. Anyone looking for "the" UI spec starting
   from `hutash-os` (where the actual implementation is) won't find it
   there.

6. **Neither `create-vertical.md` nor `REGISTRY.md` nor
   `VERTICAL-UI-DESIGN-SPEC.md` mentions `.hutashm`** — all three
   predate today's migration and describe every application/vertical
   package as `.hutash` (correctly, for that type) without noting that
   pipelines a vertical depends on are now `.hutashm`. Not a
   correctness bug in those docs (verticals genuinely stay `.hutash`),
   but a reader could reasonably wonder why a capability's own package
   isn't shown with the same extension anywhere in the vertical-side
   documentation.

7. **An application declares its needed capabilities through
   `capabilities_needed`, a key the Go engine's own manifest parser does
   not read at all.** `applyManifest` (`daemon/ext/packages/reader.go`)
   only ever populates `PackageSpec.Capabilities` from a `capabilities:`
   key shaped `[{id, modality}]` — the PIPELINE side's "what do I
   provide" list. An application's real declaration
   (`hutash-subs/manifest.yaml`'s `capabilities_needed: [stt, translate,
   llm]`, a flat string list) is read by a second, independent parser —
   hutash-os's own Python `get_declared_capabilities()`
   (`packages/hutash_workflow/server/services/engine_client.py:437-450`)
   — that `yaml.safe_load`s the same file directly and never touches the
   Go struct. An authoring agent that declares `capabilities` (the
   Go-documented key) on an application, expecting it to gate
   `setup_guard`, would produce a manifest that parses without error and
   simply never gates anything — see §6 above.

8. **`hutash-subs/manifest.yaml` declares a `ui:` block
   (`{display_name, icon, category}`) despite `package-types.md`
   calling `ui:`/`capabilities:` "Forbidden" for an application.** Nothing
   in the shared parser rejects it — `applyManifest` stores it into
   `PackageSpec.UI` unconditionally, regardless of `type:`. This session
   found no hutash-os code path reading those three keys back out for an
   app (unlike a pipeline's `ui.capabilities`, which Studio/a vertical
   genuinely interprets), so it's left as an open question — a real
   consumer this audit didn't find, or three keys nobody reads — rather
   than resolved either way. Worth a direct check before an authoring
   agent is told to omit or include this block on the strength of either
   doc alone.

9. **`application/packages.yaml` means two different, incompatible
   things depending on package type**, despite the identical filename
   and identical position in the folder layout. A pipeline's version is
   a map (`python`/`common`/`variants`/`system_packages`,
   `pipeline-format.md` §1); an application's version
   (merged into `POST /apps/install`'s body by
   `dev_packages.parse_local_application`) is `requirements`/
   `extra_requirements`/`packages` (a flat list, optionally of richer
   per-entry objects) read by an entirely different Go package
   (`pavaka`, not `ext/packages`). Copying one file's shape into the
   other package type produces a file that parses (both are permissive)
   but supplies none of the fields the actual installer for that type
   reads.

10. **`application/config/app.yaml`'s `entrypoint` is not enforced at
    parse time.** `pavaka.requiredFieldsMissing` checks `id`/`name`/
    `version` and, conditionally, `source.commit` — never `entrypoint`.
    An application missing it installs successfully and only fails when
    the engine actually tries to launch it, which is a much later and
    less legible failure than a rejected install would be.



## Capability ids and their parameters

A `type: capability` step names a capability by its short id and passes its
parameters by the standard names under `params:`. The full definition, with
types, is `reference/capability-interfaces.md`; this is the same list at a glance
so a workflow author does not have to leave this page.

| `capability:` | required `params:` | returns |
|---|---|---|
| `stt` | `file` (optional: `language`) | `text`, `segments` |
| `tts` | `text` (optional: `voice`) | `audio` |
| `translate` | `text` (optional: `source_lang`, `target_lang`) | `text` |
| `image` | `prompt` (optional: `negative_prompt`, `width`, `height`) | `image` |
| `llm` | `prompt` (optional: `max_tokens`) | `text` |
| `audio-sep` | `file` | `vocals`, `instrumental` |
| `music` | `prompt` (optional: `duration`) | `audio` |
| `voice-clone` | `text` (optional: `reference_audio`) | `audio` |
| `video` | `prompt` (optional: `width`, `height`, `num_frames`, `num_steps`) | `video` |
| `upscale` | `image` (optional: `scale`) | `image` |
| `remove-background` | `image` | `image` |

A step that uses another spelling, a bare `input:`, or leaves out a required
parameter is refused when the app starts and again on every run.

## Naming of workflow inputs

The examples above spell a workflow's own input ids the way the capability
standard spells its parameters (`file`, `source_lang`, `target_lang`), so an
input and the `params:` entry it feeds read the same. An input id is the app's
own name, not part of the capability contract: the contract is the `params:`
keys of a `type: capability` step, which the workflow runner checks against the
model's manifest on every run (`reference/capability-interfaces.md`). The
shipped verticals that predate the standard keep their own, older spellings
of the source-language and target-language input ids; that is harmless and is
not a template to copy.

## Caption styles and platforms as data

An app that burns or saves styled captions ships its looks as data, not code. The kit
(`hutash_workflow.ass_styles`, `ass_platforms`) turns them into ASS.

`application/data/styles/*.yaml`, one per style, in file name order (the order is the display order):

```yaml
id: minimal                      # unique; what `style_id` and `format: ass` params name
name: Minimal Lowercase
description: Quiet lowercase lines that fade in and out
tags: [podcast, vlog, calm]
style:                           # the ASS Style line
  name: Minimal
  size: scaled(46)               # scaled to the frame; 46 is the size on a 1080-tall frame
  bold: false
  outline: max(1, round(size * 0.03))
  alignment: 2
  margin_v: 40
unit: segment                    # segment | word | word_line (word_line needs `highlight: {colour, base}`)
events:
  - text: lower                  # none | upper | lower
    vars: {fade: 'max(60, min(220, span_ms // 3))'}
    tags: '\an2\pos(${centre_x},${subtitle_y})\fad(${fade},${fade})'
```

Numbers are expressions: `+ - * / //`, `min max round int`, `scaled(n)`, `color('#RRGGBB')`, and the names
`width height centre_x subtitle_y margin_x size span_ms` plus any `vars`. Nothing else is evaluated; an unknown name,
a call or an attribute is an error that names the style. `of: previous` (unit `segment` only) adds a second event
carrying the previous line. A bad file stops the app at start with the file name and the field.

`application/data/platforms/*.yaml`, one per preset: `id name description width height safe_top safe_bottom
subtitle_y max_width`, optionally `detect: true` (the preset a video of that shape resolves to) and exactly one
`fallback: true`. `auto` is reserved.

An app with `application/data/styles/` also gets `POST /projects/{id}/transcript` from the kit: it saves
`transcripts/subtitles.ass` (the styled file, carrying the transcript in ASS comments) and
`transcripts/subtitles.srt`. Body: `segments` (with word timings), optional `style_id` and `platform`.

**The captions pack (a decision of run 5D).** Caption styles, platforms and the caption overlay are a documented
widget pack of the shared kit (`style_picker`, `video_player` overlay, `export_controls` with a caption workflow,
`captionStyles`, `ass_styles`, `ass_platforms`), listed as such in REGISTRY.md. They are subtitle-domain code
living in the kit on purpose: any app that burns or saves captions uses them, and none of it is keyed to an app.
Moving the pack into its own package is a later decision, not a rule the kit enforces.

## Export as a workflow
The caption export is a workflow run, not a route: `render-styled.yaml` (`get_dimensions` probes the
frame so `platform: auto` lays out for the real video, `formatter` writes the ASS, `file_write`,
`ffmpeg` `burn_subtitles_ass` with `preset: speed`) and `render-plain.yaml` (`file_write` of the SRT,
`ffmpeg` `burn_subtitles`). Both stream progress when a listener is attached, and give the same
subtitle text and the same ffmpeg arguments as hutash-subs' `/export/mp4` for every style and platform
preset (`tests/unit/backend/test_render_workflow_parity.py`). A `type: json` input sent as a multipart
field is parsed as JSON, so a run that carries a video can also carry a transcript.

## App permissions: folders

A package that needs to read or write a folder of the user's says so in `manifest.yaml`. It never says where:
the user picks the folder on their own machine, once, and the shell records the grant.

```yaml
permissions:
  ids: [clipboard.read]            # optional; the plain list form (`permissions: [clipboard.read]`) is still valid
  folders:
    - id: inbox                    # the package's own short name for the need: a-z, 0-9, hyphen
      purpose: Where your recordings are kept     # one sentence, shown on the consent screen
      access: read                 # read | readwrite
    - id: subtitles
      purpose: Where the finished subtitle files go
      access: readwrite
```

- A need has exactly `id`, `purpose` and `access`. A `path` (or any other key) is an error: `package_check`
  reports `permissions.folders-invalid` with the entry and the reason. Ids are unique within a package; a package
  may ask for at most 16 folders.
- A file the user picks in a file dialog (or sends from the file manager) is a one-time grant for that file, so an
  app that only works on files the user hands it declares nothing.
- `package_check` also reports `folders` (the needs it read), `carries_own_code` and `own_code_files` (a short
  list; `own_code_count` is the total). A package with Python or other executable files of its own can do whatever
  that code does, whatever the kit checks, and the consent screen says so. A package that is only YAML runs inside
  the kit's checks.
- The shell's app summary (the catalogue reader's) carries the needs as `permission_folders`.

### How the folders are approved and enforced

- **Consent.** Opening an app that asked for folders shows a screen once per session: for each need, what the
  app wants it for (`purpose`), how much access it asks for, and a button to pick the folder yourself. "Not now"
  approves nothing and the app still opens. Settings > App permissions lists every need, shows the folder you
  approved, and revokes it. A package that ships code of its own gets a warning line on both screens.
- **Enforcement (the kit).** A run may touch the folders the app owns (its projects and data folders and the
  scratch folder of its runs), a folder you approved with enough access, and a single file you handed it this
  session (picked in a file dialog, or typed on the command line). That covers every file and folder input,
  every `file_read` and `file_write` step, every file output, and the MCP `output_path`. Anything else ends the
  run with one sentence naming the need to approve. A read-only approval refuses a write; a revoke applies to the
  next file the app touches; `..`, a relative path, an outward symlink and a lookalike folder name are judged on
  the resolved path.
- **Hanu can never grant or revoke.** `permissions_grant` and `permissions_revoke` are refused for Hanu even
  with `confirmed: true`, and Hanu is never told they exist. The grants live in one file under the Hutash
  storage root, shared by every app.
- **The honest limit.** The kit enforces this for packages made of declarations. A package with Python or other
  executable files of its own can reach whatever the process can, whatever the kit checks, which is why
  `package_check` reports `carries_own_code` and the consent screen says so.

## Quick actions (was "triggers", run 6C)

A package may declare quick actions that run one of its workflows or operations without opening the app. Every quick
action is **off** until the user turns it on on the Quick actions page; the package declares what it could do, the user
decides. The manifest key is `quick_actions:`; the old key `triggers:` is still read for one release and reports the
warning `triggers.legacy-key` (rename it). Any installed app may declare quick actions, and as many as it needs (run 6C:
the old "verticals only" and "at most 3" rules are gone; the Explorer menu only limits what is shown, see below).

```yaml
quick_actions:
  - id: watch                      # lowercase letters, digits, hyphens
    kind: folder                   # folder | file_menu | hotkey
    workflow: transcribe           # one of the package's own workflows ... or `operation: <id>` (exactly one of the two)
    accepts: [.wav, .mp3]          # file extensions (folder and file_menu)
    label: Transcribe new recordings
    input: audio                   # the workflow input that receives the file (or the copied text)
    output:                        # what the run makes, declared, never guessed (run 5D, P2)
      use: subtitles               # one of the workflow's own outputs
      type: srt                    # a catalogue output type: srt, vtt, txt, md, json, csv, html
      name: "{stem}.{inputs.target_lang}{ext}"   # the file name; {stem} is the source's name,
                                                 # {inputs.<id>} is that workflow input's default,
                                                 # {preset} is the chosen preset's id (run 6C),
                                                 # {ext} comes from `type`
    presettable: [target_lang]     # optional: workflow inputs a preset may set
    presets:                       # optional, at most 24: ready-made versions of the same action
      - id: tamil
        label: Tamil               # the menu says "<label> · Tamil"
        values: {target_lang: ta}  # only for inputs listed in `presettable`
    offer_at_install: true         # optional: offered on a first-run screen (file_menu only)
    concurrency: 2                 # optional, 1..4, default 1: how many files of a batch run at once
```

`input` and `output` are required for every trigger; `package_check` names the one that is missing
(`input-unknown`, `output-unknown`, `name-input-unknown`, a bad `type` or a bad template). The shell
keeps no per-app rule for naming a result: what is declared is what is made, and a name that is taken is
numbered `(2)`, never overwritten.

- `folder` and `file_menu` need a workflow with exactly one input of type `file`; a `hotkey` hands the workflow
  the text the user has copied, so it needs exactly one input of type `text` and no `file` input (run 4, E2). The user
  records the key combination on the Quick actions page; the answer appears in a small popup next to the mouse
  that never takes focus: **Copy**, **Replace** (puts the result on the clipboard and sends Ctrl+V to the program
  you were typing in; Windows first, elsewhere Replace is hidden and the popup says so) and **Open in <app>**.
  Nothing is saved. The shortcut works on the **selected text only** (run 5E, tightened in run 7A): Hutash remembers the clipboard,
  sends Ctrl+C to the program in front, and uses what arrived. If nothing arrived it says "Select some text first" and
  runs nothing; older text on the clipboard is never used in its place. Afterwards the old
  clipboard comes back, unless "Copy the result automatically" is on (then the result replaces it). Windows first; other
  systems keep clipboard-only. Each hotkey trigger has "Copy the result automatically" in its details on the Quick actions page (on by default). `package_check` reports a missing workflow or the wrong inputs as errors.
- A trigger never carries a path. The folder to watch is chosen by the user and is a folder grant like any other.
- `label` is at most 60 characters. There is no per-app limit and no "verticals only" rule (run 6C).
- A trigger takes no options at click time: it runs with the app's own Automatic settings (T2). It is **ready** only
  when the app is installed, the user switched it on, and a model for the capability of its workflow's model step is
  installed (T3). Otherwise the Quick actions page shows "Needs a <capability> model" with an Install button and the switch
  stays off; an Explorer entry whose model was removed is taken away.
- When two installed apps offer a right-click action with the same label for a shared file type, the menu shows each
  as `<label> (<App name>)` (T6).

### Presets, the Explorer submenu, batches and shortcuts (run 6C)

- **Presets.** A `presettable` action may list `presets`. The shipped presets are **off** until the user switches
  them on; an action that has presets shows only the switched-on ones, so with none on it has no menu entry. The user
  may also save their own presets (`custom_presets`, at most 24 per action, values checked against `presettable`).
  State lives in the shared trigger state file, per `app/action`.
- **One list instead of a switch each.** When an action has exactly one presettable input and the installed models say
  which values they offer for it (a language, a voice), the Quick actions page shows one dropdown: the workflow's
  default, one value, or **Ask each time**, which puts up to five favourites in the right-click menu so the person picks
  at the click. A package declares nothing extra for this. The field is named "Language" when the capability is named
  by language, else it uses the input's `label`.
- **One Hutash submenu.** Under the registry key of each file type (HKCU only) the OS writes one `Hutash` entry with the
  sub-entries `<label>` or `<label> · <preset label>` and a last entry `Customize...`, which opens the Quick actions
  page. Above 5 entries for one file type (`MAX_MENU_PER_TYPE`) the page warns; it never refuses. Settings > Quick
  actions holds the three switches that cover every action: the right-click menu, keyboard shortcuts, the progress pill.
  A click runs `<exe> --open-with <app> <action>[@<preset>] "<file>"`.
- **Batches.** Selecting several files and clicking once starts one click per file; clicks of the same app, action and
  preset that arrive within `WINDOW_SECONDS` (1.5 s from the first) share one run: the pill reads "1 of 3", it can be
  cancelled (`POST /api/triggers/runs/{id}/cancel`) and one summary sentence ends it. `concurrency` is how many files run at once.
- **Shortcuts.** The recorded key combination is checked by one rules file, `shortcut_rules.json`, read by Python and
  TypeScript alike. A combination is **refused** (Ctrl+Alt+letter or digit, which is AltGr on many keyboards;
  Shift+letter; Windows-reserved keys; the editing keys Ctrl+C, Ctrl+V and the like; Super combinations) or only
  **avoided** with a warning (Alt+letter, Ctrl+letter). Two actions cannot share a combination; the refusal names the
  holder. The suggested key is Ctrl+Shift+F9.
- **First-run offer.** After an install, a screen offers the `file_menu` actions that declare `offer_at_install` and
  were not shown before. Only the ticked ones (and their shipped presets) are switched on; everything shown is marked
  as seen so it is never offered twice. The screen is the shared overlay: per action the app's icon, its label, one
  line ("Right-click a video or audio file, then Hutash, then <label>"), the file kinds in words (data, `fileKinds.json`)
  and the shared switch; buttons "Not now" and "Add".
- **A preset that cannot run is greyed (6C-FIX).** A preset value is compared with the options the INSTALLED models
  declare for a control named like the input (the same lookup the runner's model rule uses). If no installed model
  covers it, the preset shows `ready: false` with a reason ("Needs a Tamil model for ...") and a button to Models; it
  cannot be switched on, and one already on leaves the right-click menu until a model covers it again. Where no
  installed model declares options for the control, nothing is blocked (no data is not a verdict).
- **Coming to the front.** "Customize..." and the tray's Open surface the window through one path (`foreground.rs`):
  the short-lived process grants the running one the foreground before the hand-over, which then shows, un-minimises and focuses.
- **The shortcut field always answers:** a refusal stays until the next key, recording shows "Press the keys... Esc
  cancels.", saving shows "Saving..." then "Saved".
- **Folder mode** runs the workflow once per matching file: `hutash-workflow run-folder PACKAGE WORKFLOW --folder PATH`
  or the `package_run_folder` operation. Files already done are skipped (a `.hutash-done.json` list in the output
  folder, `hutash-output` inside the folder by default), the first hard error stops the batch cleanly, and one
  JSON line is printed per file. It needs a folder the user approved for the package; only a person typing
  `--i-own-this-folder` on the command line can hand a folder over for one run, and that is logged.

### Background behaviour (run 5D)

A right-click or hotkey run never opens the Hutash window or the app's tab; only "Open in app" or "Open Hutash"
does. Every quick action of every app is told by one thing: a small borderless pill at the bottom centre of the
screen, whether or not any Hutash window is open. It shows the run going (and a percent only when the run reports
one), then "Done. ..." or one sentence saying why not, for a few seconds. A click that could not start is told the
same way. The pill takes no clicks: Cancel, Open result, Copy and Open in app are in the Activity panel, and a
shortcut's answer also opens at the mouse. Closing the window sends Hutash to the tray (Open Hutash, recent runs,
Pause triggers, Quit). A trigger never needs to know any of this: it only declares what to run and what it makes.

**One overlay frame (run 5E).** The pill and the shortcut pop-up speak as `<App display name> · <what it is doing>`
(for example "Translate · Translating subtitles...") with the Hutash mark and the app's logo beside it, drawn by one
shared frame. Your app supplies only its `name` and its logo; the shell never shows the id.

**Installed before this version (run 5E).** A trigger whose installed declaration fails today's package rules (for
example it has no `input` or `output`) is **out of date**: the Quick actions page and any run say "<App> was installed before
this version of Hutash. Reinstall it to use this.", its switch stays off, and nothing is started. A Developer Mode install
also shows the folder to load again in Settings > Developer. Reinstalling from a package that passes `package_check`
clears it.

**Plain wording (run 7A).** A right-click action reads "Right-click <the kind of file>, then Hutash, then <label>" on the
Quick actions page, the same sentence the first-run offer shows. Wording that said "copied" for a shortcut now says
"selected". An action's `id` is never reworded (a user's switch and shortcut are keyed by it), only its `label`.

**The old right-click entries (run 7A).** Before run 6C each action wrote its own flat entry ("Open with Hutash > <label>")
for its file types. On the first start after this version Hutash removes those, once, and only the ones it wrote
itself (the name starts with `Hutash.`, the text starts with "Open with Hutash > " and the command contains
`--open-with`); the single "Hutash" submenu is untouched. The result is recorded so it is not repeated.

**A newer copy in your folder (run 7A).** For a Developer Mode app Hutash remembers the folder it was loaded from and a
fingerprint of its package files (yaml, yml, json and py files; build and dependency folders and line endings are
ignored). When the folder differs, Settings > Developer and the app's card say "A newer copy is in your folder" with a
**Reinstall** button (the same as loading the folder again). An app loaded before this existed says to load the folder
once more in Settings > Developer; a folder that is gone says so.

## Tasks (vertical.yaml)

The shell's home screen shows what an app can do as plain-word cards, grouped by app. An app may declare them
in `application/vertical.yaml`:

```yaml
tasks:
  - title: Turn a recording into text           # plain words, up to 60 characters
    description: Pick an audio file and get a transcript   # one line, up to 160
    icon: mic                                   # an icon name; optional
    opens: transcribe                           # a page id or workflow id of this same app
```

- `tasks` is optional. An app that declares none gets one task per card in its `workflows:` list (label,
  description and icon of the card, opening that workflow), so nothing published before this field existed
  needs to change.
- `title` and `opens` are required; `opens` must be the id of a page in `pages:` or a workflow in `workflows:`.
  `package_check` reports a malformed task or an `opens` that matches nothing as an error, and returns the
  tasks the shell will show (`tasks`) and whether the app declared them (`tasks_declared`).
- At most 12 tasks. The catalogue entry's `tasks` (copied from `vertical.yaml` when the package is published)
  is what the shell reads for an app that is not running.

### The file guard switch

`app:file_guard` is a setting (or the environment variable `HUTASH_FILE_GUARD`, which wins) with two values:
`enforce`, the default, and `warn`. In `warn` mode the path guard logs the refusal and allows the path. It is
a **temporary** switch for the first release, so a file route nobody thought of cannot lock a user out while
it is found; only the exact word `warn` turns the guard down, and a setting that cannot be read means `enforce`.

### Refused paths and "Allow this file"

When the guard refuses a run, the result carries `denied: {path, access, kind}` beside the one-sentence `error`.
The app shows the sentence and an **Allow this file** or **Allow this folder** button. The button calls the
user's own routes, `POST /permissions/files` or `POST /permissions/folders` (this session only, never a whole
drive), and repeats the run. These routes are deliberately not operations, so an assistant cannot reach them.

### How a task opens the right place (the open hint)

A task card's `opens` is a page id or a workflow id of the same app. The shell does not know which, so it sends
both as one hint, `{page, workflow, prefill?}`, and the app resolves it: a page id wins; a workflow id goes to
the first visible page that runs it (`workflow:` or `plain_workflow:` in a widget); an id the app does not have
changes nothing. A fresh open carries the hint in the URL fragment (`hutash_open=<json>`, read once and removed
by the kit, like the session token); an app that is already open gets a `hutash:open-hint` message from its
parent frame, and says `hutash:open-hint-ready` once it is listening so a hint sent while it was loading is not
lost. A hint carries no path, token or command, and a page that guards unsaved work still asks first. `prefill`
is a question put in the app's Hanu box, ready to send; it is never sent for the user.

## The `host:` block: what an app does when the OS hosts it (run 6A)

An app with screens of its own (Studio is the first) declares, in `manifest.yaml`, which shared things it hands to the OS
when the OS hosts it. The OS reads the block (`hutash_workflow.host_format`, one reader for `package_check`, the catalogue
entry and the tests) and names no app. A feature that is not listed belongs to the app.

```yaml
host:
  schema: 1
  managed_signal: [url_param:managed, engine:/config/managed, env:HUTASH_MANAGED]   # the engine and the env are the truth; the URL parameter only paints early
  os_api: http://127.0.0.1:8780
  features:
    - id: theme                  # a stable id the app's own code names (one function reads it: host.policy)
      owner: os                  # os | app | engine
      under_os: delegated        # hidden | readonly | shown | redirect | delegated | disabled
      standalone: app            # app | frozen
      reads: os:theme            # where the value comes from under the OS; must be something the OS serves
      migration: none            # none | one_time | adapter
      note: paints the theme the OS pushes
```

`reads` may be `os:theme`, `os:llm_model`, `os:default_model.<capability>`, `os:app:telemetry_enabled`, `os:/api/fit`,
`os:/api/capabilities` (the capability words and each one's icon and colour), `os:/api/store/models`, `env:HUTASH_BASE_PATH`, `env:HUTASH_MANAGED` or `engine:/config/managed`; `package_check` refuses any
other with one sentence. Rule for the app: under the OS it reads the OS value and writes nothing of its own for that
feature; a value the person set before the OS owned it is shown once as "your previous choice" (adopt or ignore), never
copied silently. The OS pushes its theme to every app frame as the message `hutash:theme`.

## Model fit and the score scale (run 6A)

"Can this model run here" has one implementation: `hutash_workflow.fit.fit(entry, hardware, budget)`, served as
`GET /api/fit?ids=` and the `model_fit` operation. It answers `compatibility`, `performance`, `note`, `reason_code`,
`needs` and `usable`; no budget is `unknown` (no data is not a verdict); the VRAM reserve comes only from the engine's
Bhoomi (`vram_usable_mb`), and the 0.25 GB reserve applies only to a raw total. The score shown on a model card is on one
scale, 0 to 10 with one decimal. An app never recomputes fit: it asks the service.

The answer also carries `sentence`, the plain Hardware line for a card ("Fits your 4 GB GPU", "Runs on the processor",
"Runs on the processor, slower", "Needs 8 GB GPU", "Needs a newer processor"); it is empty when the verdict is `unknown`,
so the card shows a dash. The rule is Studio's classifier moved to the OS, and a parity test runs it over a real
catalogue capture (`tests/packages/data/live_capture_6cfix.json`) against Studio's own verdicts. The inputs matter as
much as the formula: the catalogue index must publish each model's declared `gpu` need (`required | optional | none`),
because `hardware_label` says "CPU" for both `optional` and `none` and the two are judged by different memory formulas.

## App window mode, the installer stamp and `first_app` (run 7B)

An installed app can be opened in a window of its own instead of a tab of the Hutash window. Nothing in the package
changes: the window shows the same app the tab shows, started the same way.

- **`hutash-os.exe --app <id>`** opens that app in its own window. The window is the app (see "The app window"
  below). `<id>` is the app's package id (lower-case letters, digits and dashes; anything else is
  refused). One window per app: asking again for an app that has a window brings that window forward. The shell stays
  single-instance, so a second `--app` launch is handed to the running Hutash, which opens or focuses the window and
  does not bring the main window forward. A first launch with `--app` keeps the main window hidden. An app window just
  closes; only the main window hides to the tray.
- **Identity.** Each app has its own Windows identity, `com.appsork.hutash.<id>`, so its window has a taskbar button of
  its own. An installed build also writes a Start menu entry "Hutash <Name>" that runs `--app <id>` with that
  identity; a dev build writes none. An app's own icon is `logos/<id>.ico` in the shell's resources; with none, the
  entry wears Hutash's icon.
- **One installer, a stamp.** The installer writes its own file name to `install-stamp.txt` beside the program. A
  file named `Hutash-<Word>-Setup.exe` carries the word `<Word>` (case does not matter); a plain `Hutash-Setup.exe`
  carries none. The word-to-app map is data, `catalogue/stamp_words.json` (`{"words": {"subs": "hutash-subs", ...}}`);
  adding a product means adding a line there and a web page, not code.
- **`first_app`.** On the first start the shell asks the OS backend (`POST /api/first-app/claim`) which app the stamp
  names. The answer is given once and recorded in the setting `first_app`. The shell then installs only that app
  through the Store's own install route (`POST /api/store/install/<id>`, the same call the Store button makes) and,
  when it is installed, opens it with `--app`. No stamp, an unknown word, a second start or a dev run installs nothing.
- **No app is installed without being asked for (run 7C, C1).** The `metadata.system` flag is gone: the shell no
  longer reads it, nothing installs an app on the first start, there is no "Setting up Hutash" wait, and every app can
  be removed. An older package that still carries `system: true` is read as an ordinary app. `metadata.featured: true`
  asks the Store to list the app first (Studio does); the shell names no app.
- **Dependencies fetched on first need (run 7C, C2).** A package too big for the installer is fetched from the registry
  when it is installed (hash-checked, kept in `<base>/downloads/apps`). ffmpeg, the NVIDIA GPU libraries and the
  assistant-integration program are listed as data in `catalogue/fetched_parts.json` (file, size, sha256, url) and
  fetched into the base the first time they are needed; see `docs/decisions/slim-installer.md` for what is built and
  what waits for hosted files.

### The app window

An app window is one window that holds one app, over the same bottom bar the main window uses. The app's own header
carries its pages (with its own Models and Settings); nothing else of the OS (Home, the Store, other apps) is mixed in,
and there is no menu and no side strip. The window title is `Hutash <short name>`, never the id.

- **The bar, in app mode**, one component with the main window's dock:
  - left: **Open Hutash**, which brings forward the ONE main window (label `main`), or makes it if there is none, on
    Home. The app window stays open.
  - right: **Hanu**, **Activity** and **Settings** (tooltip "Hutash settings"), drawn exactly as in the main window.
- **Settings** opens Hutash's settings in the main window. It and Open Hutash are the only things an app window asks of
  the main window (command `show_in_main`, event `hutash:shell-nav`; requests `home`, `settings`, `about`, the last
  being where Activity's update message leads).
- **Hanu and Activity dock inside the window**, beside the app, one at a time. The Hanu panel is the same as the main
  window's, and its context line names the app ("Helping you in Hutash <short name>"). Activity shows the same tasks,
  count and finished runs as the main window. Ctrl+Shift+H toggles Hanu; Escape closes the open panel while the focus is
  outside the app's frame.
- An app opened from a panel here gets a window of its own (an open hint reaches only the app already in this window).
- There is one window per app id; a second `--app <id>` focuses it. An app window never reveals or navigates the main
  window by itself.

### Hosted by the shell

The shell adds `hutash_hosted=1` to the address of every app frame it opens, in the main window and in an app window.
It means: the shell's bar has the system controls, so the app draws none of its own. The shared kit then leaves out the
chat icon in the app's header; Ctrl+Shift+H inside the app and `hutash:open-hanu` still reach the shell's Hanu. Without
the flag (the app run on its own, or an older Hutash) the app keeps its icon. Nothing has to be declared in the package.

