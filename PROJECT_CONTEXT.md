# Project Context

## Current Status

This project is currently a lightweight YouTube planning and production workspace, not yet a full software dashboard project.

Current root path on this PC:

```text
I:\Vibe Coding\YouTube
```

Important files:

- `AGENTS.md`: project rules and constraints.
- `VIDEO_IDEAS.md`: topic backlog.
- `01_complex_system_video/README.md`: current video project overview.
- `01_complex_system_video/scripts/`: voiceover and recording scripts.
- `01_complex_system_video/storyboard/`: storyboard and shot checklist.
- `01_complex_system_video/notes/`: asset plan, Canva brief, image prompts, workflow notes, graphics draft, recording guide.
- `01_complex_system_video/references/`: fact sources and source notes.

## Durable Project Rules

- Use YouTube Data API v3 with an API key only; do not use OAuth unless the project direction changes.
- Keep credentials in `.env.local`.
- Never commit `.env.local` or API keys.
- Target outputs for the future analytics workflow are an Excel workbook plus a web dashboard.
- Deploy the dashboard to Vercel when the dashboard exists.
- Plan before coding.
- Preserve failed approaches in project memory or handoff notes so they are not repeated.

## Working On Another PC

Use Git for project files:

```powershell
git clone <private-repository-url>
cd YouTube
```

Create local secrets manually on each PC when needed:

```env
YOUTUBE_API_KEY=your_api_key_here
```

Do not copy `node_modules`, build output, cache folders, or local export videos through Git.

## Codex Session Handoff

Do not directly copy the whole `C:\Users\Administrator\.codex` folder to another PC. It can contain auth state, credentials, local caches, and machine-specific databases.

To continue in Codex on another PC:

1. Open the cloned project folder.
2. Provide Codex with `AGENTS.md` and this `PROJECT_CONTEXT.md`.
3. Ask Codex to continue from the current file state.

Known earlier related Codex sessions on this PC:

- `019e9655-b2b1-7880-8cfd-fd88de37160e`: saved the project `AGENTS.md`.
- `019e9658-3d1d-7672-a74c-872cbab060b8`: discussed YouTube competition and service/product direction.

## Next Practical Steps

1. Create a private remote repository.
2. Push this project to that repository.
3. Clone it on the other laptop.
4. Continue editing the video project or begin the dashboard implementation after confirming a coding plan.
