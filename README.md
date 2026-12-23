# Arbër Bakalli — Master LaTeX CV & GitHub Pages

Single source of truth for my LaTeX CV (`resume.tex`), synced with Overleaf, auto-published to **GitHub Pages** (`https://arberbakalli.github.io/cv/`), and tailored per job via `career-ops` CLI (`latex-tex` mode + local `tectonic`).

## Connect to Overleaf (2-Way Sync)
1. Log in to [Overleaf](https://www.overleaf.com).
2. Click **New Project → Import from GitHub** and choose `arberbakalli/cv`.
3. Whenever you edit visually in Overleaf, click **Menu → GitHub → Push Overleaf changes to GitHub** to update `main` and automatically rebuild GitHub Pages.
4. Whenever you edit via CLI and push to `main`, click **Pull GitHub changes into Overleaf** inside Overleaf.

## Local Build & Career-Ops CLI Tailoring
- Compile master PDF locally (from `career-ops`):
  ```powershell
  .\tectonic.exe -X compile C:\Users\testUser\IdeaProjects\arber-cv\resume.tex --outdir C:\Users\testUser\IdeaProjects\arber-cv\dist
  ```
- Inspect editable slots for per-job tailoring:
  ```powershell
  node extract-latex-content.mjs C:\Users\testUser\IdeaProjects\arber-cv\resume.tex
  ```
- Per-job tailored `.tex` diffs and PDFs are always written to `career-ops/arber/output/` — master `resume.tex` is never overwritten by automated tailoring.
