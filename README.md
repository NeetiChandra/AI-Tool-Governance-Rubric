# AI Tool Evaluation & Governance Rubric

![Python](https://img.shields.io/badge/python-3.11-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Tests](https://img.shields.io/badge/tests-13%20passing-brightgreen)
![Status](https://img.shields.io/badge/status-portfolio%20demo-lightgrey)

A scoring framework for evaluating AI vendor tools against use-case fit, cost, and governance — grounded in the NIST AI Risk Management Framework's four functions (Govern, Map, Measure, Manage) — that treats a governance failure as disqualifying, not as one more data point to average away.

This is a personal project applying an AI-governance playbook (score fairly, but never let a good demo or a good price buy back a compliance failure) end to end, on fictional vendor data, as a deliberately generic, non-proprietary demo.

## Impact, in numbers

| | |
|---|---|
| **Vendor tools evaluated** | 4 candidates across use-case fit, cost, governance, and vendor viability |
| **Scoring logic fully unit-tested** | 13/13 passing — weight sums, cost-cap behavior, disqualifier detection, ranking order |
| **What the rubric will not do** | Let a high overall score override a failed governance gate — disqualification changes the ranking, not just a badge |
| **Dependencies to run it** | Zero — pure Python standard library, no packages to install for the core tool |

## The problem it's solving

"We ran a bake-off and picked the best demo" is how a lot of AI vendor decisions actually get made — and it's how compliance gaps end up signed into a year-long contract. Every AI governance or advisory role worth having asks for the same underlying capability: a repeatable, defensible way to compare vendors that doesn't let a great sales pitch quietly outrank a missing Data Processing Agreement. This project builds that comparison method as software instead of a spreadsheet nobody re-uses consistently.

## What it produces

A single self-contained HTML report — [see a live example rendering](#example-output) below — with:

- **A ranked comparison table** of every evaluated tool, by weighted overall score.
- **A governance gate check per tool** — signed DPA on file, human-in-the-loop override supported, security certification currently valid — that disqualifies a tool outright if any gate fails, regardless of how well it scores elsewhere.
- **A NIST AI RMF breakdown per tool** — Govern / Map / Measure / Manage, scored individually so the report shows *where* a tool's governance is weak, not just a single blended number.
- **A dimension-level score bar** (use-case fit, cost, governance, vendor viability) so the weighting behind the overall score is visible, not hidden.

## How it works

```mermaid
flowchart LR
    A["data/tools/*.json<br/>use-case fit, cost,<br/>governance, viability, gates"] --> B["scorer.py<br/>deterministic weighted scoring<br/>+ hard-fail disqualifiers"]
    B --> C["report.py<br/>ranked, single static HTML file"]
```

| Module | Role | Key design choice |
|---|---|---|
| `scorer.py` | Loads tool submissions, computes the four weighted dimension scores, checks the three governance gates, ranks tools | Disqualification is a sort key, not a footnote — a disqualified tool with a higher raw score still ranks behind every qualifying tool |
| `report.py` | Renders the ranking and per-tool detail as one HTML file | Same visual system (tokens, light/dark handling, fixed CVD-safe status colors) as the other two projects in this portfolio |
| `cli.py` | Command-line entrypoint | `python -m rubric.cli` regenerates the full report from the sample data in under a second |

## Design decisions worth knowing about

- **Disqualification overrides ranking, not just the badge.** The sample data includes a tool (SwiftSense AI) that scores higher than another qualifying tool (PulseAI Lite, 76% vs. 60%) but is missing a signed DPA and a valid security certification. `rank_tools()` sorts disqualified tools after every qualifying tool regardless of score — the exact scenario this rubric exists to prevent is a strong demo quietly outranking a governance gap, and there's a named regression test (`test_rank_tools_ranks_disqualified_last_regardless_of_score`) constructing that exact case directly, plus one tying it to the real sample data.
- **Cost score is capped, deliberately, not just clamped.** Any tool at or under budget scores the same 1.0 on the budget-fit component — a tool at 10% of budget doesn't outscore one at 95% of budget for being cheaper than it needs to be. A tool that's cheap because it's underpowered is penalized once, on use-case fit, not twice. Worth knowing because it's easy to assume "cheaper is always better" belongs in a cost score, and here it deliberately doesn't.
- **Governance is graded per NIST function, not from a single free-text field.** Security *certification validity* is treated as a binary pass/fail gate (a currently-valid cert or not), rather than trying to score "SOC 2 Type II" as somehow better than "SOC 2 Type I" from free text — that kind of fine-grained text grading is exactly the fragile-scoring trap the Executive Decision Brief project ran into with keyword-based stance scoring. Where the input is genuinely categorical text, this rubric keeps the score binary and puts the nuance in the evidence field a reviewer actually reads.
- **Status colors are fixed, not themed** — same hex in light and dark mode, matching the CVD-validated palette used across this portfolio.

## Running it

```bash
python -m rubric.cli                                       # scores the 4 sample tools in data/tools/
python -m rubric.cli --tools path/to/folder --title "..."  # evaluate your own vendor submissions
```

Open `output/governance_rubric.html` directly in a browser — no server required. It renders correctly in both light and dark mode.

Run the test suite (13 tests covering the logic that actually drives the ranking — weight sums, cost-cap behavior, disqualifier detection, and the ranking order itself):

```bash
pip install -r requirements-dev.txt
pytest tests/ -v
```

## Example output

![Governance rubric report, light mode](screenshot_light.png)

<details>
<summary>Dark mode</summary>

![Governance rubric report, dark mode](screenshot_dark.png)
</details>

## Using it on real vendor submissions

Add a `.json` file per tool to any folder (see `data/tools/` for the exact schema — five sections: `use_case_fit`, `cost`, `governance`, `vendor_viability`, `disqualifiers`) and point `--tools` at it. The rubric doesn't require any particular use case — swap in your own dimension weights in `scorer.py`'s `DIMENSION_WEIGHTS` if a different category matters more for your evaluation.

## Known limitations / roadmap

- **Scores come from structured self-reported fields**, not independent verification — a 1-5 "measure" score is only as honest as the evidence text next to it. A production version would want an evidence-review step before scores are finalized, not just a text field for citation.
- **No weighting by criticality within governance.** Govern, Map, Measure, and Manage are weighted equally; a use case with a higher risk profile might reasonably weight Measure and Manage more heavily than Govern and Map.
- **The three hard-fail gates are fixed.** A real deployment in a regulated industry might need additional or different gates (e.g., a specific data residency requirement) — the gate list in `disqualifiers` is easy to extend but isn't configurable per run yet.
- **No support for multi-round re-evaluation** — this scores a single snapshot per tool, not a tool's trajectory as it fixes gaps and gets re-scored over time.

## What this is, and isn't

**This is:** a fully working, tested tool — not a mockup or a slide — built end to end by me, using synthetic vendor data, to demonstrate the specific evaluate-fairly-but-never-compromise-on-governance capability that AI governance and advisory roles are actually hired for.

**This isn't:** connected to any real vendor's data, a production procurement system (no vendor-facing intake form, no approval workflow, no audit trail beyond the JSON files themselves), or a claim about a specific vendor evaluation done for any past employer — it's an independent build, deliberately generic.

## Why this project

Governance work is worth little if it can be negotiated away by a good sales pitch. This project builds that discipline — score every dimension fairly, but let a real compliance gap end the conversation regardless of how good the rest of the pitch is — into working software, end to end, on my own.

Happy to walk through any part of the design in more depth — the weighting choices, the disqualifier logic, or how this would need to change for a specific regulated use case.
