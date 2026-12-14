# Antonio Gabriel Carmo Rego — Resumes

Bilingual (**English** & **Portuguese**) software engineering resumes maintained as YAML source files and compiled into ATS-friendly, single-page PDFs with [RenderCV](https://github.com/rendercv/rendercv) and [Typst](https://typst.app/).

## Resumes

- **English:** [`pdfs/Antonio Gabriel Resume.pdf`](pdfs/Antonio%20Gabriel%20Resume.pdf) (source: [`Antonio Gabriel Resume.yaml`](Antonio%20Gabriel%20Resume.yaml))
- **Portuguese (PT-BR):** [`pdfs/Antonio Gabriel Curriculo.pdf`](pdfs/Antonio%20Gabriel%20Curriculo.pdf) (source: [`Antonio Gabriel Curriculo.yaml`](Antonio%20Gabriel%20Curriculo.yaml))
- **Shared Design:** [`design.yaml`](design.yaml)

## Build Locally

Prerequisites: [mise](https://mise.jdx.dev/) and the `Liberation Sans` system font.

```bash
# Create Python virtual environment and install RenderCV
mise run setup

# Render English, Portuguese, or both PDFs
mise run en
mise run pt
mise run all
```

## ATS & Quality Checks

The resumes are structured for single-column linear text extraction, 1-page length, and ATS-safe typography (`Liberation Sans`, left-aligned, no icons/headers/footers).

```bash
pdfinfo "pdfs/Antonio Gabriel Resume.pdf" | grep Pages
pdftotext "pdfs/Antonio Gabriel Resume.pdf" -
```

## Credits

- **[RenderCV](https://github.com/rendercv/rendercv)** — YAML-to-PDF CV/resume engine powered by [Typst](https://typst.app/).
- **`moderncv` theme** — RenderCV's built-in implementation inspired by Xavier Danaux's classic [`moderncv`](https://github.com/xdanaux/moderncv) LaTeX class.
- **ATS Skill & Guidelines** — Local `.agents/skills/ats-resume-coach/SKILL.md` adapts best practices from [Paramchoudhary/ResumeSkills](https://github.com/Paramchoudhary/ResumeSkills), [dabydat/resume-builder-skill](https://github.com/dabydat/resume-builder-skill), Harvard Career Services, and `r/EngineeringResumes`.
