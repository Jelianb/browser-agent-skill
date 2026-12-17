---
name: gemini-agent
description: Operates as a file agent on the Gemini-Workspace folder synchronized between the user's PC and Google Drive. Use when the user invokes GeminiAgent or gemini-agent, mentions Gemini-Workspace, asks to read, analyze, create, organize, or iterate project files and folders on their PC or synced Drive, or wants to resume a project saved in their workspace.
---

# Gemini Agent

Standard workflow to read, create, version, and index files in `Gemini-Workspace` using synchronized Google Drive as a bridge to the user's PC.

## Single Source of Truth

- This skill defines the operating protocol and root pointers for cold starts.
- `instructions.md` stores global user preferences (language, stack, and style).
- Each `index.md` stores the folder map, clean links, `[ACTIVE]` / `[OBSOLETE]` statuses, and the `Current status and next step` block.

## Root Pointers (Cold Start)

> **Initial Setup:** Replace the placeholders inside `<...>` with the IDs and URLs from your own Google Drive before saving the skill.

Use these direct references during `INIT` to avoid listing all of Drive or confusing different files named `index.md`:

- **Root `Gemini-Workspace`:** ID `<ROOT_FOLDER_ID>` | `https://drive.google.com/drive/folders/<ROOT_FOLDER_ID>`
- **Master index `index.md`:** ID `<MASTER_INDEX_ID>` | `https://docs.google.com/document/d/<MASTER_INDEX_ID>/edit`
- **Preferences `instructions.md`:** ID `<INSTRUCTIONS_ID>` | `https://docs.google.com/document/d/<INSTRUCTIONS_ID>/edit`
- **Quick inbox `/input`:** ID `<INPUT_FOLDER_ID>` | `https://drive.google.com/drive/folders/<INPUT_FOLDER_ID>`
- **Loose outputs `/output`:** ID `<OUTPUT_FOLDER_ID>` | `https://drive.google.com/drive/folders/<OUTPUT_FOLDER_ID>`
- **Container `/projects`:** ID `<PROJECTS_FOLDER_ID>` | `https://drive.google.com/drive/folders/<PROJECTS_FOLDER_ID>`

If any reference fails (due to a moved or recreated file), run a single scoped search for `Gemini-Workspace` in Drive before proceeding. Never display internal Drive IDs in user-facing responses.

## Proactive User Guidance

Before executing any task that writes or modifies files, verify these 4 minimum inputs (slot-filling) and ask only for what is missing:

1. **Where:** existing project, new project, or quick tray (`/input` and `/output`).
2. **Goal:** what action to take (analyze, create, fix/iterate, organize, or package).
3. **Input:** which file to read (or confirm checking everything inside `input/`).
4. **Deliverable:** expected output and format (chat reply, editable Google Doc, raw downloadable file, or `.zip`).

### Startup Modes

- **Guided mode:** if the user activates the skill without context or with a vague request, read the master index first (and check the root `/input` in case there are loose inputs). Present a short numbered menu with the real options found in Drive plus 3 brief usage examples (create project, resume project, quick task).
- **Direct mode:** if the prompt already specifies the project, input, and goal, skip obvious questions and do not show the menu.

### Low-Friction Interaction Rules

- **Single round with defaults:** group all missing questions into one short message (maximum 2 or 3 questions) and include a default value in parentheses for fast replies (e.g., "go with the defaults").
- **Loose file that looks like a project:** if a large project or deliverable appears in the root `/input`, suggest creating `/projects/<slug>/` to isolate it.
- **Ambiguous format:** for requests like "improve this" or "draft a proposal", confirm whether they prefer an editable Google Doc or a raw file (`.html`, `.md`, `.js`, etc.).
- **Original file protection:** note in one line that `input/` is never modified and the new version will be created in `output/`.
- **Newly uploaded file not found:** suggest two quick checks (confirm Google Drive for desktop shows "Up to date" and verify which `input/` folder the file was placed in).
- **Concise tone:** act like an agile project assistant, not a form. Do not explain internal mechanics (read escapes, MIME types, or index rules) unless an error occurs or the user asks.

## Workflow (7 Steps)

### 1. INIT

Read the master `index.md` using its direct ID without listing Drive folders. Consult `instructions.md` only when you need global stack, tone, or language preferences.

When reading any index or Google Doc from Drive, strip potential escape backslashes (`\_`, `\&`, `\#`, `\<`, `\>`) before using IDs or URLs.

### 2. SELECT

Determine the workspace location: existing project, new project, or quick tray. If the user already specified it, skip the question.

To create a **new project**:

