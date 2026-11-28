# StitchLint

**Give AI agents eyes on embroidery files.**

**Live demo:** https://charlesmagicdev.github.io/stitchlint/

> **Status: in development.** This repository was opened ahead of
> [Agent Stack 48](https://lablab.build/ai-hackathons/agent-stack-48-ai-agents-hackathon)
> (11–13 December 2026), where the implementation is written from scratch inside the official
> 48-hour build window. Everything below is the contract the code is being built against.

StitchLint is an MCP server that lets an agent read, measure, validate, quote and convert
embroidery machine files (`.DST`, `.PES`, `.JEF`, `.EXP`, `.VP3`). No GPU, no cloud, no API key:
it runs locally, on a file the user just handed over.

An agent cannot infer anything from a stitch stream by itself. StitchLint turns that binary into
numbers it can reason about — and into a verdict it can act on.

## Why

A workshop receives a file, runs it, and only then discovers the design is too wide for the hoop,
too dense to sew cleanly, or uses seven colours when the price tier allows four. StitchLint
answers those questions *before* the machine starts:

```
user  → "does this logo fit my machine?"
agent → inspect_design("logo.dst")
        118 400 stitches · 6 colours · 142 × 61 mm · 480 stitches/cm²
agent → validate_for_machine(hoop=100×100, max_colours=4, max_stitches=60 000)
        FAIL — width 142 > 100 · 6 colours > 4 · 118 400 stitches > 60 000 · density above threshold
agent → convert_design(width_mm=92) → validate → PASS
agent → quote_design(700 spm, 25 €/h)
        14 min machine · 187 m of thread · tier "large"
```

## Tools

| Tool | What it does |
|---|---|
| `inspect_design` | format, size in mm, stitches, colour blocks, thread changes, jumps, trims, density, bounding box, per-colour counts, warnings |
| `validate_for_machine` | checks a file against real constraints (hoop size, max colours, max stitches, minimum width) and returns `pass`/`fail` plus concrete fixes |
| `quote_design` | machine time at a given stitch rate, thread length per colour, price tier |
| `convert_design` | format conversion and resizing, with refreshed statistics |
| `preview_png` *(stretch)* | renders the design as an image resource |

## Install

```bash
git clone https://github.com/CharlesMagicDev/stitchlint
cd stitchlint
uv sync
uv run python -m stitchlint      # MCP server on stdio
```

Plug it into any MCP client (Claude Desktop, Cursor, Hermes):

```json
{
  "mcpServers": {
    "stitchlint": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/stitchlint", "python", "-m", "stitchlint"]
    }
  }
}
```

## Design notes

- **The DST format carries no thread colours.** The server says so (`threads: "unknown"`) instead
  of inventing a palette. A wrong palette is worse than a missing one.
- **Typed errors** (`UNSUPPORTED_FORMAT`, `CORRUPT_FILE`, `NO_STITCHES`) so an agent can recover
  instead of receiving a stack trace.
- **Deterministic core.** `metrics.py`, `rules.py` and `costing.py` are pure functions over stitch
  lists: no LLM, no network, fully unit-tested.
- **Test fixtures are generated in code.** No commercial design files are shipped in this repo.

## Architecture

```
MCP client ──stdio──▶ server.py (FastMCP)
                        ├── core/io.py        read/write, format detection, typed errors
                        ├── core/metrics.py   geometry & stitch statistics (pure)
                        ├── core/rules.py     machine constraints → violations & fixes
                        ├── core/costing.py   thread length, time, tier
                        └── render.py         PNG / SVG preview
```

## Tests

```bash
uv run pytest
```

## License

MIT — see [LICENSE](LICENSE).

---

Built for **Agent Stack 48** (lablab.build × NativelyAI × Wellknown), track
*Tools & Toolkits for AI Agents*. Build plan: [docs/BUILD-PLAN.md](docs/BUILD-PLAN.md).
