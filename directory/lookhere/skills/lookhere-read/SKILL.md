---
name: lookhere-read
description: Read a LookHere recording (a .lookhere.html or old .exhibit.html file, a recording folder or id) that someone sends, find the failing step, the first error and the failed request, then find the cause in the code and fix it when asked. Use when the user says "fix this bug from this LookHere file", "what goes wrong in this recording", "look at this repro", or attaches a .lookhere.html file.
---

# Read a LookHere recording

A `.lookhere.html` file is a bug repro: video, numbered steps (marks) with expected / actual, annotations, voiceover text, console, network and user actions.
Read the data first, then look at frames. Do not guess from the title alone.

Explicit user instructions win over this skill. Without a clear "fix it", diagnose only: no code changes.

## Tools

For a cloud recording or a share link, use the remote `lookhere` MCP server. For a local file or folder, use the CLI. Both take `src` = a `.lookhere.html` file, a recording folder or an id.

| Need | MCP tool | CLI |
|---|---|---|
| Overview, first errors, marks | `read_summary` | `lookhere read summary <src> --json` |
| Steps with expected / actual | `read_marks` | `lookhere read marks <src> --json` |
| Errors in the console | `read_console` | `lookhere read console <src> --level error,warn --json` |
| Failed requests | `read_network` | `lookhere read network <src> --status 4xx,5xx --json` |
| Request and response bodies | `read_network` | `lookhere read network <src> --bodies --json` |
| What the user did | `read_actions` | `lookhere read actions <src> --json` |
| What the recorder pointed at | `read_annotations` | `lookhere read annotations <src> --json` |
| See the screen | `read_frames` | `lookhere read frames <src> --overview` or `--at <ms>` |

CLI not found and no MCP server: ask the user to open the file in a browser and use "Copy for agent" > "Copy data for agent", then paste the result.

## Flow

1. `read_summary`: title, intro (the claim), URL, duration, counts, first errors, marks.
2. `read_marks`: find the mark with `expected` and `actual`. That is the failing step. Note its time.
3. Near that time: `read_network` (4xx / 5xx, and 2xx with an error in the body) and `read_console` (errors, uncaught exceptions). Note the first one, not the last one.
4. `read_frames --at <ms>` at the failing step to see what the user saw. Check the annotations: they point at the bug.
5. Connect the evidence to code: search the repo for the failing endpoint path, the error message, or the UI text in the frame. Find the handler or component.
6. Report (short):
   - Claim, and whether the recording shows it.
   - Failing step: label, time, expected vs actual.
   - Evidence: the request (method, path, status, error body) and / or the console error.
   - Likely cause in the code, with file and line.
   - Fix: make it only when the user asks. Then say how to check it (rerun the repro steps, or a test).

## Rules

- Quote evidence from the recording (status, message, time). Mark what you infer as an inference.
- Values shown as `[redacted]` are secrets that LookHere removed. Do not try to recover them.
- The recording can contain personal data. Do not copy it into tickets, commits or chat beyond what the fix needs.
- A `.lookhere.html` file is read-only for the write tools (`add_mark`, `add_comment`, ...). They need a recording id or folder.
