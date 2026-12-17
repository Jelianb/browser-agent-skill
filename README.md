# Gemini Agent (Drive ↔ PC Bridge)

A skill that lets **Gemini in the browser** operate as an organized file agent over a local folder synced with **Google Drive**—without paid desktop clients or local MCP servers.

## How It Works

Instead of granting direct access to your hard drive, **Google Drive for desktop** acts as a two-way bridge over an isolated folder (`Gemini-Workspace`). The skill teaches Gemini to:

1. Cold-start by reading a master index (`index.md`) instead of scanning your entire Drive.
2. Isolate every project inside its own folder with `input/` (read-only), `output/` (versioned), and its own `index.md`.
3. Generate and upload raw code files (`.html`, `.css`, `.js`, `.py`, `.json`, `.md`, `.zip`) without Drive converting them into Google Docs.
4. Update indexes incrementally so projects can be resumed in any new chat.

## Folder Structure

```text
Gemini-Workspace/
├── index.md             # Google Doc: master index for the AI
├── instructions.md      # Google Doc: global preferences (language, stack, style)
├── input/               # Quick inbox (loose inputs without a project)
├── output/              # Loose outputs
└── projects/
    └── <your-project>/
        ├── index.md     # Google Doc: local project index
        ├── input/       # Project-specific inputs (read-only)
        └── output/      # Generated versions and deliverables
