# Repository Guidelines

## Project Structure & Module Organization
- `render_jsonl.py` contains the CLI entry point and renderer helpers grouped by payload type.
- `example.jsonl` / `example.html` act as regression fixtures; regenerate the HTML and inspect the diff before committing.
- `blinky_lights.html` is a lightweight visual check for animation tweaks.
- `requirements.txt` pins `markdown-it-py`; add optional tooling here when it becomes part of the workflow.

## Build, Test, and Development Commands
- `uv venv .venv && source .venv/bin/activate` – create the repo's preferred `uv` environment; skip `python -m venv`.
- `uv pip sync requirements.txt` – install the pinned runtime deps.
- `uv run codex_log_viewer example.jsonl -o example.html` – render the sample log and review diffs.
- `uv run codex_log_viewer --all` – batch convert logs from `~/.codex/sessions` for smoke tests.

## Coding Style & Naming Conventions
- Follow idiomatic Python 3.10+ with 4-space indents and descriptive snake_case names (`render_plan_update`, `sanitize_html`).
- Preserve the existing function layout: helpers first, renderers grouped by event, HTML template strings kept inline for readability.
- Prefer `MarkdownIt` when available and guard optional imports with try/except as in the current module.
- If adopting a formatter, document the exact command (e.g., `ruff format`) before enforcing it in CI.

## Testing Guidelines
- No automated suite yet; validate by regenerating `example.html` and opening it locally, then spot-checking reasoning blocks, collapsible panels, and token usage toggles.
- Add ad-hoc fixtures to `example.jsonl` for new event kinds; keep payloads minimal and redact sensitive data.
- When fixing regressions, capture before/after screenshots or diffs in the pull request for reviewer context.

## Commit & Pull Request Guidelines
- Use Conventional Commits (e.g., `feat: token filter`, `fix: sanitize_html`) so the history stays machine-parseable and intent is obvious.
- Commit early and often; keep changesets reviewable and push incremental PRs rather than batching unrelated work.
- Each PR should summarize the user-facing effect, link related issues, and note manual verification steps (`uv run codex_log_viewer example.jsonl -o example.html`).
- Include screenshots for UI-affecting tweaks; attach HTML diffs or describe visual changes explicitly if screenshots are impractical.

## Security & Data Handling
- Assume logs may contain sensitive content; strip or obfuscate personal data before checking fixtures into the repo.
- `sanitize_html` neutralizes script tags—maintain this invariant when adjusting Markdown rendering or introducing new HTML paths.
- Avoid introducing external CDNs; keep assets inline to preserve the single-file output guarantee.
