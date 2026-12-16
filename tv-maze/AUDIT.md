# Audit: TVmaze API

Date: 2026-11-19 · Scope: the `tv-maze/` folder and the repository's Git state · Assistant: Claude Code (Anthropic)

## How the audit was run
I audited this project with Claude Code, following the checklist of the course audit prompt (publication audit for a public GitHub repository). The audit on 2026-11-19 was run from the repository root; the checks were repeated for this folder on 2026-12-16 (see the last section). The checks were read-only, did not print secret values and did not execute project code. I then reviewed the findings, decided which needed action, fixed them and checked again.

## What was checked
- Secrets and credentials: pattern search in all tracked files and in the full Git history. This project needs no API key.
- Sensitive and generated files: `.env`, `profile.json`, `__pycache__`, `.venv` and `.vscode` (tracked or ignored, checked with `git check-ignore`).
- `.gitignore` rules, `requirements.txt` and setup instructions.
- README against the required sections: purpose, data collection, persistence, user interaction, setup, learning, limitations and assistance.

## Before (first audit)
| # | Finding | Type | Action needed? |
|---|---|---|---|
| 1 | No secrets or credentials in tracked files or Git history. The project uses a public API without a key. | Confirmed (no issue) | No |
| 2 | A local `tv-maze/__pycache__/` folder exists but is ignored and not tracked. | Confirmed (no issue) | No |
| 3 | The README told the reader that "the project's `.vscode/settings.json` already points to `.venv`", but `.vscode/` is ignored, so the file is not in the repository and the instruction would not work after cloning. | Confirmed issue | **Yes** |
| 4 | The README lacked the required sections *Purpose*, *Data collection*, *Data persistence*, *User interaction*, *Learning* and *Limitations and assistance*. | Confirmed issue | **Yes** |
| 5 | No screenshot in the README. | Not applicable | No. The instructor said a screenshot is optional when it is not needed to explain a project; the live demo link and the README explain this one. |

## Fixes made
- Finding 3: removed the sentence about the ignored settings file. The remaining instruction (select the `.venv` interpreter) works without it.
- Finding 4: added all missing sections. *Data persistence* is marked "Not applicable" with the reason (the app reads the live API and stores nothing except a short in-memory cache). Added the AI assistance disclosure.
- Finding 5: no action, screenshots are optional here.

## After (repeat audit)
No secrets, no tracked caches or environments, and `.gitignore` rules work for all checked paths. The README now contains all required sections and no longer references a file that is not in the repository.

## Remaining limitations
- The audit assistant did not run the code, so the setup instructions were checked by reading, not by a fresh install.
- The behaviour depends on the public TVmaze API, which I do not control and which was not audited.
- A pattern search cannot prove that no secret exists.

## Re-check before submission (2026-12-16)
Checked for the `tv-maze/` folder: tracked files and Git status, key patterns in tracked files and in the folder's Git history, whether `.env`, `profile.json` or `secrets.toml` were ever tracked, email addresses in tracked files, `.gitignore` rules and the README sections.

- **Confirmed issue:** `.streamlit/secrets.toml`, the file in which Streamlit stores local secrets, was only ignored in the repository root: the existing rule `.streamlit/secrets.toml` did not match inside project folders. No such file had ever been committed, so nothing was exposed.
- **Action needed:** yes. I changed the rule in the root `.gitignore` to `**/.streamlit/secrets.toml`, which matches in every folder.
- **Checked again:** `git check-ignore` confirms that `tv-maze/.streamlit/secrets.toml` is now ignored. No other issues were found by these checks.
- **Later change:** after a peer review, the setup instructions in `tv-maze/README.md` were extended to macOS/Linux. Documentation only, no new files, secrets or dependencies.
