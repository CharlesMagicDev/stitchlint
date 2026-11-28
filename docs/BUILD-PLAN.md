# Build plan — Agent Stack 48

**Event:** Agent Stack 48 — lablab.build × NativelyAI × Wellknown
**Build window:** 11 Dec 2026, 16:00 UTC / 17:00 CET → **13 Dec 2026, 15:00 UTC / 16:00 CET**
**Track:** Tools & Toolkits for AI Agents
**Team:** solo

> **Deadline discrepancy — treat the earlier time as real.** The live page says submissions close
> 13 Dec at **15:00 UTC**, while the schedule section renders "17:00 CET" (which would be 16:00 UTC).
> Assume **15:00 UTC / 16:00 CET** and be submitted by 14:00 UTC.
> Registration closes at kickoff: no enrollment, no submission.

> This document is preparation. The code is written inside the build window — no pre-existing
> product is submitted.

---

## 1. The problem

An AI agent cannot read anything out of an embroidery file. A `.DST`, `.PES`, `.JEF` or `.VP3` is
a stream of machine commands: the agent can neither measure the design, nor tell whether it fits a
hoop, nor whether it is sewable, nor how much thread it consumes. Today it either guesses or asks
a human to open a digitising application.

The cost is concrete: a workshop receives a file, runs it, and discovers twenty minutes into the
machine that the design is too dense, too wide, or uses seven colours when the price tier allows
four.

## 2. The answer

**StitchLint** — an MCP server that gives an agent eyes and a ruler on embroidery files.
Deterministic, local, no GPU, no external service.

Any MCP client (Claude Desktop, Cursor, Hermes) can then inspect a file, validate it against a
specific machine, quote it, convert it and preview it — in natural language, on a file the user
just dropped.

## 3. Scope (four tools, fixed)

| Tool | Input | Output |
|---|---|---|
| `inspect_design` | file path or URL | JSON: format, size in mm, stitches, colour blocks, thread changes, jumps, trims, density (stitches/cm²), bounding box, per-colour counts, warnings |
| `validate_for_machine` | file + constraints (hoop W×H mm, max colours, max stitches, min width) | `pass`/`fail` verdict, quantified violations, concrete fixes |
| `quote_design` | file + stitch rate (spm) + hourly rate | machine time, thread metres per colour, price tier |
| `convert_design` | file + target format + width mm | converted/resized file + refreshed statistics |

**Stretch (only if everything else is finished and tested):** `preview_png` — renders the design
as an MCP image resource so the agent can show it.

**Explicitly out of scope:** image → DST vectorisation. That is a tracing engine, not an agent
tool, and it does not fit in 48 hours next to the rest. It is announced as future work.

## 4. Why it can win

- **Technical execution:** real machine-format parsing and measured geometry, not an LLM wrapper.
  The judges can verify by running two commands.
- **Innovation:** "data" MCP servers are everywhere; "machine file" MCP servers barely exist. The
  niche is empty and the need is real.
- **Utility:** embroidery workshops, design marketplaces, printers, any shop that receives client
  files.
- **Demo:** short and visual — a file goes in, a quantified verdict comes out.

## 5. Architecture

```
stitchlint/
  pyproject.toml          # uv, deps: mcp, pyembroidery, pillow
  src/stitchlint/
    __main__.py           # stdio entry point: python -m stitchlint
    server.py             # FastMCP, four tools with careful docstrings
    core/
      io.py               # multi-format read/write via pyembroidery, typed errors
      metrics.py          # dimensions, density, jumps, trims, colour blocks (pure, testable)
      rules.py            # machine constraints + suggestions
      costing.py          # thread length, time, tier
    render.py             # PNG / SVG preview
  tests/
    fixtures.py           # designs GENERATED in code (no commercial files)
    test_metrics.py
    test_rules.py
  examples/
    demo_agent.md         # step-by-step demo script
```

Technical decisions:

- **`pyembroidery`** handles parsing, writing and rendering — the component that makes the project
  feasible in 48 h. Verified on 28 Nov: write DST → read back → bounds → colour blocks → PNG →
  SVG all work with a single pip dependency and no service.
- **DST files carry no thread colours.** The server says so (`threads: "unknown"`) instead of
  fabricating a palette.
