# Creating a vertical application

A "vertical" (Hutash Subs, Hutash Podcast, Hutash Dub) is an installable
Hutash app built entirely from YAML on top of two shared packages this
repo owns: `packages/hutash_workflow` (the backend factory and workflow
runner) and `packages/hutash_vertical_ui` (the widget catalogue and
`tokens.css`). This is the architecture already recorded in
`docs/architecture.md` §III.8 ("Vertical Architecture") and
`docs/VERTICAL-PACKAGING.md` ("How a vertical becomes an installed
app") — this guide does not restate either, it walks the same ground
from the perspective of someone writing a NEW vertical's files for the
first time. If anything here disagrees with those two, they are right.

**A standard vertical contains no Python.** hutash-podcast and hutash-dub
have no `api/` and no `cli_entry.py`: the framework reads `manifest.yaml`
and `vertical.yaml` and builds the backend and the command line itself
(`create_app(root=...)`, `run_cli(root=...)`), and staging writes the entry
files into the package. Everything a user sees — pages, widgets, forms, the
Models marketplace, Settings — comes from three kinds of YAML:

| File | Says |
|---|---|
| `manifest.yaml` | identity, and which engine capabilities the app needs |
| `application/vertical.yaml` | every page, widget and setting |
| `application/workflows/*.yaml` | what the app can actually RUN |

**The whole file set**, exactly as `docs/reference/template-app/` has it (copy
that folder; its `README.md` has the numbered steps):

| File | Author writes? |
|---|---|
| `manifest.yaml` | yes |
| `application/vertical.yaml` | yes |
| `application/workflows/*.yaml` | yes |
| `requirements.txt` | copy, pinned versions |
| `application/config.yaml` | copy (`entrypoint: api/main.py`, `port: 0`) |
| `application/packages.yaml` | copy (`requirements: requirements.txt`) |
| `resources/icon.svg` | replace the picture |
| `conftest.py`, `pytest.ini`, `.gitignore` | copy |
| `tests/test_vertical_contract.py` | copy; add checks of your own |

Never written by hand: `api/main.py`, `api/_bootstrap.py`, `api/__init__.py`
(written into the package at stage time) and `cli_entry.py` (the CLI entry,
used in development; not yet packaged). A repo that grows its own `api/` has
left the framework; `tests/test_vertical_contract.py` in each vertical
fails on it.

## Before you start

1. **Check the widget catalogue first.** Read
   `packages/hutash_vertical_ui/REGISTRY.md` in this repo before writing
   any custom UI. Every input, every layout, every control your vertical
   needs almost certainly already exists as a widget you compose in YAML —
   the three shipped verticals write no React beyond a single
   `<VerticalApp />` call.
2. **You will import the shared packages, never copy them.** Set
   `HUTASH_OS_PATH` to this repo's checkout (a sibling `hutash-os-files/
   hutash-os` layout is found automatically in development — see
   `api/_bootstrap.py` in any shipped vertical for the exact resolution
   order). A vertical that vendors its own copy of `hutash_workflow` or
   `hutash_vertical_ui` has forked the framework, and the fork is invisible
   until the two behave differently in front of a user.
3. **This repo does not run your vertical.** hutash-os is the shell that
   launches and embeds it; the vertical is its own repo with its own
   `application/`, `resources/` and tests (no `api/`, no frontend source).
   Packaging it into an installable `.hutash` (the two-part
   declaration/payload split, `scripts/stage-verticals.ps1`, the engine
   install call) is `docs/VERTICAL-PACKAGING.md`'s subject, not this one's.

## 1. `manifest.yaml` — identity and requirements

At the vertical's repo root:

```yaml
id: hutash-hello              # stable, lowercase-hyphenated — the engine's key for this app
name: Hutash Hello (Beta)     # shown in the Store
version: 1.0.0
type: application
description: A minimal example vertical.
author: Hutash
license: MIT

# Engine capabilities this app needs at least one INSTALLED model for.
# setup_guard (mounted automatically by VerticalApp) reads this list and
# will not open the app until each is satisfied — never extend this list
# from vertical.yaml, only refine how it is PRESENTED there.
capabilities_needed:
  - stt

ui:
  display_name: Hutash Hello
  icon: resources/icon.svg
  category: Video Tools
```

`requires:` says what the app needs from the shell. It is generated, never
typed: run `python scripts/validate_package.py <your folder> --requires` and
paste the block under `capabilities_needed:`.

```yaml
requires:
  kit: 1          # the shared screens' API number (packages/hutash_vertical_ui/kit.json)
  widgets: [action_button, dropdown, file_upload]   # the widgets your vertical.yaml uses
```

An app with no `requires:` still installs (every package published before the
field existed has none); `validate` just warns. A `widgets` list that differs
from what your `vertical.yaml` uses is a warning too.

`capabilities_needed` is the single source of truth for what the
first-launch gate requires. A capability id here has to be one the engine
actually classifies models under (`stt`, `translate`, `tts`, `improve`,
…) — an invented one gates the app on something no model will ever
satisfy.

**What a capability is called on screen** ("Transcription", "turn speech into text", and
whether its models are named by language) comes from the capability catalogue
(`hutash_workflow/capabilities.json`), which `GET /vertical` serves to the screens as
`capability_labels`. You write nothing for it. A capability the catalogue does not
list is shown by its id; to name one, add it to the catalogue, not to your app. The
same catalogue holds the standard names the validator checks and the words
`hutash_dev_plan_app` listens for.

## 2. `application/vertical.yaml` — the whole frontend

This file IS the UI. `hutash_vertical_ui` reads it and renders navigation,
every page's layout, and every widget on it.

```yaml
app:
  title: Hutash Hello (Beta)
  description: Say hello, the smallest possible vertical

# Extra project subfolders beyond the framework default ([media, exports]).
# Only declare ones your OWN workflows write into.
project:
  subfolders: [media, exports]

pages:
  - id: home
    label: Home
    default: true
    layout: single
    widgets:
      - type: section_header
        position: main
        props:
          title: Say hello to your media
      - type: file_upload
        position: main
        bind: media_file
        props:
          label: Drop audio or video here
          accept: [audio/*, video/*]
      - type: action_button
        position: main
        props:
          label: Say Hello
          action: run_workflow
          requires: [media_file]
          workflow: say-hello
```

Two rules that matter for a first vertical:

- **`bind:` names a WORKFLOW INPUT**, not a React prop. A widget that
  binds `media_file` and a workflow that declares an input named
  `media_file` are the whole connection — there is no separate mapping
  layer to keep in sync.
- **`models_page` and `settings_page` are generated for you** by
  `withGeneratedPages` unless you declare your own pages under those
  ids — both opening inside the app's frame, over the page underneath, so
  opening Settings can never unmount whatever the user was doing. You do not
  need to add them.
- **The left sidebar is drawn for you** on every page, from your pages that
  are not `hidden`, with Settings at the foot. Add a `sidebar` widget to any
  page only to declare extra items (such as `action: save`) or icons.
- **The Models page has a "Show all models" switch**, off by default, that
  also lists the capabilities your app does not declare. It changes what the
  user can SEE and install, not what your app uses: your app runs only the
  models its `capabilities_needed` and Settings name. To drop the switch set
  `show_all: false` on your own `models_page` widget; to have no Models (or
  Settings) page at all put `generated_pages: {models: false}` (or
  `settings: false`) in `vertical.yaml`.

**Locking a feature to named models (optional).** By default your app may use any installed model that offers a
capability. To restrict one capability to specific model packages, add a `models:` block to `vertical.yaml`:

```yaml
models:
  transcribe:                      # a capability listed in capabilities_needed
    lock: [whisper-large-v3]       # only these model packages may serve it
```

With a lock, the Models page lists only the locked models, a run uses only a locked model that is installed (a
different pick in Settings is ignored; a model a `model:` rule routed to outside the lock is an error), and the
first-launch gate says which locked model is missing and sends the person to the Models page. `hutash package check`
reports `models.invalid` for a malformed block and `models.capability-unknown` for a lock on a capability the app does
not declare. Where a model comes from: every "install a model" link in Hutash opens the Models page (the Models button in the dock) filtered to the
capability; there is no raw Hugging Face or CivitAI browsing.

**The UI rule (one component library).** Every screen is drawn from the shared component library and from nothing
else. The OS screens (Home, Store, Settings, the side panels) are written in the shell's code; an app's screens are
widgets configured by `vertical.yaml`. Both use the same cards, tabs, selects that show their current value, buttons,
model cards and progress bars (`hutash_vertical_ui`, listed in `REGISTRY.md`). A screen never hand-draws a control:
a yes/no is a `toggle`, one of two or three is radio cards, one of four or more is a labelled select, an action is an
`action_button`. The Store and the Settings pages are checked by a test that fails on a native select or an unstyled
button.

**One models screen, three scopes.** Studio's Marketplace is the design for models everywhere, written once as
`ModelsView` in the kit. Its scopes decide only what it is handed: `all` is Hutash OS's Models page (every curated
model, with a labelled capability filter), `app` is your app's Models page (only the capabilities your manifest
declares, and only the models a `models:` lock allows), and `studio` is Studio's own page (run 6). You do not write it;
`models_page` is generated for you.

**Which model a run uses.** In this order: the model your `models:` lock allows, then the model the user picked inside
your app (the generated `<capability>_model` setting) if they changed it, then the default the user chose in Hutash OS
Models > Defaults, then Automatic (the first installed model for the capability). The OS default is read by
the shared runner; your app keeps no copy of it. Chat keeps its own setting.

**Hutash OS Settings, in order:** General, Hardware, Engine, Storage, Hanu, Keys and permissions,
Quick actions, Developer (while Developer Mode is on), About. Settings that every app would need (keys, permissions)
live there and nowhere else, and default models on Models > Defaults; an app's own settings are small and live inside
the app.

**Model pickers are generated.** The Settings page gets one model picker per
capability in `capabilities_needed`, keyed `<capability>_model` (`stt_model`,
`translate_model`, `llm_model`), labelled and described for you. You do not
write them. Your own `settings:` block merges over them by key: a picker you
declare is used exactly as you wrote it (it replaces the generated one whole),
and `validate` warns, never errors, if you repeat the generated one word for
word. Add a `settings:` block for what is yours (an output format, a folder),
or to give a picker your own wording:

```yaml
settings:
  stt_model:
    type: model_selector
    capability: stt
    label: Transcription Model
    description: Leave on Automatic to use the best installed model
```

## 3. `application/workflows/*.yaml` — what the app can run

One file per workflow. This is what `action_button` above runs, what the
generated CLI exposes, and what an MCP tool call and Hanu's own action
button both execute — all three surfaces are generated from the same
file, so adding an input here adds it to all three in one change.

```yaml
id: say-hello
name: Say Hello
version: 1.0

inputs:
  media_file:
    type: file
    accept: [audio/*, video/*]
    label: Drop audio or video here
    required: true

steps:
  - id: transcribe
    name: Transcribe
    type: capability
    capability: stt
    model: ${settings.stt_model}
    params:
      file: ${inputs.media_file}

outputs:
  text:
    type: subtitle_editor
    source: ${transcribe.output}
    formats: [srt, txt]
    label: Transcript
```

`${...}` resolves against `inputs.*` (what the page's widgets bound),
`settings.*` (this vertical's own persisted settings), and a previous
step's own id (`${transcribe.output}`). A step's `type` names a handler
`hutash_workflow`'s runner already has (`capability`, `file_read`,
`formatter`, …) — see a shipped vertical's `application/workflows/` for
the fuller vocabulary once yours needs more than one step.

**Choosing a model by language (or voice).** A capability step may give `model:` as a rule
instead of a name, and the framework picks the installed model that offers the value:

```yaml
    model:
      capability: translate
      by: ${inputs.target_lang}
      prefer: ${settings.translate_model}   # optional: a model chosen in Settings wins
```

A value no installed model offers is an error naming it. `hutash-translate` (a sibling repo of
this one, created from this template) is the worked example: three workflows, one identical rule,
no Python. See `application-format.md` for every field of the rule.

## 3b. What the shell needs from you (run 5D)

The shell knows no app by name, so anything it must know about yours is declared:

- **Quick actions** (`quick_actions:` in the manifest; the old key `triggers:` still works for one release and warns)
  declare their `input` (the workflow input that receives the file or text) and their `output` (`use`, `type`, `name`;
  `{preset}` is allowed in the name). Nothing is guessed from input names or from what the result looks like. Any app may
  declare any number of them. Add `presettable` and `presets` to offer ready-made versions ("Translate subtitles ·
  Tamil"), `offer_at_install: true` to be offered on the first-run screen, and `concurrency` (1 to 4) for batches. The
  user sees one Hutash submenu in Explorer; selecting several files and clicking once runs them as one batch with one
  summary. Shortcuts are checked by the shell's rules file; you do not code any of that.
- **`dock: {label, order}`**, **`ui.frame_query`** and **`ui.ready_path`** in `manifest.yaml` are the only way an app
  gets a dock button, a frame query or a ready probe.
- **`cli_name`** (optional) is your word on the command line; the default is the id without `hutash-`.
- **`python_exception: "<reason>"`** is how a vertical that really needs its own Python says so.
- Right-click and hotkey runs are background work: no window opens, a small pill shows progress, a Windows
  notification announces a finished right-click run when Hutash is not in front, and a hotkey run ends in a popup
  at the mouse (Copy, Replace, Open in your app). You do nothing for any of it.
- **Captions.** Caption styles, platforms and the caption overlay are a documented kit widget pack
  (see REGISTRY.md), not part of your app. Use them if you make captions; ignore them if you do not.
- **Switches.** An on/off setting is always the kit's shared switch; never draw a checkbox for one.
- **One overlay frame (run 5E).** The pill, hotkey popup, notices and notifications are drawn by the shell with one
  frame: Hutash mark, your logo, and `<your display name> · <what it is doing>`. You do not draw any overlay; you give
  your `name` (never rely on the id showing) and a logo. A new overlay in the shell must use `OverlayFrame`, a guard test
  fails otherwise.
- **Old installs.** If your declaration fails the current package rules the shell says "<App> was installed before this
  version of Hutash. Reinstall it to use this." and runs nothing. Run `package_check` before you ship.

The full field list is in `application-format.md`; the rules these follow are in `PRINCIPLES.md`.

## 4. The Python side — none

There is nothing to write. `create_app(root=<repo>)` reads `manifest.yaml`
(id, name, version) and `application/vertical.yaml` (the `settings:` block
becomes the starting settings) and builds the whole backend: projects,
workflow execution with SSE progress, settings, the marketplace, Hanu, auth
and static hosting. `run_cli(root=<repo>)` does the same for the command
line, and `hutash_workflow/entry_files/` holds the four tiny files
(`api/__init__.py`, `api/_bootstrap.py`, `api/main.py`, `cli_entry.py`)
that staging copies in when a vertical has none. Identity lives in the
manifest only, so a version bump is one edit.

A vertical that needs backend logic the shared factory does not cover
(hutash-subs' ffmpeg burn-in, its caption-style catalogue) is the
documented exception: it keeps its own `api/` with `spec.py`, and passes
its own routers to `create_app(spec=SPEC, custom_routers=[...])`. Passing
any explicit identity argument keeps the old path, so such a vertical is
unaffected. The guard in `tests/test_vertical_contract.py` allow-lists
exactly the files a vertical may carry.

## 5. Running it

```bash
PYTHONPATH=<hutash-os>/packages HUTASH_OS_PATH=<hutash-os>   python -m hutash_workflow.server.vertical --port 8400
```

Run from the vertical's repo root. `8100`/`8200`/`8300` are the port numbers
the three shipped verticals use for a standalone run, kept in
`scripts/verticals.json`; a new vertical is discovered by
`scripts/stage-verticals.ps1` with no edit anywhere and gets a free port from
8400. See `docs/VERTICAL-PACKAGING.md`'s "Ports" section for why the number
in `application/config.yaml` is a template anchor, not a fixed port, once the
app is installed through the engine.

## 6. Testing

Follow `docs/reference/testing.md` in this repo for the conventions
(colocated vitest files, pytest layout, tagging). A vertical's own test
suite is independent of hutash-os's, but the shared-package contracts it
depends on (widget behaviour, the workflow runner) are covered by THIS
repo's `packages/hutash_vertical_ui` and `packages/hutash_workflow`
tests — a bug in either is a bug for every vertical at once, so it is
fixed once, here.

## What is an operation

An **operation** is one named thing a user can do, with typed inputs, a risk flag and, when it takes
time, progress. There are two kinds, and an app author never writes the glue for either:

- **A workflow** (`application/workflows/*.yaml`). Declare it once; the form, the command line
  (`<app> <workflow-id> --flag ...`) and the MCP tool (`GET /api/v1/mcp/tools`) are generated from it.
- **A platform operation**, declared once in `hutash_workflow/server/operations.py`: `list_projects`,
  `open_project`, `save_project_file`, `read_settings`, `write_settings`, `list_models`,
  `list_model_packs`, `install_model`, `remove_model`, and the package commands in "From nothing to
  running, with commands" below. Every vertical built on `create_app` gets them
  with nothing to configure. Each has a JSON-schema input (`additionalProperties: false`, unknown or
  mistyped arguments are refused before anything runs) and a `risk` of `read` (changes nothing; MCP
  `readOnlyHint: true`) or `write` (changes data).

The same call reaches an operation from three doors: `POST /api/v1/mcp/tools/<name>`, the CLI
subcommand (`save-project-file --project-id ... --path ... --content ...`, JSON on stdout), and the
HTTP route the UI uses. They share the service call, so there is one answer to what an action does.

**Adding one.** Write the handler as `async (arguments) -> dict`, call
`register(Operation(name, description, handler, properties, required, risk, progress))`, and add a test
beside `tests/packages/test_operations.py`. A workflow keeps its name if the two ever clash.

**The guard.** `tests/packages/test_widget_routes_are_operations.py` fails when a shared widget starts
calling a route that is neither an operation nor on its written allowlist (each entry carries a reason;
entries marked "known gap" are routes that should become operations). A new button therefore forces the
decision in review.

**Hanu and operations.** Hanu (the assistant) keeps its one-line shape: the model ends its answer with
`ACTION: <workflow id>` or `ACTION: op:<name> {json arguments}`, and the UI turns the line into a button.
The server trusts the line only when the name is registered AND offered AND the arguments pass the
operation's own schema; anything else is dropped silently. Pressing an operation button calls
`POST /api/v1/mcp/tools/<name>` with `{arguments, via: "hanu", confirmed}` and shows the result in the
chat. There is no tool-call loop.

- **What is offered.** The five read operations by default. `hanu_operations: [name, ...]` in
  `vertical.yaml` replaces that list (`[]` offers none). At most 8 are listed, so the prompt cannot
  grow without limit.
- **Writes need a second click.** A write operation (`install_model`, `remove_model`,
  `save_project_file`, `write_settings`) is offered only when the author lists it. Its button first
  says in words what will change; Confirm sends `confirmed: true`. The server enforces it: a write with
  `via: "hanu"` and no `confirmed: true` is answered 409 and changes nothing. Scripts and MCP clients
  that do not say `via: "hanu"` are not asked.

**One Hanu (run 4).** There is exactly one Hanu: the shell's docked panel. An app has no chat of its own and
contributes two things, never UI:

- **Actions.** What `GET /api/v1/hanu/operations` returns (the operations of `hanu_operations`, else the read
  ones; a `hanu_never` operation is never listed). The panel reads it through the app's own door, runs a chosen one
  with `via: "hanu"` and `confirmed: true` only after the user's click, and shows the app's own refusal sentence.
- **A context snapshot.** The kit answers the shell's `hutash-os:context-request` message with
  `{page, project, unsaved}` (short strings and a flag; no file paths, nothing the user typed). The panel shows
  it in its chip and sends it with each question as data, never as an instruction.

Embedded in the shell (a tab, or the app's own window), the app's Hanu page and Ctrl+Shift+H post
`hutash:open-hanu` to the window that hosts the app, which shows the one panel beside it; the app opens no chat of its
own. A shell that says it hosts the app (`hutash_hosted=1`, see the application format) has the Hanu button in its own
bar, so the kit draws no chat icon in the app's header; without that word the header icon stays. Outside the shell
(served on its own in a browser) the kit still shows its docked panel. The
panel keeps one conversation per context (Home, an app, an app's open project), the last 10 each, with New chat
and an Earlier chats list. Without a language model it still answers "what can you do / which features" from the
apps' tasks and says in one sentence where to install a model for anything else. Three modes (ask every time,
auto for safe actions, chat only) are enforced on the server, and granting or revoking a permission is refused
in every mode.

**Model packs.** `list_model_packs` groups models by a card field (for example `languages`), taken from
its `tag` argument or from the `group_by` prop of the `models_page` widget in `vertical.yaml`.

**Export as a workflow.** `export_controls` accepts `workflow:` (renders a chosen caption style) and
`plain_workflow:` (the plain burn-in). Named, the export runs that workflow and keeps its `video`
output in the project; not named, the app's own route runs as before. The `ffmpeg` step supports it with
`burn_subtitles_ass` (`preset: quality|speed`), `burn_subtitles` (SRT or VTT with a `force_style`),
`get_dimensions`, and progress events for a listener. Subs ships `render-styled.yaml` and
`render-plain.yaml` and offers them as a preview: `workflow_when_setting: new_export_preview` makes the workflow export depend on a boolean setting ("New export (preview)", off by default, read fresh on every export; anything but `true` keeps the route).

## From nothing to running, with commands

A package author, or an assistant working for one, can go from an empty folder to a running app without
opening a window. Each step is an operation, so it is a CLI command, an MCP tool and (if the author allows
it) something Hanu can offer, all from one declaration in `hutash_workflow/server/package_ops.py`.

| Step | MCP tool | CLI | Risk |
|---|---|---|---|
| Create a package from the template | `package_new {path, id, name?}` | `package-new --path P --id ID` | write |
| Check it with the strict validator | `package_check {path, strict?}` | `package-check --path P` | read |
| See what is installed and what is here | `package_list {folder?}` | `package-list` | read |
| Install it (folder or registry id) | `package_install {source}` | `package-install --source S` | write |
| Remove it | `package_remove {id, type?}` | `package-remove --id ID` | write |
| Run one of its workflows | `package_run {package, workflow, inputs?}` | `run PACKAGE WORKFLOW --input key=value` | write |
| Run a workflow once per file in a folder | `package_run_folder {package, workflow, folder, accepts?, output_folder?}` | `run-folder PACKAGE WORKFLOW --folder PATH` | write |
| Read a generated reference of an installed app (tasks, triggers, folders, workflows with inputs, operations, commands) | `app_reference {id}` | `hutash app info ID` | read |
| See the folders apps asked for and the answers | `permissions_list {app_id?}` | `permissions-list` | read |
| Approve a folder for an app's need (the user only) | `permissions_grant {app_id, need_id, path}` | `permissions-grant --app-id A --need-id N --path P` | write |
| Take it back (the user only) | `permissions_revoke {app_id, need_id}` | `permissions-revoke --app-id A --need-id N` | write |

The real command line is `hutash package ...` and `hutash permissions list`, part of the `hutash` program that
ships with Hutash OS. Each is the operation of the same name behind the OS backend (`POST
/api/operations/<name>`), so Hutash OS must be running, and they do exactly what the table above says:

```bash
hutash package new     --path ~/apps/talk-notes --id talk-notes --name "Talk Notes"
hutash package check   --path ~/apps/talk-notes
hutash package install --source ~/apps/talk-notes
hutash package run     --package ~/apps/talk-notes --workflow transcribe --input file=talk.wav --input source_lang=en
hutash package list
hutash permissions list
```

Flags are the operation's argument names (`--path`, `--id`, `--source`, `--package`, `--workflow`, `--folder`,
`--accepts`, `--output-folder`, `--app-id`); `--input KEY=VALUE` repeats for the inputs of a run; `--json`
(or a pipe) prints the answer as JSON, a terminal gets a short table. Approving a folder is not a command
there: it is yours to do in Settings, App permissions. See the `hutash` CLI reference in the engine docs.

For developers working inside this repository the Python form still works and does the same thing without
the OS backend being needed for everything but install and remove:

```bash
cd <hutash-os>/packages
python -m hutash_workflow package-new   --path ~/apps/talk-notes --id talk-notes --name "Talk Notes"
python -m hutash_workflow package-check --path ~/apps/talk-notes
python -m hutash_workflow run ~/apps/talk-notes transcribe --input file=talk.wav --input source_lang=en
```

(`package-*` commands are the operation subcommands a vertical's own command line also has; run from
inside a vertical folder, or through its `cli_entry.py`. `run` works from anywhere.)

- **`package_new`** copies `docs/reference/template-app`, sets the id and display name, and refuses a
  folder that exists and is not empty. The id is lowercase letters, digits and hyphens; a path with `..`
  is refused.
- **`package_check`** is the validator `scripts/validate_package.py` and `stage-verticals.ps1` run, in
  strict mode by default. It returns `errors` and `warnings` as lists of `{code, file, path, message, hint}`
  and changes nothing. Author-side folders (`tests/`, caches, `.git`) are left out, because an install never
  carries them either.
- **`package_install`** checks a folder first and refuses it if there are errors, then applies the same gates
  the Store applies (`requires.kit`, widget ids, `min_os_version`), then asks the OS backend to install it
  through its Developer Mode route (`POST /api/dev/packages/app`, which stages the folder for the engine).
  A bare word is a registry id and goes to the Store route, which applies the gates itself. A folder must be
  written with a path (a slash, or a leading dot) so it cannot be mistaken for an id. The OS backend must be
  running (`HUTASH_OS_BACKEND_URL`, default `http://127.0.0.1:8780`); if not, the answer is one sentence saying
  so.
- **`package_run`** uses the existing runner with the package's own workflows, its declared settings and the
  models installed on this machine, exactly as `<app> <workflow-id>` does for a vertical. Inputs given as
  strings are converted to each input's declared type; a file input takes a path.
- **Developer Mode.** Installing or removing a LOCAL FOLDER goes through the OS backend's `/api/dev/*` routes, which now answer 403 in one sentence while Developer Mode is off, and apply the same install gate as the Store (`409`). A registry id uses the Store route and needs no Developer Mode.
- **Folders.** A package that asks for folders (`permissions.folders`, see the application format) gets its needs recorded as pending when it is installed; `permissions_grant` is how a folder is approved from the command line, and the shell's consent screen is how a person does it in the app. Hanu is refused both grant and revoke, even when confirmed.
- **Hanu.** None of the package operations is in Hanu's default list. An author who wants Hanu to offer one
  lists it in `hanu_operations`; a write operation then needs the user's second click and the server's
  `confirmed` flag, as every write does.
- **What to check by eye** is in `PACKAGE-CMDS-LOG.md` at the workspace root.

## A minimal working skeleton

`docs/reference/template-app/` (a transcription app) and
`examples/hello-vertical/` (the smallest one) are both complete,
runnable verticals in the layout above, each with a `README.md` of exact
steps: copy, rename in `manifest.yaml`, edit the two YAML kinds, run the
tests, stage, validate. `tests/packages/test_template_is_runnable.py`
does exactly that to a copy named `hello-translate` on every test run, so
the template cannot rot.
