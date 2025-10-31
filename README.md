# Codex Log Viewer

A tiny Python tool that turns Codex JSONL session logs into a clean, self‑contained HTML page with a light pastel theme, Markdown rendering, collapsible sections, and a tiny inline code highlighter.

- Input: JSONL logs with events like `message`, `reasoning`, `function_call`, `function_call_output`.
- Output: One standalone HTML file with inline CSS/JS (UTF‑8, emoji safe).

## Features

- Markdown rendering for user, assistant, and reasoning text (`markdown-it-py`).
- Collapsible panels for reasoning summaries and function outputs with a toolbar to collapse/expand all.
- Fixed‑width blocks for function calls and outputs; long outputs scroll.
- Tiny client‑side highlighter for code fences in Markdown (json, python, bash/sh, diff).
- Hides encrypted reasoning content; shows only the summary text.
- Supports both legacy JSONL events and the new wrapped format where each line is `{ "timestamp": ..., "payload": { ... } }`. In the wrapped format, each block shows the event timestamp in the top‑right.
- Handles new event kinds found in wrapped logs: `user_message`, `agent_message`, `agent_reasoning`, and `token_count` (token usage). Token usage renders as a structured block and can be toggled via the toolbar filter. The Token Usage filter is OFF by default.

## Getting Started

1) Create a local environment (optional but recommended)

```bash
uv venv .venv && source .venv/bin/activate
```

2) Install dependencies

```bash
uv pip sync requirements.txt
```

3) Render a log to HTML with the packaged CLI

```bash
uv run codex_log_viewer example.jsonl -o example.html
# or stream to stdout
uv run codex_log_viewer example.jsonl > example.html
```

4) Batch convert all logs from ~/.codex/sessions

```bash
uv run codex_log_viewer --all
# optional: point to a different sessions dir
uv run codex_log_viewer --all --sessions-dir /path/to/sessions
```

Prefer a one-off run without activating a venv? Use:

```bash
uvx --from . codex_log_viewer example.jsonl -o example.html
```

5) Open the HTML in your browser

```bash
xdg-open example.html  # Linux
open example.html      # macOS
```

## Example Files

- Sample log: [example.jsonl](example.jsonl)
- Generated HTML: [example.html](https://htmlpreview.github.io/?https://github.com/dschwen/codex_log_viewer/blob/main/example.html)

## Notes

- Only reasoning and function output blocks are collapsible.
- Function outputs are shown as plain mono text (not Markdown) to avoid accidental formatting.
- The inline highlighter is intentionally minimal; it escapes HTML before injecting token spans.

## License

LGPL 2.0
