---
title: For Developers
description: Build the launcher, understand its storage and import boundaries, and find the current local API.
---

[UAC Launch Control](https://github.com/mikkelrask/uaclaunchcontrol) is an Electron desktop app. The player documentation describes the interface; this page covers the implementation and contribution workflow.

## Tech stack

- Electron main process and a sandboxed renderer, connected through a preload bridge.
- React 19, TypeScript, Tailwind CSS v4 and shared UI components.
- Wouter with **hash-based routing**, including the Install tab query parameter.
- TanStack Query for server state, React Hook Form and Zod for forms and validation.
- A local Express API, filesystem-backed JSON storage, and Vitest tests.
- electron-vite for development/builds and electron-builder for platform packages.

Use the application's `package.json` and lockfile for exact dependency versions.

## Getting Started

Use Node.js 24 to match the current build workflow, and npm:

```sh
git clone https://github.com/mikkelrask/uaclaunchcontrol.git
cd uaclaunchcontrol
npm ci
npm run dev
```

Development starts the Electron application and renderer tooling. The local API listens on `127.0.0.1:7666`; avoid running two launcher backends on the same port. Normal development uses your local launcher data, so use disposable data or the fixture smoke tools when testing destructive storage changes.

### Build and validate

```sh
npm run typecheck
npm run lint
npm test
npm run build
```

`build` includes type checking and creates the main, preload and renderer outputs under `out/`. Package commands are `npm run build:linux`, `npm run build:win` and `npm run build:mac`; platform prerequisites still apply. `npm run build:unpack` creates an unpacked build for local inspection.

Targeted UI checks are available after building:

```sh
npm run settings:smoke
npm run onboarding:smoke
npm run protocols:smoke
npm run libraries:smoke
npm run header:smoke
```

These tools use disposable profiles and fixture APIs rather than modifying the real collection. They check actual built-renderer behaviour, including settings drafts, bulk deletion, source-cleanup choices, notification/history handoffs, linked-library recovery and responsive navigation. See each script in `tools/` for screenshot output variables and its scope. The translation workflow has separate `i18n:*` scripts; do not assume an implemented locale selector is enabled in the release UI.

## Architecture

The main implementation areas are:

```text
src/
├── main/
│   ├── index.ts                     Electron lifecycle and IPC
│   └── server/
│       ├── index.ts                 Local server startup and CORS
│       ├── routes.ts                HTTP routes and request handling
│       ├── services/                Launching, downloads and remote lookups
│       └── storage/
│           ├── core.ts              Defaults, settings and path resolution
│           ├── protocols.ts         Protocol JSON persistence
│           ├── mod-catalog.ts       Catalogue, WAD and config operations
│           ├── mod-file-copy.ts     Shared managed-copy naming/collisions
│           ├── import-cleanup.ts    Verified source cleanup through the system bin
│           ├── local-libraries.ts   Scan jobs, selected additions and relinking
│           ├── library-paths.ts     Root/path validation, availability and cache
│           ├── library-enrichment.ts Registry metadata and manual-edit protection
│           └── catalog-persistence.ts Catalogue persistence/mutations
├── preload/                         Typed Electron bridge
├── renderer/src/
│   ├── App.tsx                      Hash router
│   ├── api.ts                       Local API client and Registry submission guard
│   ├── pages/                       Launch, Install, Registry and related views
│   ├── components/                  Shared UI and feature components
│   ├── hooks/                       Catalogue import/edit and other workflows
│   └── lib/install/                 Selection handoff, JSON/BAT import and matching
└── shared/                          Schemas, categories, file selection and metadata rules
```

The main process starts the local server and loads the renderer. The renderer uses HTTP for storage/game operations and the preload bridge for native integration. Settings changes invalidate affected queries; query contracts are documented alongside `src/renderer/src/lib/queryCacheContracts.ts`.

Single-letter navigation, compact search focus and Install-tab switching are handled by Header. Treat URL hash/query state and the tab-switch event together when changing that navigation.

## Storage and defaults

The metadata root is `~/.config/uac/`, with `~` resolved to the user's home directory on every platform. It is not necessarily the home of every mod, save or engine: settings can choose other managed directories, manually registered engines stay at their executable paths, and linked libraries remain external.

Default layout:

```text
~/.config/uac/
├── settings.json
├── doomVersions.json
├── modFileCatalogue.json
├── localLibraries.json             Linked roots and scan preferences
├── libraryScanCache.json           Cached file identities for library scans
├── playerData.json
├── .first-run-complete
├── mods/                          Configurable Mod configurations root
│   ├── <protocol-id>.json
│   └── files/                     Managed mod copies
├── wads/                          Configurable WAD Assets
├── saves/                         Configurable default Save files
├── ports/                         In-app engine downloads
├── data/
│   ├── images/                    Imported protocol artwork
│   └── cfgs/                      Stored templates and private protocol configs
└── logs/                          Recent per-protocol launch logs
```

Screenshots default to `~/Pictures/UAC Launch Control/screenshots`. Current defaults are defined in `storage/core.ts`; path constants are in `storage/paths.ts`. The UI's **Mod configurations** label maps to `modsDirectory`; managed file copies use its `files/` subfolder. Changing this setting is not a library import or a general data-migration operation.

Use storage APIs instead of editing JSON while the app runs. Preserve existing catalogue identities and metadata when adding migrations. Base-WAD identification is content-aware; seed hash data and fallback names are handled separately from mod catalogue metadata.

## Catalogue and protocol boundaries

### Bulk selection

`shared/mod-file-selection.ts` resolves selected catalogue IDs against one snapshot. It expands each saved flat dependency list in relative order, retains the selected file and removes duplicates by content identity. It reports missing selected IDs and dependency hashes separately. It does not copy files or save a protocol.

Both the Configuration picker and Mod Files **Create Protocol** action use this resolver. The latter hands files to Configuration for review. Keep selection stable across filters, preserve the order of selection, and avoid re-registering catalogue files when saving a protocol.

Import success notifications use the same selection boundary through `lib/install/createProtocolFromFiles.ts`. A persisted `create-protocol` notification action stores catalogue IDs, resolves current entries when used, then stages the result before navigating to Install. It can be replayed after the popup closes or the renderer restarts. A failed resolution leaves the current page and draft intact. Imports into an existing protocol use **Import and add** instead of offering a second protocol.

### Bulk deletion

Bulk deletion processes only the explicitly selected IDs. It must not expand the protocol selection resolver's dependencies into additional deletion targets. The backend deduplicates IDs, serializes the mutation and writes the catalogue once; missing IDs and each managed file's disk outcome are returned separately.

Catalogue-only removal is the default. Disk deletion is a separate explicit choice, and persisted linked-storage identity protects library originals even when their library is unavailable. A failed disk deletion can still remove the catalogue entry, so the UI reports the partial result and refreshes the catalogue/search caches. A failed request retains the selection for review and retry.

### Managed imports

Regular files and archive import paths share managed-copy logic. Preserve an available original filename, reuse matching content and append a content hash only when another file owns the destination name. Existing hash-named files are not renamed. Destination reservation and exclusive creation protect existing files during collisions and concurrent copies.

Base-WAD imports have a separate naming policy and still append their hash. Do not apply a mod-filename change to WAD storage accidentally.

### Optional source cleanup

`trashOriginalsByDefault` starts false and preselects a checkbox in import dialogs. It does not authorize backend cleanup by itself: each request must explicitly set the boolean `trashOriginal`. Per-import changes are not persisted to settings.

`storage/import-cleanup.ts` verifies the saved managed copies before calling Electron's `shell.trashItem`. It protects linked-library roots, managed files, catalogue-referenced sources and unsafe source identities. Sources changed during import or copies that cannot be verified are kept. Bin failures are returned as cleanup results without turning a successful import into a failed one; there is no permanent-delete fallback.

Archive cleanup is tied to server-recorded scan provenance and the source's identity/stat snapshot. The full scanned selection must have been imported without skipped contents or launch scripts. The renderer disables cleanup for partial extraction, and the backend independently enforces it. Importing an archive as-is follows the regular managed-copy path.

### Linked libraries

A linked entry identifies its library and relative path, with a content hash pinning the expected bytes. Availability is derived as available, offline, missing or changed; avoid serialising a stale resolved absolute path as a portable identity.

Scans preview eligible files, use cached identities where valid, and add only confirmed selections. ZIP linking requires explicit as-is consent; the scanner skips RAR/7z rather than extracting arbitrary packages. Regular archive import remains the extraction workflow. Linked libraries use explicit rescans, distinct from the WAD directory watcher.

Rescanning can enrich existing linked entries when lookup is enabled. Registry metadata provenance/manual overrides prevent subsequent enrichment from overwriting edits, including empty values. Keep Registry failures separate from valid lookup misses. Unlinking/removing linked entries must never delete source files.

### Protocol configs

`shared/protocol-config.ts` resolves the explicit config choice and deduplicates template candidates by content hash. New protocols automatically select a sole compatible template, require a choice when several match, and use shared settings when none match. Included protocol settings are selected explicitly on import. Mod load order must not decide config precedence or merge templates.

`useProtocolConfig.ts` shares a prepared working copy across test launches, external editing, saving and exporting. Existing private configs default to `keep`; changing the mod list does not reseed them. `storage/protocol-configs.ts` copies current settings or a template, or creates an empty fresh config. Working filenames derive from the protocol title and use collision-safe numeric suffixes. Automatic save-folder suggestions use a separate reservation mechanism in `storage/protocol-names.ts`; manually entered save paths remain explicit choices.

Protocol records carry `protocolConfig` for the active working file and `configHistory` for replaced private configs. Replacements create a new working file rather than overwriting the old one. The editor can restore the previous file and save that selection. Family-labelled configs must match the selected source-port family. Launch requires the active file to exist and rejects an additional `-config` in base-game or protocol arguments.

`storage/config-drafts.ts` tracks newly created draft assets and serializes preparation, reference saves and cleanup. Releasing a draft or recovering drafts after restart removes only tracked, unreferenced files. Saved protocols, config history, catalogue templates and active game sessions protect referenced files. `services/configSessions.ts` tracks actual `-config` arguments, including Test sessions, and persists PID markers for games that outlive the launcher. Snapshot export must wait for the config to be idle and fail if its active file cannot be read.

## Local HTTP API

The API supports the desktop app; it is not a stable public or hosted API. Use [the current routes](https://github.com/mikkelrask/uaclaunchcontrol/blob/main/src/main/server/routes.ts), shared types and renderer client for exact payloads. The groups below are an orientation, not an exhaustive generated contract.

### Protocols and base games

- `GET/POST /api/protocols`, `GET/PUT/DELETE /api/protocols/:id`
- `POST /api/protocols/test-launch`, `POST /api/protocols/:id/launch`
- `POST /api/protocols/:id/playtime`
- `GET/PUT /api/versions`, `GET /api/versions/:slug`, `PUT /api/versions/:id`
- `POST /api/wads/import`

### Catalogue and archive import

- `GET/POST /api/mod-files/catalog`, `PUT/DELETE /api/mod-files/catalog/:id`
- `POST /api/mod-files/catalog/bulk-delete` with `fileIds` and an optional `deleteFile` boolean, default false
- `POST /api/mod-files/hash`, `GET /api/mod-files/catalog/search`
- `POST /api/mod-files/selection` with `fileIds` for ordered bulk resolution
- `POST /api/mod-files/archive-scan`, `POST /api/mod-files/archive-import`

The archive endpoints handle supported compressed formats through one workflow; legacy separate unzip/unrar endpoints are not the current interface.

Catalogue additions accept the optional boolean `trashOriginal`; their `AddModFileResult` can include `sourceCleanup`. Archive-import requests with an explicit `trashOriginal` field return `{ files, sourceCleanup? }`; callers omitting it retain the legacy file-array response. Cleanup outcomes are `trashed`, `kept` or `failed`, with a reason where applicable. Keep this request option out of persisted file metadata.

### Linked libraries

- `GET /api/local-libraries`
- `POST /api/local-libraries/scans` to start a preview
- `GET/DELETE /api/local-libraries/scans/:id` to poll/cancel it
- `POST /api/local-libraries/scans/:id/import` to confirm selected relative paths
- `PUT /api/local-libraries/:id` to relink a root
- `DELETE /api/local-libraries/:id` to unlink registrations

### Settings, downloads and profile

- `GET/PUT /api/settings`, `GET /api/settings/default-paths`
- `GET /api/settings/scan-ports`
- `GET /api/ports/releases`, `POST /api/ports/download`
- `GET /api/freedoom/manifest`, `POST /api/freedoom/download`
- `GET /api/first-run`, `POST /api/first-run/dismiss`, `POST /api/first-run/reenable`
- `GET/PUT /api/player-data`, with stats/achievement routes below that group

### Configs, artwork and search

Config operations under `/api/configs` include:

- `POST /api/configs/prepare` to create a private working copy from the selected starting point
- `POST /api/configs/snapshot` to read and hash an idle active config for export
- `POST /api/configs/drafts/release` to release a form's tracked config draft
- Existing blank/copy-for-protocol, hash/upload and read/write-by-key operations

Artwork uses upload/import/content routes under `/api/screenshots`, and stored images are served under `/images/:fileName`.

Search routes include `/api/search/registry` and `/api/search/idgames`, with idgames download/import operations. Native file selection is also exposed through `/api/dialog/open`. Preserve literal-route precedence when adding routes near parameterised handlers.

## Registry integration

Player-facing behaviour is documented in [UAC Registry](/reference/uac-registry/). Registry URLs are centralised in `src/shared/registry-config.ts`; the API host is an implementation detail, separate from the browse frontend.

File metadata lookup uses the content hash (`GET /mod/:hash`). Contributions use `POST /mod/pending`, with suggested name, URL, optional version/category/sidecar metadata and serialised hash-to-offset load order. Contributions carry `X-UAC-UUID`, a persistent random installation identifier. The shared `api.submitToPending` boundary reads saved settings immediately before sending and requires both enabled lookup and a UUID. Keep this consent guard shared across imports and catalogue edits.

Linked enrichment has its own setting gate and provenance handling; it does not submit the linked file contents. Explicit browsing/search is separate from automatic metadata integration.

The embedded Registry frontend hands protocol JSON to the app through a `uac-install` message. `registryInstall.ts` validates the origin and payload before routing it through the same review flow used for a dropped export. Keep the receiver's expected origin tied to the configured frontend URL.

## Protocol interchange

Exports are readable JSON with a `.uac-protocol` extension, `format: "uac-modpack"` and document version `"1.3"`. `lib/install/protocolDocument.ts` validates the document; supported 1.x documents can arrive through either `.uac-protocol` or legacy `.json` files and Registry handoffs. The document version is separate from the desktop app's release version.

The Install header's **Import Protocol…** button opens a native single-file picker filtered to `.uac-protocol` and `.json`. `useJsonDrop.ts` reads the selected file through `api.readFile` and shares document parsing, application and error reporting with protocol drag-and-drop. A successful picker import switches to Configuration for review; cancellation or failure keeps the current tab. Creating the protocol remains a separate action. Batch-file imports use drag-and-drop.

The ordered `files` array carries content hashes/URLs; order is its array position, not catalogue dependency metadata. `lib/protocolExport.ts` snapshots the active private working file into `configs`, keyed by its current content hash, and references it from `game.protocolConfig`. It includes source-port family/version and local artwork, but omits starter templates, config history, shared engine settings, save directories, binaries, IWADs, engines and linked roots. An unreadable or busy active config fails export instead of producing an incomplete setup.

`applyModpackImport.ts` imports the included config as a template and explicitly selects it for a new private working copy. A referenced config without embedded contents fails import. Legacy per-file config references still become template candidates. Engine matching prefers an enabled exact family/version match; a fallback sets a review notice. The player can change the config choice under Advanced before creating the protocol.

`useExportModpack.ts`, `lib/protocolExport.ts`, `applyModpackImport.ts`, `useJsonDrop.ts` and their tests define this behaviour. Keep missing entries interleaved with matched files in the exported order. A hash-pinned missing file must not be satisfied by a same-named different version. The BAT parser reads recognised launch information rather than executing the script.

## Contribution conventions

Use the existing TypeScript schemas and component patterns. Prettier uses single quotes, no semicolons, a 100-character print width and no trailing commas. Format the files you touch and run the relevant checks. Avoid duplicating import, copy or dependency-resolution logic across entry points.

Add regression coverage at the boundary that exhibits a bug: storage tests for copying/relinking, shared resolver tests for ordering, submission tests for consent, and fixture UI checks for workflows or responsive behaviour. Respect query invalidation contracts when mutating saved state.

The [build workflow](https://github.com/mikkelrask/uaclaunchcontrol/blob/main/.github/workflows/build.yml) tests/builds on Linux, Windows and macOS and creates a **draft** GitHub release for release tags. Version promotion scripts can commit, tag and push; do not run them just to refresh documentation.
