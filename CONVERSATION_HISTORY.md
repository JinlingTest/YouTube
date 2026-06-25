# Conversation History

## Purpose

This file is a portable project conversation summary. It is meant to help Codex or another assistant continue the project on another PC without copying the local Codex app data directory.

Do not treat this as a full raw chat export. It records the decisions, constraints, and handoff facts that matter for continuing work.

## Project Identity

- Project path on the original PC: `I:\Vibe Coding\YouTube`
- GitHub repository: `https://github.com/JinlingTest/YouTube.git`
- Main branch: `main`
- Initial pushed commit: `704fcf37e696928140026b3dcee747cab013e4f4`

## Durable Instructions

The project rules are stored in `AGENTS.md`. Important working rules:

- Follow Windows safe file operation rules.
- Do not run batch, recursive, or wildcard delete commands.
- Do not modify protected system directories.
- Use local system Node.js or Python runtimes if Codex Desktop workspace dependencies are unavailable.
- Before writing code, confirm the plan first.
- Keep failed methods in project memory or handoff notes so they are not repeated.

## Product Direction

Original project direction:

- Build a workflow to extract recent YouTube comments.
- Classify comments and discover patterns.
- Visualize results in a live dashboard.
- Use YouTube Data API v3 with an API key only, not OAuth.
- Store secrets in `.env.local`.
- Produce an Excel workbook plus a web dashboard.
- Deploy the dashboard to Vercel.
- Refresh data weekly through automation.

Current folder contents are not yet a full dashboard application. The repository currently contains planning and production files for a YouTube/video workflow, especially the `01_complex_system_video` project.

## Current Video Project

Current active content folder:

```text
01_complex_system_video
```

Known direction:

- Produce a rough but complete 5-8 minute faceless video.
- Working theme: complex systems, Przewalski's horse, ecological restoration, AI agents, and full self-driving.
- Avoid pretending to be an expert in ecology, autonomous driving, or AI.
- Avoid presenting speculation as settled fact.
- Use phenomena first, then introduce theory.
- Keep each minute focused on one new concept.

Key files:

- `01_complex_system_video/README.md`
- `01_complex_system_video/scripts/01_voiceover_v0.1.md`
- `01_complex_system_video/scripts/02_recording_script_v0.1.md`
- `01_complex_system_video/storyboard/02_storyboard_v0.1.md`
- `01_complex_system_video/storyboard/03_shot_checklist_v0.1.md`
- `01_complex_system_video/notes/03_asset_plan.md`
- `01_complex_system_video/notes/04_canva_brief.md`
- `01_complex_system_video/notes/05_image_prompts.md`
- `01_complex_system_video/notes/06_plugin_workflow.md`
- `01_complex_system_video/notes/07_core_graphics_draft.html`
- `01_complex_system_video/notes/08_recording_guide.md`
- `01_complex_system_video/references/01_fact_sources.md`

## Cross-PC Workflow

Recommended way to continue on another laptop:

```powershell
git clone https://github.com/JinlingTest/YouTube.git
cd YouTube
```

Then give Codex these files first:

- `AGENTS.md`
- `PROJECT_CONTEXT.md`
- `CONVERSATION_HISTORY.md`

If future code needs API access, create a local `.env.local` manually on each PC:

```env
YOUTUBE_API_KEY=your_api_key_here
```

Never commit `.env.local`.

## Codex Session Transfer Decision

Raw Codex local conversations were not copied into the project.

Reason:

- Codex app state lives under paths like `C:\Users\Administrator\.codex`.
- That folder can contain auth state, credentials, caches, SQLite state, and machine-specific data.
- Directly copying the whole folder to another PC is risky and may not recreate the same visible chat history.

Chosen approach:

- Sync project files through Git.
- Sync portable context through `AGENTS.md`, `PROJECT_CONTEXT.md`, and this file.
- Rehydrate the conversation on the other PC by asking Codex to read those files and continue from the repository state.

## Git Publishing Notes

The project was initialized as an independent Git repository in `I:\Vibe Coding\YouTube`, not from the broader drive root.

Remote:

```text
origin https://github.com/JinlingTest/YouTube.git
```

The first push to GitHub succeeded on branch `main`.

Network note from the original PC:

- GitHub connectivity may vary depending on the local proxy state.
- If a Git command fails, first check normal `git ls-remote --heads origin`.
- Do not change global Git proxy settings unless explicitly requested.

## Next Handoff Prompt

Use this prompt on the other laptop:

```text
Please read AGENTS.md, PROJECT_CONTEXT.md, and CONVERSATION_HISTORY.md first.
Then inspect the current repository state and continue this YouTube project from the existing files.
Before writing code, confirm the plan with me.
```
