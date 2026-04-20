# Customize

Walkthrough for replacing the Jane Doe sample with your own content.

## 1. Replace canonical content

Edit these files — they are the source of truth `/generate-resume` reads from:

- `resources/experience.md` — your roles, in reverse chronological order
- `resources/skills.md` — languages, frameworks, infra, domains
- `resources/education.md` — degrees, GPA, honors

Remove the `<!-- EXAMPLE CONTENT — REPLACE -->` banner at the top of each file once you've replaced the content.

## 2. Update the template header

Edit `templates/main.tex` (lines ~67–70) — replace the heading block with your name and contact info:

```latex
\textbf{\Huge \scshape Your Name} \\ \vspace{5pt}
\small Your City, ST $|$ (555) 123-4567 $|$ \href{mailto:you@example.com}{\underline{you@example.com}} $|$
\href{https://linkedin.com/in/yourhandle}{\underline{linkedin.com/in/yourhandle}} $|$ \href{https://github.com/yourhandle}{\underline{GitHub}}
```

You can also replace the body (Summary/Skills/Experience/Education) with your own content — or let `/generate-resume` do it.

## 3. Configure focus areas

Each `drafts/resume-[focus-area].md` tells Claude how to prioritize bullets for that focus.

- Rename / delete the shipped examples (`resume-general.md`, `resume-backend.md`).
- Create new ones for the roles you apply to (e.g. `resume-ml.md`, `resume-frontend.md`, `resume-staff.md`).
- Structure each with: summary line, bullet ordering per role, what to emphasize, what to de-emphasize.

## 4. (Optional) Projects

If you want a Projects section:

- Add one `.md` file per project in `projects/` (see `projects/example-cli.md`)
- Ask `/generate-resume` to include a Projects section

Otherwise, delete the `projects/` folder.

## 5. Clean out the sample

- Delete `resumes/sample/` once you've generated your first real resume.

## 6. Run the slash command

In Claude Code:

```
/generate-resume general
```

A tailored `.tex` and compiled PDF land in `resumes/YYYY/MMDD-HHMM-resume-general.{tex,pdf}`.

## 7. Commit your changes

```bash
git add resources/ drafts/ templates/main.tex resumes/YYYY/
git commit -m "Initial personal content"
```
