# Agent instructions

This repo follows the studio External AI Playbook and skills in `chrishacia/studio-deploy`:

- Playbook: https://github.com/chrishacia/studio-deploy/blob/release/0.1.0/docs/EXTERNAL-AI-PLAYBOOK.md
- Skills: studio-git, studio-release, studio-deploy, studio-new-project, studio-secrets, studio-run-report, studio-3d-pipeline, studio-cast
  (https://github.com/chrishacia/studio-deploy/tree/release/0.1.0/agent-skills)

Keep this file and `CLAUDE.md` identical. Do not invent rules; if something is unclear, list it under Questions for Chris.

## Art, 3D and cast

Load `studio-3d-pipeline` for any 2.5D or 3D work. Load `studio-cast` whenever a character appears. Use `chrishacia/cast-assets` first for the locked base, sheets, bio, rig, models and approved role assets.

## This repo

- **Role:** File and Folder compression in the browser. Create a zip file without an archive program. Short story compressing stuff on my computer through apps and command line keeps failing for some reason. I had a need to compress some files decided to make something for myself.
- **Release branch:** `release/agents-2026-12-05`.
- **Local run:** `pnpm run dev` (package.json).
- **Deploy target:** No standalone deploy target.

<!-- Keep any existing repo-specific rules below this line. -->