- **Everything is local:** no API key, no cloud, no quota. A judge clones and runs.
- **Generated fixtures:** no purchased designs in the repo. A design built in code is enough and
  avoids any rights issue.
- **Typed errors** (`UNSUPPORTED_FORMAT`, `CORRUPT_FILE`, `NO_STITCHES`) so an agent can react to
  a failure instead of receiving a stack trace.

## 6. Demo script (the video, max 3 min)

1. The user drops `client_logo.dst` and asks the agent: "will this run on my machine?"
2. `inspect_design` → 118 400 stitches, 6 colours, 142 × 61 mm, 480 stitches/cm².
3. `validate_for_machine` (hoop 100 × 100, max 4 colours, max 60 000 stitches) → `fail`: width
   142 > 100, 6 colours > 4, density above threshold, 118 400 > 60 000.
4. The agent proposes: resize to 92 mm, merge two close shades, lower the density.
5. `convert_design` → new file at 92 × 39 mm in `.PES`, refreshed stats, `validate` now `pass`.
6. `quote_design` → 14 min of machine time, 187 m of thread, tier "large".

In three minutes the judges see an agent that **measures, judges and fixes** a machine file.

## 7. The 48 hours

| Slot | Goal |
|---|---|
| Fri 17–20 | repo, pyproject, FastMCP booting, `inspect_design` complete |
| Fri 20–00 | `validate_for_machine`, generated fixtures, tests green |
| Sat 09–13 | `quote_design`, `convert_design` |
| Sat 14–18 | `preview_png`, README, architecture diagram, "plug into Claude Desktop / Cursor" guide |
| Sat 18–21 | **hosted try-it endpoint** (upload → real JSON verdict) and the demo page wired to it |
| Sat 21–23 | video (screen capture, single take, no editing) + cover image |
| Sun 09–12 | polish: error messages, degraded cases, tests, MIT licence |
| Sun 12–14 | submission page, checklist review |
| Sun 14–15 | submit (public repo, demo URL, video, cover) — two hours of margin before 15:00 UTC |

Safety rule: **at 14:00 UTC on Sunday, whatever is not finished stays unfinished.** Submit what
works, not what is almost ready.

## 8. Submission checklist

- [ ] Public GitHub repo, MIT licence, README with a three-command install
- [ ] Clear description: problem, what the tool does, how an agent uses it
- [ ] Track declared: **Tools & Toolkits for AI Agents**
- [ ] Technology tags: `mcp`, `python`, `pyembroidery`, `embroidery`, `dst`, `agents`
- [ ] Architecture section: diagram + agent → tools flow
- [ ] Demo URL (static page describing the server + a session example, or an online repo)
- [ ] Demo video (≤ 3 min, screen recording, unedited)
- [ ] **Slide presentation (PDF)** — required by default in the lablab rulebook; 6–8 slides max
- [ ] **Hosted "try it" endpoint** — a page where judges upload a file and get the real JSON
      verdict. A static page alone scores 3/5 on "Application of technology"; a working endpoint
      scores 4–5. Options, in order of preference: subdomain on the VPS behind the existing
      Traefik, Cloudflare Tunnel from the Pi, or a tiny FastAPI service with the demo page
- [ ] Cover image
- [ ] Tests passing (`uv run pytest`)
- [ ] Near-free bonus: register the server on **Wellknown** ("Best use of Wellknown" prize,
      $588) and mention it in the submission

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| MCP spec churn | pin the `mcp` version in `pyproject.toml`, test the stdio entry point on Friday evening |
| Conversion is not lossless | round-trip probe on 28 Nov: a source with 128 stitches came back as 80 after PES. Always report **measured** post-conversion numbers; never claim "lossless conversion" |
| Exotic files (damaged PES/JEF/VP3) | fallback to a typed error, never a crash; deliberately test a corrupted file |
| Scope creep (the tracer) | written out of scope; revisit only if everything is done on Sunday morning |
| Demo depending on the network | everything runs locally, video recorded offline |
| 48 h solo, fatigue | two full nights, no all-nighter: Sunday's demo beats a third feature |

## 10. After the contest

The server outlives 13 December: it plugs into EasyDST (analysis before conversion), into the
Kenly motif library (checking catalogue `.dst` files) and into client shops that receive files.
A reusable product, not a throwaway project.
