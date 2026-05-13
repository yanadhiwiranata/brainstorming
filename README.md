# Brainstorming Workspace

This workspace is organized to help turn messy ideas into clear decisions.

## Structure

- `inbox/`: quick capture for rough thoughts, links, and unfinished ideas
- `problems/`: one folder per problem being explored
- `frameworks/`: reusable thinking frameworks
- `notes/`: general notes and research not tied to a single problem
- `decisions/`: final decisions and their rationale
- `templates/`: starter files for new problems
- `archive/`: completed or inactive problems

## Suggested Workflow

1. Capture raw thoughts in `inbox/`
2. Create a problem folder with `scripts/create-problem "problem name"`
3. Use files from `templates/` and `frameworks/`
4. Record the chosen answer in `decisions/`
5. Move finished work into `archive/`

## Create A Problem

Run:

```bash
scripts/create-problem "kenapa saya selalu lapar"
```

This creates a dated scaffold like:

```text
problems/2026-05-14-asd/
```

## Meeting Workflow

When a meeting starts with a rough problem and you want a full first-pass pack immediately, use:

```bash
scripts/meeting-problem "Not enough shopper to handle all stores"
```

This creates the problem folder and drafts every numbered file from `00` to `08`, plus a `constraints.md` file for live updates.

As the meeting continues, add each new constraint and regenerate everything:

```bash
scripts/add-constraint problems/2026-05-14-not-enough-shopper-to-handle-all-stores "Top 20 stores must stay covered"
scripts/add-constraint problems/2026-05-14-not-enough-shopper-to-handle-all-stores "No extra hiring this month"
```

You can also edit `constraints.md` directly and rerun:

```bash
scripts/meeting-problem --dir problems/2026-05-14-not-enough-shopper-to-handle-all-stores
```

## Current Example

See `problems/2026-05-14-shopper-allocation-across-stores/` for a working example.

## Reading Order For A Problem

Read the numbered files in this order:

1. `00-next-step-prediction.md`
2. `01-data-needed.md`
3. `02-problem.md`
4. `03-context.md`
5. `04-ideas.md`
6. `05-research.md`
7. `06-experiments.md`
8. `07-decision.md`
9. `08-next-steps.md`

Each problem folder can also include:

- `assets/`: CSV files, images, spreadsheets, exports, and other supporting data
