# PAGS: Portable Agent Guide System

PAGS is a portable agent guide system: a small set of records, rules and tools
for repositories where AI coding agents do much of the work. Agents forget
between sessions, add scope nobody asked for, change architecture quietly and
invent reasons for old code. PAGS gives a project one written answer to each
question an agent should ask before changing anything, a loop that keeps those
answers current, and a checker that fails when the records stop agreeing. It
works for new (greenfield) and existing (brownfield) projects and needs only
Python 3.10 or later.

Tools like GitHub Spec Kit and Kiro are built around writing a spec per
feature. PAGS governs the **whole project over time** and works alongside
per-feature spec tools rather than as another spec workflow. What sets it
apart:

- honesty about existing code (observed vs. intended vs. unknown; no invented
  historical intent);
- decisions that are superseded rather than edited;
- tracked exceptions with an owner, a review date and an exit condition;
- scope gates on what agents may change.

A visual guide to the design is published from `docs/index.html` at
<https://theblackcat98.github.io/PAGS/> (GitHub Pages, served from the `/docs`
folder of `main`). Keep it in sync when the design changes.

## Quick start

```text
git clone https://github.com/Theblackcat98/PAGS.git
./PAGS/scripts/install-pags.py /path/to/your-repo
cd /path/to/your-repo
python3 .pags/check.py
```

Then fill in the charter, add the first outcomes to `.pags/WORK.md`, and fill
the commands in `AGENTS.md`. The checker lists every placeholder still left.

## What gets installed

```text
AGENTS.md              How agents work: loop, change table, authority, commands
README.md              What users rely on
.pags/CHARTER.md       What must not change casually
.pags/WORK.md          Now block, approved outcomes, and tasks nested under them
.pags/DECISIONS.md     Why choices were made; temporary exceptions
.pags/ARCHITECTURE.md  What exists today; known debt
.pags/DESIGN.md        Optional: interface and design contract
.pags/VERIFICATION.md  Optional: instructions for verifying real application behavior
.pags/check.py         The records checker
```

Each record answers one question, so each fact has one home:

| Record | Answers |
|---|---|
| Charter | What must not change casually? |
| Work | What outcomes are approved, and what is being done now? |
| Decisions | Why was this chosen, and which rules are bent for now? |
| Architecture | What exists today? |
| README | What do users rely on? |

Finished entries move to `WORK-ARCHIVE.md` and `DECISIONS-ARCHIVE.md`, which
agents create on first use.

## How it works

Every record entry is one headline line, optionally followed by indented
`key: value` detail:

```text
- R-003 [approved] Offline edits sync when the network returns
  - T-014 [doing] Queue writes while offline -> D-012
    done-when: queued writes survive an app restart
- D-012 [accepted 2026-09-20] Use SQLite for the offline write queue -> R-003
  why: writes must survive restarts on mobile
  cost: adds a native build step
```

IDs are `R-` outcomes, `T-` tasks, `D-` decisions and exceptions, and `A-`
known debt. Tasks sit indented under their outcome, and a new decision names
the one it `replaces`, so links point one way only.

Agents follow the loop in `AGENTS.md`: read the Now block, look up the change
in the change table and read only what it lists, stop and propose if the work
is outside an approved outcome, make the smallest coherent change, run the
commands and the checker, update the records the table names, and rewrite the
Now block for the next session. Agents may propose. Only the maintainer
approves outcomes, decisions, exceptions and charter changes.

The change table, statuses and rules live in the templates themselves; see
[`.pags-templates/AGENTS.md`](.pags-templates/AGENTS.md) and each record's
header comment.

## Adoption

A **greenfield** project starts with a one-page charter and three to seven
outcomes, and adds ARCHITECTURE once real structure exists.

A **brownfield** project does not treat existing code as approved design. It
describes what exists in ARCHITECTURE, marks unconfirmed facts `(observed)`
or `(unknown)`, and backfills only important decisions, writing
`why: unknown` rather than guessing. Each existing problem goes to one
record:

| Problem | Record |
|---|---|
| Accepted legacy | ARCHITECTURE known debt `[accepted]` |
| Planned migration | WORK outcome, plus known debt `[planned]` |
| Temporary exception | DECISIONS `[exception until DATE]` |
| Defect | WORK task under Unplanned |

Step-by-step checklists for both are in
[`.pags-templates/TEMPLATE-GUIDE.md`](.pags-templates/TEMPLATE-GUIDE.md).

## Installer

`scripts/install-pags.py [target]` installs into the target directory (the
current directory by default). It:

- detects greenfield or brownfield from the evidence, prints it, and asks
  the user to confirm (see the detection decision below);
- defaults to the minimal profile; `--profile core` and `--profile complete`
  install more;
- previews every file it will create, replace, update or keep;
- fills the project name and the charter's creation date;
- keeps existing documents by default, and backs them up before an explicit
  replacement (`--conflict backup`) into a `.pags-backup-*` folder that git
  ignores;
- always installs `.pags/check.py`, and on a rerun updates a changed copy
  after backing it up;
- can be rerun safely.

At every menu, Enter picks the first, recommended option. Use `--dry-run` to
see the plan without changing files; it works without a terminal by using the
defaults. Use `--yes` for a non-interactive install. Declining the plan exits
0 and changes nothing. `--help` lists every option.

## Records checker

`python3 .pags/check.py` checks that the records agree with each other. Run
it before each commit and in CI. It fails on duplicate or misplaced IDs,
unknown statuses, links to missing IDs, tasks outside an approved outcome,
done tasks without evidence, expired exceptions, broken `replaces` pairs, and
unfilled `{{placeholders}}` once the charter is accepted. It warns about
placeholders while the charter is a draft and about finished entries that
should be archived. `--strict` turns warnings into errors. The full list is
in the template guide.

The canonical copy is `scripts/pags-check.py`, which can also be run from a
PAGS checkout against any repository: `scripts/pags-check.py /path/to/repo`.

## Repository layout

```text
.pags-templates/   Templates the installer copies, and TEMPLATE-GUIDE.md
scripts/           install-pags.py and pags-check.py
tests/             Tests; run with python3 -m unittest discover -s tests
docs/              The GitHub Pages visual guide (index.html) and design-notes.md
```

## Design notes

Why PAGS is shaped this way, the decisions made, open questions and the greenfield and brownfield pilot write-ups are in [`docs/design-notes.md`](docs/design-notes.md).
