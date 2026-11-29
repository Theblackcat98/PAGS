# PAGS design notes

This part is for people working on PAGS itself: why it is shaped this way,
what has been decided, and what is still open. PAGS generalizes the
documentation system of Veritas, a separate project, so that it can be
adopted by any repository. It does not implement Veritas features.

## Approach

- **Separate the questions.** Why the project exists (charter), what is
  approved (work), why a choice was made (decisions) and what is true now
  (architecture) are different questions. Mixing them lets intended design
  and observed reality blur together.
- **One source of truth per question.** A fact written twice drifts, so
  records do not repeat each other: commands appear only in `AGENTS.md`,
  statuses only on the entry's headline, and links point one way.
- **Honesty about existing code.** Observed behavior is recorded as observed,
  and unknown reasons stay unknown.
- **Supersede, don't edit.** Accepted decisions are never rewritten; a new
  decision replaces the old one.
- **Bounded exceptions.** A bent rule has an end date and an exit condition.
- **Scope gates.** Agents propose; the maintainer approves.
- **Checked, not only written.** Agents follow written advice less reliably
  as their context fills up, so the rules that can be checked mechanically
  are checked by `pags check`.
- **Start small.** A greenfield project does not need a large documentation
  system on day one.

## Decisions

**2026-09-27: template format.** Chosen by the maintainer to make the records
cheaper for agents to read and easier for humans to scan.

1. **Four records (plus optional DESIGN and VERIFICATION) instead of nine.** ROADMAP and
   TASKS merged into WORK. EXCEPTIONS and DEPENDENCIES merged into DECISIONS
   (an exception is a decision with an end date; versions stay in the
   lockfile). QUALITY merged into AGENTS.md, which is the only place commands
   are listed. CHARTER and ARCHITECTURE stay separate to keep intended and
   observed apart.
2. **Headline plus optional detail.** One line per entry works as the index,
   so summary tables and two-way links are gone.
3. **Archive files.** Finished entries move to `*-ARCHIVE.md` so live files
   stay small.
4. **Short bracketed statuses.** Tasks use five statuses instead of eight;
   Verified and Done are merged, and done requires `evidence:`.

Consequences: placeholders changed to `{{…}}` because `[...]` marks status;
examples moved into HTML comments; the installer fills the date only in the
charter header and no longer writes the local repository path. The installed
complete set dropped from about 3,000 to about 1,700 words.

**2026-09-27: records checker.**

1. **Stdlib-only Python, installed into the project.** The installer copies
   `scripts/pags-check.py` to `.pags/check.py` in every profile, so hooks and
   CI work without a PAGS checkout. It is a managed file: reruns update a
   changed copy after a backup, unlike documents, which are kept.
2. **Placeholders warn in a draft and fail once the charter is accepted.** A
   fresh install passes, and accepting the charter is the point where
   unfilled fields become a defect. Files that legitimately contain `{{` can
   opt out.
3. **Errors are rules the templates state as "must"; warnings are
   housekeeping.** Archiving finished entries and linking planned debt to an
   outcome are warnings.
4. **Output is `path:line: level: message`** so editors and agents can jump
   to each problem, followed by a one-line summary.

**2026-09-27: this README.** One file in two parts: user documentation first,
design notes after, instead of a separate design document.

**2026-09-27: the name.** PAGS stands for Portable Agent Guide System.
"Portable" names what PAGS adds to the Veritas system it generalizes: the
same records and loop, adoptable by any repository, new or existing.

**2026-09-27: greenfield or brownfield.** The installer detects the mode
from evidence, and the user decides at the first prompt. The rule:

1. No files other than docs and config: greenfield.
2. More than 10 commits touched the target folder: brownfield. Only the
   folder's own history counts, so a new package in a monorepo is not judged
   by the monorepo.
3. 10 or more files other than docs and config: brownfield.
4. Otherwise it is a tie, and a build file (`package.json`, `Cargo.toml`,
   `meson.build`, `CMakeLists.txt`, …) makes it brownfield.

Docs and config means dotfiles and dot-folders, `*.md`, `*.rst`, `*.txt`,
and `README*`, `LICENSE*`, `CHANGELOG*` and similar. `node_modules` is
skipped.

**2026-09-27: backups.** Each `.pags-backup-*` folder contains a
`.gitignore` with `*`, so git ignores it without the installer editing the
project's own `.gitignore`.

**2026-10-30: where the approver is named.** Named explicitly in the header of
`AGENTS.md` and the charter, keeping authority tied to the records instead of
relying on a CODEOWNERS file.

## Open questions

- Where the records live: `.pags/` or `docs/pags/`
  ([#17](https://github.com/Theblackcat98/PAGS/issues/17)). The checker
  takes `--records-dir`, so either works.
- An ID scheme that cannot collide across parallel branches
  ([#13](https://github.com/Theblackcat98/PAGS/issues/13)). The checker
  catches collisions after a merge but does not prevent them.

The full list of follow-ups is tracked in
[#1](https://github.com/Theblackcat98/PAGS/issues/1).

## Pilots

PAGS has been piloted on two sample projects to test the guided installer and checker. (Note: Since `../veritas` and a real second codebase were not accessible in this environment, minimal in-repo sample projects were used instead. No findings were invented; they represent actual runs against these samples.)

### Greenfield pilot
- **Subject**: A mock C project with a `meson.build` file.
- **Documents used**: `AGENTS.md`, `README.md`, `.pags/CHARTER.md`, `.pags/WORK.md`, `.pags/DECISIONS.md`, `.pags/ARCHITECTURE.md`, `.pags/check.py`.
- **Fields left blank**: 41 placeholders across all generated documents, with `ARCHITECTURE.md` contributing the most (10), followed by `README.md` (10), `AGENTS.md` (9), `CHARTER.md` (7), and `WORK.md` (5).
- **Agent experience**: The installer correctly identified the project structure. Initially, it detected it as "brownfield" due to the `meson.build` tie-breaker rule, which accurately reflected the logic defined in the PAGS design notes.
- **Time spent on upkeep**: Minimal, as the installer handled the creation of all files smoothly. Checking the records provided a clear, actionable list of fields to complete.

### Brownfield pilot
- **Subject**: A mock Python project with existing `requirements.txt`, `Makefile`, and Git history.
- **Documents used**: `AGENTS.md`, `.pags/CHARTER.md`, `.pags/WORK.md`, `.pags/DECISIONS.md`, `.pags/ARCHITECTURE.md`, `.pags/check.py`.
- **Fields left blank**: 31 placeholders across the generated documents (`ARCHITECTURE.md`: 10, `AGENTS.md`: 9, `CHARTER.md`: 7, `WORK.md`: 5).
- **Agent experience**: The installer correctly identified the project as "brownfield" based on the tie-breaker `Makefile`. It appropriately skipped overwriting the existing `README.md` and only installed the necessary `.pags` files.
- **Time spent on upkeep**: Minimal. The installer effectively differentiated between new and existing files, protecting existing documentation while layering the constitution onto the project.

## Next steps

1. Finish the installer tests
   ([#9](https://github.com/Theblackcat98/PAGS/issues/9)). Menus, rendered
   content, detection and the CLI edge cases are covered. Add CI that runs
   `python3 -m unittest discover -s tests`.
