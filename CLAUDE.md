# CLAUDE.md — resume-as-code

Project-specific guidance for Claude Code. `README.md` covers human-facing repo docs. This file captures conventions Claude must follow when working in this repo.

## Source of truth

- **Canonical content lives in `resources/`** — always read `resources/experience.md`, `resources/skills.md`, `resources/education.md` when generating or updating a resume. Never infer current facts from older `.tex` files in `resumes/`.
- **Tailoring drafts live in `drafts/`** — `drafts/resume-[focus-area].md` guides bullet ordering and emphasis per focus area.
- **Never mutate `templates/main.tex`** for a specific application — copy into `resumes/YYYY/` and edit the copy.

## File naming in `resumes/YYYY/`

- Base resume: `MMDD-resume.tex` (e.g. `0329-resume.tex`)
- Tailored resume: `MMDD-HHMM-resume-[focus-area].tex` (e.g. `0329-1729-resume-backend.tex`)
- Use `date +"%m%d-%H%M"` to get the timestamp; do not invent one.

## LaTeX macro discipline

Use only macros defined in `templates/main.tex`:
- `\resumeSubheading{Company}{Dates}{Role}{Location}`
- `\resumeItem{...}`
- `\resumeSubHeadingListStart` / `...End`
- `\resumeItemListStart` / `...End`

Do not introduce raw LaTeX for things the macros already cover.

## Compilation

Assumes `pdflatex` is on `PATH`. Compile with two passes from inside the resume's year folder. **PDF lands next to the `.tex`; aux artifacts go to a sibling `build/` folder.**

Default (TeX Live — macOS/Linux, and Windows if `pdflatex` is on PATH):

```bash
cd resumes/2026
pdflatex -interaction=nonstopmode -output-directory=build <file>.tex
pdflatex -interaction=nonstopmode -output-directory=build <file>.tex
mv build/<file>.pdf .
```

**MiKTeX users (Windows):** MiKTeX supports `-aux-directory` which keeps the PDF next to the `.tex` automatically:

```bash
pdflatex -interaction=nonstopmode -aux-directory=build <file>.tex
pdflatex -interaction=nonstopmode -aux-directory=build <file>.tex
```

If `pdflatex` is not on PATH, set the `PDFLATEX` env var to the absolute path or edit your shell profile accordingly.

If compile fails: report the last 20 lines of `build/<file>.log`, stop, do not commit.

## Artifacts & git hygiene

- All build artifacts (`.aux`, `.log`, `.out`, `.fls`, `.fdb_latexmk`, `.synctex.gz`, `.bbl`, `.blg`) land in `build/` and are gitignored.
- Commit only `.tex` and `.pdf`. Stage by explicit filename — never `git add -A`.

## Routing the user (install / render issues)

When the user hits setup or rendering trouble, route rather than debug from scratch:

| Symptom | Route to |
|---------|----------|
| `pdflatex: command not found` / no TeX installed | Install a TeX distribution. See README "Local preview workflow". |
| MiKTeX first compile prompts for every package | Run `initexmf --set-config-value=[MPM]AutoInstall=1` (Windows/MiKTeX). |
| No live PDF preview in VS Code | Install extension: `code --install-extension James-Yu.latex-workshop`. Config already in `.vscode/settings.json`. |
| Build succeeds but refs/pagerefs show `??` | Needs a second `pdflatex` pass — we always run twice for this reason. |
| Bibliography not resolving | Run `bibtex <file>` between the two `pdflatex` passes. |
| Page overflow / content spilling to page 2 | Trim low-priority bullets per `drafts/` guide; 1-page target. |
| User wants Overleaf instead | Upload the target `.tex` + `templates/main.tex` to Overleaf; compile there. No local install needed. |

## Slash commands

- `/generate-resume [focus-area]` — end-to-end tailored resume generation. See `.claude/commands/generate-resume.md` for the full flow (authoritative — keep this file and that one in sync).

## Content rules (for generated resumes)

- Summary line leads with focus-area identity.
- Use outcomes and impact metrics, not activity counts.
- Order and weight bullets using the matching `drafts/resume-[focus-area].md`.
- Target: 1 page when compiled.