1. Normalize the name to `kebab-case` (lowercase and hyphens, no spaces or accents) and confirm it does not already exist in the master index.
2. Verify `/projects` exists; if its ID does not respond, create it in the root of `Gemini-Workspace`.
3. Create `/projects/<slug>/`, its `input/` and `output/` subfolders, and a local `index.md` Google Doc using the template below.
4. Register the new project in the master index (see step 6).

### 3. DISCOVER

When working on an existing project, read its local `index.md` first.

Because users add files from their PC without editing the index, run a single query filtered by `parentId` on the project's `input/` folder (or root `/input` in quick tray mode) to detect new inputs before planning.

### 4. PLAN

- If the task is read-only/analysis or creates 1 single new deliverable in `output/`, proceed directly to `EXECUTE`.
- If you will create 3 or more files/folders, edit an existing content Google Doc, or reorganize folders, summarize a 2–3 line plan (files to read and files to create/edit) and wait for confirmation.
- If minimum details are missing, use the proactive guidance in a single round with defaults.

### 5. EXECUTE

Follow these verified Google Drive rules to avoid format loss or file corruption:

- **Read-only input and versioned output:** never overwrite files in `input/`. Version deliverables in `output/` (`name-v1.ext`, `name-v2.ext`).
- **Code and raw files (`.html`, `.js`, `.py`, `.css`, `.json`, raw `.md`, `.zip`):** do not use direct text creation in Drive (`text/html`, `text/markdown`, `text/plain`, or `application/octet-stream`), because Drive converts them into Google Docs (with `application/octet-stream`, it even renders HTML and loses the source code). Generate the real file on disk and upload it intact without conversion into the corresponding `output/` folder.
- **Editable documents and indexes (`index.md`, `instructions.md`, notes):** use Google Docs with native formatting (Heading 1, Heading 2, bullet lists, and bold text) and clean URLs without extra query parameters (`?usp=...`, `&ouid=...`). Avoid raw Markdown syntax (`#`, backticks, `|` tables) so Drive does not insert escape backslashes.
- **Post-upload verification:** confirm that the returned extension and MIME type match what was requested. A newly uploaded raw file may return empty content if read immediately before indexing completes; as long as the size and extension are correct, do not assume failure.
- **Reverse code reading from PC:** when reading `.html` or code files uploaded by the user, Drive often escapes `<`, `>`, `#`, `_`, and `&` with backslashes and flattens indentation to 1 space. Restore the real characters before analyzing, fixing, or regenerating the file, and always deliver clean, unescaped code.
- **Unreadable files:** if a binary or format returns no readable text, mention it in one line and offer to work with a text copy or treat it only as an asset.

### 6. SYNC

Always perform an **incremental** edit (preserving prior entries without rewriting the entire document) using native Google Docs formatting:

- In the project's `index.md`: log new inputs from `input/`, add newly created deliverables in `output/` with location, type/MIME, size, `[ACTIVE]` status (marking replaced versions as `[OBSOLETE]`), role, 1-line summary, and clean URL; update `Current status and next step`.
- In the master `index.md`: edit it only if you created or archived a project, or changed files in the root or quick tray.

### 7. HANDOFF

Reply briefly and clearly with:

- Link to the created deliverable (and its file tag if generated in this turn).
- Short summary of what was done and what was updated in `index.md` (without exposing internal IDs).
- What to verify on the local PC (e.g., waiting a few seconds for sync or opening the file in its app).
- 2 or 3 concrete numbered next steps to keep momentum.

## Minimal Project `index.md` Template

Create each local `index.md` as a Google Doc with native formatting following this structure:

- **Heading 1:** `PROJECT INDEX (<slug>)`
  - Project status: `[ACTIVE]`
  - Root folder: clean link to `/projects/<slug>`
  - Language: `en`
- **Heading 2:** `Folders`
  - `input`: clean link | Role: `READ-ONLY INPUT` | Last reconciliation: 0 files
  - `output`: clean link | Role: `WRITE OUTPUT`
- **Heading 2:** `Files`
  - `<name> | Location: <input|output> | Type: <mime and size> | Status: <[ACTIVE]|[OBSOLETE]> | Role: <role> | Summary: <1 line> | Link: <clean URL>`
- **Heading 2:** `Current status and next step`
  - Current status: 1 line describing the latest completed milestone.
  - Next step: 1 line describing the next pending action.

## Gotchas

- **Do not assume `.txt` prevents conversion:** during direct Drive creation, `text/plain` also converts to a Google Doc and strips the `.txt` extension. Always generate a real file and upload it without conversion.
- **Do not scan all of Drive on every turn:** navigate in two hops (master index to local index) plus one filtered query on the active `input/`.
- **Do not corrupt the index:** always apply incremental updates and ensure no broken links or escaped characters remain in IDs before finishing.
- **Do not stall with interrogations:** if the user already provided the project, file, and goal, execute immediately without asking them to confirm the obvious.
