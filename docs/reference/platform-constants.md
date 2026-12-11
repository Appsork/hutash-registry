# Platform constants

The OS keeps no list of apps, but it does keep numbers and names that belong to the platform: ports, file locations,
security rules and resource limits. Each is listed here with its reason, so a reader can tell a platform constant from
a hidden app rule (docs/PRINCIPLES.md, P6).

`tests/architecture/test_platform_constants_are_listed.py` scans the runtime code for the OS and engine ports, for
`hutashd.json`, for `taskkill`, and for named limits (`MAX_*`, `*_WAIT`, `*_TIMEOUT`, `*_LIMIT`), and fails when a file
holds one that is not on a row below. Adding a constant means adding a row with the reason.

Other platform constants the audit lists and the scan cannot see by name (AUDIT-HARDCODING.md, class C):

- C2: `HUTASH_REGISTRY_REPO = "hutash-registry"` (the one public catalogue).
- C5: `api/services/trigger_output.py` never overwrites a file, numbers a collision `(2)`, and refuses a path separator or `..` in a name (security: a run may only create new files beside its source).
- C6: the permission vocabulary in `api/services/app_permissions.py`, `permission_grants.py`, `permission_needs.py`.
- C9: the `--open-with <app> <trigger> <file>` argument contract in `src-tauri/src/open_with.rs`.
- C10: `src/lib/appDisplayName.ts` removes a leading "Hutash " from names (vendor branding, not an app).
- C11: the settings keys `llm_model` and `default_model.<capability>`.
- C12: Hanu, the OS assistant, uses the chat capability.
- 7B-1: the app window contract in `src-tauri/src/app_window.rs`: the `--app <id>` argument, the window label `app-<id>`, the page `index.html?app=<id>`, and the id rule `[a-z0-9][a-z0-9-]{0,63}`.
- 7B-2: per-app Windows identity in `src-tauri/src/app_identity.rs`: `com.appsork.hutash.<id>` (the shell's own is `com.appsork.hutash-os`), the Start menu entry `Hutash <Name>.lnk` in the per-user Programs folder, and the list of shortcuts this program wrote (`start_menu_entries.json`); only those are ever removed.
- 7B-3: the installer stamp: `install-stamp.txt` beside the program, the file-name pattern `Hutash-<Word>-Setup*.exe`, the data map `catalogue/stamp_words.json`, and the settings key `first_app` (`api/services/first_app.py`).
- 7B-4: the `hutash` command on the user PATH (`api/services/cli_command.py`): the shim `hutash.cmd` in `%LOCALAPPDATA%\Hutash\bin`, the per-user PATH only (never the machine's), nothing else touched.
- 7B-5: the close button's settings keys `app:keep_running_in_background` (on by default) and `app:close_notice_shown`, read by `src-tauri/src/lib.rs`; quit order in `src-tauri/src/quit.rs`.
- 7B-6: the OS database `appstore.db` lives at `<Hutash base>/os/appstore.db` (`api/services/database.py`); the old `~/.hutash-os/appstore.db` is read once for the copy and kept.
- 7B-7: the shell's one progress store for model installs (`src/lib/progressStore.ts`), fed by the shell's single engine stream and read by the Activity panel and every model card; the broadcast message `hutash:model-progress`.

| File | Names | Why it is a platform constant |
|---|---|---|
| `api/main.py` | `47990`, `8780` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `api/routers/hanu.py` | `MAX_CALL_ROUNDS`, `MAX_CHOICES`, `MAX_FEATURE_CHOICES`, `MAX_HISTORY`, `MAX_RESULT_CHARS` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `api/routers/triggers.py` | `MAX_TEXT` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `api/services/app_door.py` | `QUICK_TIMEOUT`, `READY_WAIT`, `RUN_TIMEOUT`, `START_WAIT` | How long the OS waits for an app to start, get ready, answer, or finish a run (C8, owner decision V3). |
| `api/services/engine_client.py` | `47990` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `api/services/engine_client.py` | `ENGINE_INFER_TIMEOUT_SECONDS`, `ENGINE_INSTALL_TIMEOUT_SECONDS`, `ENGINE_PING_TIMEOUT_SECONDS`, `ENGINE_PRUNE_TIMEOUT_SECONDS`, `ENGINE_STARTSTOP_TIMEOUT_SECONDS`, `ENGINE_TIMEOUT_SECONDS` | A time limit so a stuck call cannot hang the OS (resource limit). |
| `api/services/engine_client.py` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `api/services/hanu_conversations.py` | `MAX_CHATS`, `MAX_CHOICES`, `MAX_LINES`, `MAX_TEXT` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `api/services/trigger_output.py` | `MAX_TRIES` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `api/services/trigger_run.py` | `MAX_RESULT`, `MAX_RUNS`, `MAX_TEXT` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_engine_client/client.py` | `DEFAULT_LIST_TIMEOUT_SECONDS` | A time limit so a stuck call cannot hang the OS (resource limit). |
| `packages/hutash_engine_client/client.py` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `packages/hutash_vertical_ui/src/client.ts` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `packages/hutash_vertical_ui/src/errorText.ts` | `MAX_SUMMARY` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_vertical_ui/src/openHint.ts` | `MAX_ID`, `MAX_PREFILL` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_vertical_ui/src/shellBridge.ts` | `SHELL_ACK_TIMEOUT_MS`, `SHELL_RESULT_TIMEOUT_MS` | A time limit so a stuck call cannot hang the OS (resource limit). |
| `packages/hutash_vertical_ui/src/widgets/hanu.tsx` | `HANU_HISTORY_LIMIT` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_vertical_ui/src/widgets/modelChooser.tsx` | `CHOOSER_CARD_LIMIT` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_workflow/authgate.py` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `packages/hutash_workflow/loader.py` | `MAX_WORKFLOW_NESTING_DEPTH` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_workflow/package_validate.py` | `MAX_TEXT_BYTES` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_workflow/permission_needs.py` | `MAX_NEEDS`, `MAX_PURPOSE` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_workflow/runner.py` | `47990` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `packages/hutash_workflow/runner.py` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `packages/hutash_workflow/server/config.py` | `47990` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `packages/hutash_workflow/server/config.py` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `packages/hutash_workflow/server/folder_run.py` | `MAX_FILES` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_workflow/server/routers/hanu.py` | `HISTORY_MESSAGE_LIMIT`, `MAX_OFFERED_OPERATIONS` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_workflow/server/services/os_backend.py` | `8780` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `packages/hutash_workflow/server/services/os_backend.py` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `packages/hutash_workflow/server/services/project_manager.py` | `MAX_TEXT_BYTES` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_workflow/steps/capability_step.py` | `CONNECT_TIMEOUT_SECONDS`, `DEFAULT_TIMEOUT_SECONDS`, `MANIFEST_TIMEOUT_SECONDS` | A time limit so a stuck call cannot hang the OS (resource limit). |
| `packages/hutash_workflow/task_format.py` | `MAX_DESCRIPTION`, `MAX_TASKS`, `MAX_TITLE` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `packages/hutash_workflow/trigger_format.py` | `MAX_CONCURRENCY`, `MAX_LABEL`, `MAX_NAME`, `MAX_PRESETS` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `src-tauri/src/commands/identity.rs` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `src-tauri/src/hotkeys.rs` | `8780` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `src-tauri/src/lib.rs` | `47990`, `8780` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `src-tauri/src/lib.rs` | `SIDECAR_STARTUP_TIMEOUT` | A time limit so a stuck call cannot hang the OS (resource limit). |
| `src-tauri/src/lib.rs` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `src-tauri/src/lib.rs` | `taskkill` | Clean-up of the OS's own orphaned processes only (C3); never a system process. |
| `src-tauri/src/open_with.rs` | `8780` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `src/api/schemas.ts` | `47990`, `8780` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `src/components/Activity/ActivityPanel.tsx` | `MAX_RECENT` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `src/components/AppView/AppView.tsx` | `47990` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `src/components/AppView/AppView.tsx` | `MAX_FAILURES` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `src/components/BackendGate/BackendGate.tsx` | `8780` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `src/components/Onboarding/steps/StorageStep.tsx` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `src/components/Settings/EnginePanel.tsx` | `DEFAULT_MAX_LOADED_MODELS`, `MIN_MAX_RAM_GB` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `src/lib/appFrameBridge.ts` | `CONTEXT_TIMEOUT_MS`, `SAVE_TIMEOUT_MS` | A time limit so a stuck call cannot hang the OS (resource limit). |
| `src/lib/backends.ts` | `47990`, `8780` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `src/lib/errors.ts` | `47990` | Fixed platform address (C1): the engine and the OS backend; every app's own port comes from the engine's pool. |
| `src/lib/finishedRuns.ts` | `MAX_FINISHED` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `src/lib/onboarding.ts` | `hutashd.json` | The engine's config and token file (C3, C4): the one place the session token and engine settings live. |
| `src/lib/openHint.ts` | `MAX_ID`, `MAX_PREFILL` | A size or count limit so one run, message or file cannot exhaust memory or the screen (C7, resource limit). |
| `src/lib/updater.ts` | `taskkill` | Clean-up of the OS's own orphaned processes only (C3); never a system process. |
| `src-tauri/src/tray.rs` | `MAX_LINE` | A size limit so one tray menu line cannot run off the screen (resource limit). |
| `src-tauri/src/indicator.rs` | `MAX_ROWS` | How many runs the floating indicator draws at once; the rest are summed in one line so it never covers the screen (resource limit). |
| `src/components/Indicator/IndicatorPill.tsx` | `MAX_ROWS` | The same limit on the drawing side; it must equal the shell's (resource limit). |
| `src-tauri/src/hotkeys.rs` | `RUN_WAIT` | How long the shell waits for a hotkey run before giving up on showing its popup (resource limit; the run itself is unaffected). |
| `packages/hutash_workflow/fit.py` | `RAW_TOTAL_RESERVE_GB` (0.25) | Platform constant: the slice of a RAW VRAM total that never reaches an application. Used only when a caller passes a raw total; every real path uses Bhoomi's `vram_usable_mb` (457 MB reserve), so there is one reserve (run 6A S1). |
| `packages/hutash_workflow/fit.py` | `MEASURED_MARGIN` (1.1), `COMPUTED_FACTOR` (1.5), `COMPUTED_EXTRA_GB` (0.5) | The margins of the colour rule (run DECL, part 2). Green needs a MEASURED memory floor x 1.1 to fit in video memory, or, with none, the weights x 1.5 + 0.5 GB. Red is only ever certain (weights bigger than video memory plus RAM, or the install bigger than free disk space); everything else is yellow. |
| `packages/hutash_workflow/capability_catalogue.py` | `GENERIC_ICON`, `GENERIC_COLOR` | What a capability with no `ui` looks like (a plain rounded box, neutral grey); every other look is catalogue data (run 6A S1b). |
| `packages/hutash_workflow/server/fit_ops.py` | `/api/fit` | The OS backend route the `model_fit` operation asks; the backend address itself is the 8780 platform address above. |
| `packages/hutash_workflow/server/model_ops.py` | `/api/store/models` | The OS backend route the `model_list` operation asks (the same list the Models screen shows); Hanu builds its fact sheet from this action (run 6C, H1). |
| `packages/hutash_workflow/server/quick_actions_ops.py` | `/api/triggers` | The OS backend route the `quick_actions_list` operation asks (the rows the Quick actions page shows); Hanu's fact sheet reads this action, and `hutash quick-actions list` and the MCP tool call it through the operations door (run 7A, H). |
| `packages/hutash_workflow/server/capability_ops.py` | `/api/capability-records`, `/api/capability-records/run` | The OS backend routes the `capability_list` and `capability_run` operations ask (the capability records every door reads); `hutash capabilities`, the MCP tool and Hanu call them through the operations door (run 10B). |
| `packages/hutash_vertical_ui/src/models/incompatibleReasons.json` | reason words | The short words on a model card's red badge, keyed by the fit rule's `reason_code`; data, one line per reason, `Not for this system` for any other (run 7A, F6). |
| `src-tauri/src/notify.rs` | `HUTASH_TOAST_ID`, `HUTASH_TOAST_TITLE`, `HUTASH_TOAST_BODY` | Environment variable names that carry a development build's toast identity and text to its short PowerShell command, so no text is ever inside the script; installed builds use the notification plugin (run 7A, F5). |
| `src-tauri/src/selection.rs` | `SELECT_SOME_TEXT` | The one sentence shown when a shortcut finds nothing selected: "Select some text first" (run 7A, F4). |
| `api/routers/settings.py` | `hutashd.json` | The engine's config file: the OS writes `telemetry_enabled` there whenever the OS telemetry setting changes, so the engine and the OS never disagree (run 6A S4). |
| `src/lib/appFrameBridge.ts` | `hutash:theme` | Frame message name: the shell tells every hosted app the theme the window wears; the same family as `hutash:open-hanu` and `hutash:toast` (run 6A S4). |
| `src/lib/appFrameBridge.ts` | `hutash:open-models` | Frame message name: an embedded app asks the shell for the Models screen, with an optional `capability` id to filter by; only a frame the shell mounted is believed (fix after run 6A F4). |
| `src/lib/appFrameBridge.ts` | `hutash:toast` | Frame message name: an embedded app posts `{text, kind: info/done/failed}` and the shell shows it through its one toast component (`AppStartToast`); only a frame the shell mounted is believed. Studio under the OS posts its in-page errors and notification pop-ups this way; its bell list stays its own (run 6C, D2). |
| `src/lib/appFrameBridge.ts` | `MAX_TOAST_TEXT` | A size limit: longest notice text the shell shows (200 characters); the app cuts to the same number (run 6C, D2). |
| `packages/hutash_workflow/host_format.py` | `8780` | The OS backend address a hosted app asks for shared settings (`host.os_api`), the platform address above; shown in the docstring's example block (run 6A S4). |
| `packages/hutash_workflow/host_format.py` | `MAX_LABEL` | A size limit so a host: block label stays one short plain word in a navigation row (run 6C, N1). |
| `packages/hutash_workflow/shortcut_rules.json` | `shortcut_rules.json` | The one rules file for recorded shortcuts, read by Python and TypeScript, which refuses combinations that would break typing (AltGr, Shift+letter, Windows-reserved, editing keys, Super) and avoids a few more (run 6C, C5). |
| `src/lib/runs.ts` | `hutash:open-quick-actions` | Window event name: the shell asks to open Settings on Quick actions after the Explorer entry "Customize..." (run 6C, C2). |
| `api/services/trigger_batch.py` | `WINDOW_SECONDS` | A timing window: how long the first click of a selection waits for the rest before the batch starts (run 6C, C4). Explorer starts the entries within a fraction of a second; 1.5 s covers a slow disk. |
| `api/services/trigger_state.py` | `MAX_CUSTOM_PRESETS`, `MAX_MENU_PER_TYPE` | A size limit on presets a person saves per action, and the count of right-click entries per file type above which Settings warns (run 6C, Q2; the warning never refuses). |
| `api/services/app_fetch.py` | `SLIM_LIMIT_BYTES` | A size limit: a package bigger than 5 MB is not embedded in the installer catalogue (the build step keeps only its manifest) and is fetched from the registry, hash-checked, into the base when installed; `scripts/slim-catalogue.py` holds the same number and a test keeps them equal (run 7C, C2b). |
| `src/lib/progressStore.ts` | `SETTLED_GRACE_MS`, `STALL_MS` | The guard times: a finished install or removal the model list never confirmed is dropped after 15 s. A RUNNING install that sends nothing for 5 minutes is marked stalled (calm words, bar kept, Retry and Cancel; any new frame clears it). A QUEUED install has no timer and never errors, however long it waits; only the engine's own error frame makes an error (run 7D, M2; replaces the 7C `NO_CHANGE_MS`). Inside an app frame the kit uses `FINISHING_GRACE_MS` (15 s) the same way. |
| `packages/hutash_vertical_ui/src/widgets/media.tsx` | `DRAFT_DEBOUNCE_MS` | How long typing may rest before the open subtitle box is taken into the transcript (500 ms; run 8C, F1). |
| `packages/hutash_vertical_ui/src/contexts/flush.ts` | `KEEPALIVE_LIMIT_BYTES` | A size limit: the largest write sent in a request that outlives the page (browsers allow 64 KiB); above it a stand-alone app's close makes the browser ask first (run 8C, F1). |
| `src-tauri/src/quit.rs` | `PAGES_SAVE_GRACE` | A timing window: how long Quit waits, after telling the pages, before it stops the apps they save into (1 s; run 8C, F1). |
| `packages/hutash_workflow/server/services/export_folder.py` | `MAX_TEXT_BYTES` | The project writer's own size limit, used again for a text export into the chosen Output Folder so both refuse the same size (run 8C, F3). |
| `api/services/trigger_state.py` | `MAX_FAVOURITES` | "Ask each time" puts the favourites in the right-click menu, so the list is held to five to stay readable. |
| `src/components/QuickActions/choice.ts` | `MAX_FAVOURITES` | The same five, so the page stops offering to add before the backend would refuse. |
| `packages/hutash_workflow/steps/chunked.py` | `DEFAULT_MAX_CHARS` | A size limit: how much text a speech model is asked to speak at once (1200 characters, a few paragraphs); a longer text is spoken in pieces and joined (run 9D). |
| `packages/hutash_workflow/trigger_format.py` | `MAX_VISIBLE_OPTIONS` | A size limit: how many options an action shows before the rest go under More options (3, so the details panel stays readable at a glance); a manifest that shows more is refused (run 9F).
