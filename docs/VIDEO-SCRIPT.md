# Video script — StitchLint / Agent Stack 48

**Target:** 3 min 30 · 1920×1080 · MP4 (H.264 + AAC) · under 300 MB
**Language:** English on screen and in voice. French voice + English subtitles is acceptable; the
subtitle file goes in this folder as `video.en.srt`.
**Rule of the format:** the video shows the tool **working**, not slides about the tool. Slides
appear for 8 seconds, twice, at most.

---

## Before recording (10 minutes of setup)

1. Display 1920×1080, browser zoom 110 %, terminal font 16 pt minimum.
2. Terminal prompt shortened to `~/stitchlint $` — no username, no hostname, no personal path.
3. Close Slack/mail/Telegram, silence notifications, hide the dock.
4. Font in the terminal: a mono with clear `|` and `0`/`O` (DejaVu Sans Mono is fine).
5. Pre-open, in this order: terminal 1 (server), terminal 2 (client), browser tab on
   `charlesmagicdev.github.io/stitchlint`, browser tab on the GitHub repo.
6. Test design ready on disk: `test.dst` (the generated fixture, 6 colours, oversized on purpose).
7. Record the whole thing in one take, 30 fps, microphone on. Do not edit afterwards except
   trimming the start and end.

---

## Script (read aloud, the bracketed parts are actions)

### 0:00 – 0:25 · The problem

> "An AI agent can read a PDF. It can read a spreadsheet. It cannot read this."
>
> [show the `.dst` file in the terminal, print it raw with `xxd | head` — unreadable binary]
>
> "An embroidery file is a stream of machine commands. No size in millimetres, no colours, no
> meaning. So a workshop runs it, and finds out twenty minutes later that the design does not fit
> the hoop."

### 0:25 – 1:45 · The demo (the heart of the video)

> "StitchLint is an MCP server. It gives the agent the measurements it is missing."
>
> [terminal 1: start the server]
>
> ```
> ~/stitchlint $ uv run python -m stitchlint
> ```
>
> [terminal 2: the MCP client, agent already connected]
>
> "I ask it, in plain language: does this file fit my machine?"
>
> [type: `Does test.dst fit my machine? Hoop is 100 by 100 millimetres, 4 colours max, 60 000 stitches max.`]
>
> [tool call `inspect_design` appears, then its JSON — let it sit on screen for 3 seconds]
>
> "142 by 61 millimetres, 6 colours, density above threshold. Too wide, too many colours, too
> dense."
>
> [tool call `validate_for_machine` — the verdict appears: FAIL, with the three violations]
>
> "Now the useful part: I ask it to fix the file."
>
> [type: `Resize it to 92 millimetres and merge the two closest colours.`]
>
> [tool call `convert_design`, new file appears, then `validate_for_machine` again → PASS]
>
> "92 by 39, 4 colours, and it passes. Last step — the price."
>
> [tool call `quote_design` → machine time, thread metres, tier]
>
> "Fourteen minutes of machine time, 187 metres of thread, large tier. An agent just did what
> used to need a digitising application and someone who knows how to use it."

### 1:45 – 2:40 · How it works

> [slides 3 and 5, 4 seconds each — four tools, then the architecture diagram]
>
> "Four tools, one deterministic core. Geometry, constraints and costs are pure Python functions
> over the stitch list: unit-tested, reproducible, identical for every client. The model reasons.
> The code measures. Nothing about a hoop size is delegated to a language model."
>
> [terminal: `uv run pytest -q`, tests go green — let it show]
>
> "No cloud, no API key, no GPU. A judge clones the repo and runs it."

### 2:40 – 3:10 · Who it is for

> "Three buyers: embroidery workshops that receive client files, marketplaces that sell designs,
> and any shop that takes a file before it reaches a machine. The cost of a bad file is a wasted
> run, a wasted garment, and a customer who does not come back."

### 3:10 – 3:30 · What is done, what is not

> [browser: repo, then the demo page]
>
> "The code is public, MIT. Demo link below the video. What is not done: image to DST tracing —
> that is a tracing engine, not an agent tool, and I left it out on purpose. It is the next step,
> not a missing piece."

---

## Shot list

| # | Time | Screen | Note |
|---|---|---|---|
| 1 | 0:00 | terminal, raw `xxd` of a `.dst` | the binary is the argument |
| 2 | 0:20 | `uv run python -m stitchlint` | show the server starting, once |
| 3 | 0:30 | MCP client chat | the question must be readable |
| 4 | 0:40 | `inspect_design` JSON | 3 s hold |
| 5 | 1:00 | `validate_for_machine` FAIL | 3 s hold |
| 6 | 1:10 | `convert_design` then PASS | the money shot |
| 7 | 1:30 | `quote_design` | 2 s hold |
| 8 | 1:45 | slides 3 and 5 | 4 s each |
| 9 | 2:05 | `uv run pytest -q` | green line visible |
| 10 | 3:10 | repo + demo page | 6 s |

---

## Encoding

```bash
ffmpeg -i raw.mkv \
  -c:v libx264 -preset slow -crf 23 -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart \
  docs/video.mp4
ls -lh docs/video.mp4   # must stay under 300 MB
```

## Voice-over fallback

If you record in French: keep the same script and timings, then translate the subtitle file.
Judges read the rubric, not the accent — but subtitles are not optional in that case.
