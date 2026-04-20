Generate a tailored LaTeX resume and compile it to PDF.

## Usage
/generate-resume [focus-area]

Focus areas are whatever `drafts/resume-[focus-area].md` files you create. This template ships with `general` and `backend` as examples.

## Steps

### 1. Parse arguments
The focus area is: $ARGUMENTS

If no argument is provided, list available `drafts/resume-*.md` focus areas and ask the user which to use.

### 2. Read all source files
Read these files in parallel:
- `resources/experience.md` — full experience master list
- `resources/skills.md` — skills inventory
- `resources/education.md` — education
- `templates/main.tex` — LaTeX macro structure to follow exactly (use these macros: `\resumeSubheading`, `\resumeItem`, `\resumeSubHeadingListStart/End`, `\resumeItemListStart/End`)

Then read the matching tailoring draft:
- `drafts/resume-[focus-area].md` if it exists
- If no exact match, ask the user which draft to use

### 3. Get current date-time
Run: `date +"%m%d-%H%M"`

Also determine the current year for the output directory:
Run: `date +"%Y"`

### 4. Generate the .tex file
Output path: `resumes/YYYY/MMDD-HHMM-resume-[focus-area].tex`

If `resumes/YYYY/` does not yet exist, create it.

Rules:
- Use only the macros from `templates/main.tex` — do not introduce new LaTeX commands
- Summary must lead with the focus-area identity
- Use outcomes and impact metrics — not activity counts
- Order and weight bullets using the matching draft as the tailoring guide
- Target: fits on 1 page when compiled

### 5. Compile to PDF
Run pdflatex twice from inside the year directory (two passes for correct layout).

**Default (TeX Live):**
```
cd resumes/YYYY
pdflatex -interaction=nonstopmode -output-directory=build [filename].tex
pdflatex -interaction=nonstopmode -output-directory=build [filename].tex
mv build/[filename].pdf .
```

**MiKTeX (Windows):**
```
cd resumes/YYYY
pdflatex -interaction=nonstopmode -aux-directory=build [filename].tex
pdflatex -interaction=nonstopmode -aux-directory=build [filename].tex
```

If `pdflatex` is not on PATH, use the `PDFLATEX` env var or the absolute install path.

If pdflatex fails, report the last 20 lines of `build/[filename].log` and stop — do not proceed further.

### 6. Build artifacts
The `build/` directory holds all aux artifacts and is gitignored — no manual cleanup needed.

### 7. Report to user
Tell the user:
- The output filename
- Whether the PDF compiled successfully
- Any warnings about page overflow

Do **not** automatically commit or push — leave that to the user.
