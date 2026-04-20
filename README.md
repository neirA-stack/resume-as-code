# resume-as-code

Manage your resume as version-controlled plain text. Generate tailored, one-page LaTeX PDFs via Claude Code.

## What this is

A template repo for treating your resume like source code:

- **One canonical content source** (`resources/`) — experience, skills, education in plain markdown
- **Tailoring drafts** (`drafts/`) — per focus area (e.g. `backend`, `ai-native`), control what gets emphasized
- **LaTeX template** (`templates/main.tex`) — clean, 1-page "Jake's Resume" style with custom macros
- **Claude Code integration** — `/generate-resume [focus-area]` reads the content, writes a tailored `.tex`, and compiles a dated PDF

Ships with a fictional "Jane Doe" sample you can compile immediately — then swap out with your own content.

## Quick start

1. Click **Use this template** (or fork).
2. Install a TeX distribution:
   - **Windows:** [MiKTeX](https://miktex.org/download) — then run `initexmf --set-config-value=[MPM]AutoInstall=1`
   - **macOS:** [MacTeX](https://www.tug.org/mactex/)
   - **Linux:** `sudo apt install texlive-full` (or equivalent)
3. Verify the toolchain compiles the sample:
   ```bash
   cd resumes/sample
   pdflatex -interaction=nonstopmode sample.tex
   pdflatex -interaction=nonstopmode sample.tex
   ```
4. Replace the placeholders (see `CUSTOMIZE.md`).
5. In Claude Code, run `/generate-resume general` — a tailored PDF lands in `resumes/YYYY/`.

## Structure

| Folder | Purpose |
|--------|---------|
| `resources/` | Your content — experience, skills, education |
| `drafts/` | One file per focus area; guides bullet ordering and emphasis |
| `templates/` | LaTeX source template (don't edit for a specific application) |
| `projects/` | Optional — one file per notable project Claude can pull in |
| `resumes/` | Generated `.tex` and compiled PDFs, organized by year |
| `.claude/commands/` | `/generate-resume` slash command definition |

## LaTeX macros

`templates/main.tex` defines these macros — Claude uses them exclusively when generating:

| Macro | Usage |
|-------|-------|
| `\resumeSubheading{Company}{Dates}{Role}{Location}` | Role heading |
| `\resumeItem{...}` | Bullet point |
| `\resumeSubHeadingListStart` / `...End` | Wraps a section's role list |
| `\resumeItemListStart` / `...End` | Wraps a role's bullet list |

## Local preview workflow (Overleaf-like)

One-time setup for live PDF preview on save:

1. Install a TeX distribution (see Quick start).
2. Install the VS Code extension:
   ```
   code --install-extension James-Yu.latex-workshop
   ```
3. Reload VS Code, open any `.tex` file under `resumes/`, and save — LaTeX Workshop builds to `<tex-dir>/build/` and opens a side-by-side PDF.

Shortcuts: `Ctrl+S` build · `Ctrl+Alt+V` preview · `Ctrl+Alt+J` jump PDF↔source.

Config lives in `.vscode/settings.json` (committed). Uses `pdflatex` directly (two passes to resolve references) — no Perl / `latexmk` dependency.

## Customizing

See [`CUSTOMIZE.md`](CUSTOMIZE.md) for a step-by-step walkthrough of replacing the Jane Doe sample with your own content.

## Credits

- LaTeX template derived from [Jake's Resume](https://github.com/jakegut/resume) (MIT).
- Scaffold idea and `/generate-resume` flow: [@ciliac](https://github.com/neirA-stack/my-resume-ciliac).

## License

MIT — see [`LICENSE`](LICENSE).
