---
name: lookhere-repro
description: Reproduce a bug in a web app and record it with LookHere as one offline .lookhere.html file (video, steps with expected/actual, annotations, voiceover, console, network). Use when the user says "reproduce this bug", "repro this", "record a repro", "show me the bug", "check if this still happens", or pastes a bug report and wants it confirmed with evidence. Not for a marketing demo of a finished feature.
---

# Reproduce a bug with LookHere

LookHere records one Chrome tab while you drive it. Output: one `.lookhere.html` file that opens offline.
It holds the video, the steps (marks) with expected / actual, your annotations, a voiceover, and the console, network and actions.
Engineers open it in a browser. Their agents read it with `lookhere read ...` or the `lookhere` MCP server.

Explicit user instructions win over this skill.

## Before you start

- Check the CLI: `lookhere --version`. Not found: tell the user to install LookHere with `npm install -g @lookhere/cli` (needs Node.js 22.12+). Stop.
- Needs Node.js 22.12+, Chrome, and `ffmpeg` for export. Voiceover uses AWS Polly when AWS credentials work, else macOS `say`.
- Behind a TLS proxy, set `NODE_EXTRA_CA_CERTS` to the proxy CA file before you run `lookhere`.
- Use test accounts and test data only. Never record customer or personal data. Do not read cookies, tokens or local storage from the page.

## Flow

1. Understand the claim. Write it in one sentence in user words. Pick the smallest set of steps that shows it.
2. Start Chrome (below). Record (below). Explore by the UI, like a user.
3. Check the video shows the bug: `lookhere read frames <id> --overview`.
4. Not reproduced: say so clearly. Keep the recording as proof of what you tried.
5. Narrate, export, then give the user the file path and one line: reproduced or not, and what it shows.

## Start Chrome

- Login needed: `lookhere browser --login`. A visible Chrome opens. Ask the user to log in there and close it. LookHere keeps the login in its profile.
- Before each recording: `lookhere browser`. Headless Chrome on port 9334, 1440x900. Other port: `--port <n>`. Bigger page: `--size 1920x1080`.
- Keep one tab. LookHere records the first tab only.

## Record with a script (preferred)

```sh
lookhere record run --cdp 9334 --title "<claim>" --kind bug --author Codex --agent codex \
  --intro "<one sentence: the bug in user words>" -- node repro.mjs
```

- `--kind bug|feature|demo`. The intro is the first thing the viewer sees and hears. Write it like a ticket title.
- `record run` starts the recording, runs the script, stops, and prints result JSON with the recording id.
- The script connects with Playwright and drives the first page:

```js
import { chromium } from "playwright-core";
import { annotate, mark } from "@lookhere/cli";

const browser = await chromium.connectOverCDP("http://127.0.0.1:9334");
const page = browser.contexts()[0].pages()[0];

await mark("1. Open the settings page", "First, open the settings page.");
await page.goto("https://app.example.test/settings");
await mark("2. Click Save", "Now click Save.");
await page.click("#save");
await annotate({ selector: ".error-banner", shape: "box", text: "Error 500", forMs: 5000 });
await mark("3. Save fails", "Save fails with a server error.", {
  expected: "Settings are saved",
  actual: "Error banner: 500",
});
```

- `@lookhere/cli` and `playwright-core` must resolve from the script folder. Install them next to the script: `npm i @lookhere/cli playwright-core`.
- No import possible: call the CLI from the script instead, for example `execFileSync("lookhere", ["mark", "2. Click Save", "--narration", "Now click Save."])`.
- Login page shown: stop and ask the user to run `lookhere browser --login`.

## Record step by step

Use this when you explore and do not know the steps yet.

1. `lookhere record start --cdp 9334 --title "<claim>" --kind bug --intro "<sentence>" --author Codex --agent codex`
2. Drive the page (short Playwright snippets over CDP port 9334). Before each step: `lookhere mark "<n. step>" --narration "<text>"`.
3. On the step that shows the bug: `lookhere mark "<n. step>" --expected "<what should happen>" --actual "<what happens>"`.
4. `lookhere record stop --json` prints the id.

## Marks, expected / actual

- One mark per step. Number the labels: "1. ...", "2. ...".
- Put `expected` and `actual` on the mark that shows the bug. The Story panel shows them on top.
- A dull part (loading, waiting): `{ dull: true }` or `--dull`. The player plays it fast.

## Annotate

- Point at the bug: `annotate({ selector, shape: "box", text: "<short fact>", forMs: 5000 })`. Shapes: `box`, `arrow`, `text`, `blur`, `spotlight`.
- Hide personal data (avatar, email, names): `shape: "blur"`. Export burns the blur into the video.
- Several at once: `Promise.all([...])`. A selector works only while recording, on a visible element.
- After the recording: `lookhere annotate --recording <id> --at <ms> --rect x,y,w,h --shape box --for 2.5s` (video px; see `read frames`).

## Voiceover

- Give 2 or more marks a narration text (2nd argument of `mark`, or `--narration`).
- Rules: one fact per step, max about 15 words, at most 2 short sentences. Put the key fact on its own mark. Mark before the action it announces ("Now open ...").
- After the recording: `lookhere narrate <id>`. It makes the voiceover and captions.
- Warning "shorten the narration": cut that text, then run `narrate` again.

## Check, export, hand over

- `lookhere read summary <id>`: title, duration, first errors, marks.
- `lookhere read frames <id> --overview` (or `--at <ms>`): look at the frames. Make sure the bug is visible.
- `lookhere read network <id> --status 4xx,5xx` and `lookhere read console <id>`: name the failing request or error.
- `lookhere export <id> --out ./<short-name>.lookhere.html` (after `narrate`).
- Secrets (auth headers, cookies, token-like keys) are redacted before save. Check the Info tab when in doubt.
- Report: the file path, reproduced yes / no, the step that fails, the first error or failed request. Attach the file to the ticket or pull request only when the user asks.

## MCP tools

The plugin adds the `lookhere` MCP server (stdio). Use it to inspect or edit a finished recording without the shell:
`read_summary`, `read_marks`, `read_console`, `read_network`, `read_actions`, `read_annotations`, `read_frames`, `add_mark`, `add_annotation`, `add_comment`, `add_skip`, `set_intro`.
Writes need a recording id or folder. A `.lookhere.html` file is read-only.
