# Personal Career Knowledge Base

A GitHub- and VS Code-friendly master repository for maintaining a complete, evidence-based career record and preparing tailored job applications.

## Quick start

1. Keep this repository **private** on GitHub.
2. Open the folder in VS Code.
3. Install Python 3.10+ and [uv](https://docs.astral.sh/uv/).
4. From this folder, run:

   ```bash
   uv venv
   uv pip install mkdocs-material
   uv run mkdocs serve
   ```

5. Open the local address printed in the terminal (usually `http://127.0.0.1:8000`).
6. Edit the Markdown files; the local site refreshes when you save.

## Where to edit

- `career/employment-history.md` — readable career timeline and detailed employment entries.
- `career/employment-history.yaml` — structured employment data for future automation and AI workflows.
- `profile/` — professional profile, summary and career objectives.
- `skills/` — skills inventory.
- `templates/` — reusable forms for recording achievements, projects and training.
- `applications/` — create this folder for tailored CVs, cover letters and job analyses.

## Maintaining accurate records

- Preserve factual dates, official titles, employer names and reporting relationships.
- Add responsibilities and achievements only when they are accurate and supportable.
- Separate what you did (responsibilities) from the result or change (achievements).
- Record metrics with their unit, period, geography and source where possible.
- Keep sensitive personal documents and confidential project data out of Git.
- Before submitting an application, verify every selected claim against the master record.

## YAML date format

Use ISO dates: `YYYY-MM-DD`. Keep duration fields as supplied or calculate them consistently in a separate verified update. Do not silently change historical figures.

## Suggested Git workflow

```bash
git status
git add .
git commit -m "Update career master records"
git push
```
