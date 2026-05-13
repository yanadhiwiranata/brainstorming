# Brainstorming Workspace

This repository provides a lightweight operating system for turning ambiguous problems into structured discussion, clearer decisions, and documented next steps.

It is designed for fast-moving working sessions where the team needs to capture context, surface constraints, compare options, and leave with a practical direction.

## Purpose

- capture rough ideas before they are fully formed
- structure active problems into reusable decision packs
- support meetings with live-updating constraints and draft recommendations
- preserve the reasoning behind decisions for future reference

## Repository Structure

- `inbox/`: quick capture for unfinished thoughts, links, and raw inputs
- `problems/`: active problem folders, one per topic under exploration
- `frameworks/`: reusable thinking frameworks and analysis tools
- `notes/`: general research and reference material not tied to one problem
- `decisions/`: final decisions and supporting rationale
- `templates/`: starter files used to scaffold new problem packs
- `archive/`: completed or inactive problem folders

## Standard Workflow

1. Capture rough inputs in `inbox/`.
2. Create a new problem workspace with `scripts/create-problem "problem name"`.
3. Use the files in `templates/` and `frameworks/` to structure the analysis.
4. Record the final direction in `decisions/`.
5. Move inactive work to `archive/` when it is no longer active.

## Creating A Problem

Create a dated problem scaffold with:

```bash
scripts/create-problem "Investigate conversion rate drop"
```

This generates a folder such as:

```text
problems/2026-05-14-investigate-conversion-rate-drop/
```

## Meeting Workflow

When a meeting starts with an incomplete problem statement and you want a full working pack immediately, use:

```bash
scripts/meeting-problem "Not enough dedicated drivers to cover all stores"
```

This creates the problem directory and drafts the full numbered pack from `00` through `08`, along with a `constraints.md` file for live updates during the discussion.

As new facts or constraints emerge, append them and regenerate the pack:

```bash
scripts/add-constraint problems/2026-05-14-not-enough-dedicated-drivers-to-cover-all-stores "Top 20 stores must remain covered"
scripts/add-constraint problems/2026-05-14-not-enough-dedicated-drivers-to-cover-all-stores "No additional hiring this month"
```

You can also edit `constraints.md` directly and rerun the generator:

```bash
scripts/meeting-problem --dir problems/2026-05-14-not-enough-dedicated-drivers-to-cover-all-stores
```

## Problem Pack Reading Order

Review each problem pack in the following order:

1. `00-next-step-prediction.md`
2. `01-data-needed.md`
3. `02-problem.md`
4. `03-context.md`
5. `04-ideas.md`
6. `05-research.md`
7. `06-experiments.md`
8. `07-decision.md`
9. `08-next-steps.md`

Each problem folder may also include an `assets/` directory for spreadsheets, exports, images, CSVs, and other supporting materials.

## Notes

- `problems/` is ignored by git in this repository, which allows active working packs to remain local by default.
- The repository is intended to support iterative thinking. Early drafts do not need to be perfect to be useful.
