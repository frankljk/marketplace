---
name: skill-installer
description: Install agent skills from GitHub repos into the project's skills directory. Use when a user asks to install a skill from a GitHub repo path, browse available skills from a curated collection, or install a skill from another repository (including private repos).
version: "1.0.0"
license: Apache-2.0
---

# Skill Installer

Helps install skills from GitHub repositories into the project's `.agents/skills/` directory.

By default, skills come from curated collections such as https://github.com/openai/codex (Codex skills) or any user-specified GitHub repo. Users can also provide custom locations.

## Scripts

All scripts use network access. Use the helper scripts based on the task:

- `scripts/list-skills.py` — List available skills from a GitHub repo path
- `scripts/list-skills.py --format json` — JSON output
- `scripts/list-skills.py --repo <owner/repo> --path <path> [--ref <ref>]`
- `scripts/install-skill-from-github.py --repo <owner/repo> --path <path/to/skill> [<path/to/skill> ...]`
- `scripts/install-skill-from-github.py --url https://github.com/<owner>/<repo>/tree/<ref>/<path>`

## Communication

When listing skills, output approximately:
```
Skills from {repo}/{path}:
1. skill-1
2. skill-2 (already installed)
3. ...
Which ones would you like installed?
```

After installing a skill, tell the user: "Skill installed to `.agents/skills/<name>/`. It will be available in the next session."

## Behavior and Options

- Defaults to direct download for public GitHub repos.
- If download fails with auth/permission errors, falls back to git sparse checkout.
- Aborts if the destination skill directory already exists (use `--force` to overwrite).
- Installs into `.agents/skills/<skill-name>` (project root).
- Multiple `--path` values install multiple skills in one run.
- Options: `--ref <ref>` (default `main`), `--dest <path>`, `--name <name>`, `--method auto|download|git`.

## Notes

- Private GitHub repos can be accessed via existing git credentials or optional `GITHUB_TOKEN`/`GH_TOKEN`.
- Git fallback tries HTTPS first, then SSH.
- Installed annotations come from `.agents/skills/` directory listing.
- The scripts at `.agents/skills/skill-installer/scripts/` are the canonical location.
