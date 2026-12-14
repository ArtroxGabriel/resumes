---
name: ats-resume-coach
description: >-
  Audit, interview, optimize, and verify bilingual (EN + PT-BR) software
  engineering resumes in this RenderCV repository for maximum ATS parsing and
  recruiter impact (target 80+/100). Adapts Paramchoudhary/ResumeSkills and
  dabydat/resume-builder-skill (Harvard + r/EngineeringResumes) for RenderCV
  YAML + Typst. Use when reviewing ATS scores, interviewing to quantify
  experience, rewriting bullets, tailoring to a job description, or auditing
  rendered PDFs.
---

# ATS Resume Coach (RenderCV Edition)

## Repository Context

- **English resume:** `Antonio Gabriel Resume.yaml` → `pdfs/Antonio Gabriel Resume.pdf`
- **Portuguese resume:** `Antonio Gabriel Curriculo.yaml` → `pdfs/Antonio Gabriel Curriculo.pdf`
- **Shared styling:** `design.yaml` (RenderCV v2.8 / Typst)
- **Build commands:** `mise run en`, `mise run pt`, `mise run all`
- **Pair with:** the local `rendercv` skill (`.agents/skills/rendercv/SKILL.md`) for YAML schema and theme customization.

## Core Principles

1. **Zero Fabrication (Truth Model):** Never invent metrics, team sizes, percentages, latency numbers, user counts, or tools. Always interview the user to uncover real scope, scale, and outcomes. If an exact number is unknown, use honest approximations the user confirms (e.g., `~15k records`, `4-person team`) or concrete observable outcomes.
2. **5-Second Scan Test:** A recruiter should immediately see role level, core stack, and top measurable wins within 5 seconds.
3. **Single-Column ATS Safety:** Always use a single-column layout. Never use multi-column templates, sidebars, skill bars, icons, tables, photos, headers, or footers.
4. **Natural Bilingual Sync:** Keep EN and PT-BR resumes aligned in facts, metrics, and structure, but write idiomatic phrasing for each language — never literal word-for-word translation.

---

## Workflow

### Phase 1: Baseline Audit (Before Editing)

Run a deterministic check on the current YAML and rendered PDF:

```bash
pdfinfo "pdfs/Antonio Gabriel Resume.pdf" | grep -E "Pages|Page size"
pdftotext "pdfs/Antonio Gabriel Resume.pdf" -
```

Score the resume across 5 categories (100 pts total) and report gaps:

| Category | Weight | What to Check |
|---|---|---|
| **1. ATS Parsing & Layout** | 20 pts | Single column; 1 page for `< 10` yrs experience; clean `pdftotext` reading order (no scrambled lines); standard section names (`Summary`, `Experience`, `Education`, `Skills` / `Resumo`, `Experiência Profissional`, `Educação`, `Habilidades`); ATS-safe font; no icons/headers/footers; consistent `Mon YYYY – Mon YYYY` dates. |
| **2. Impact & Quantification** | 30 pts | At least 60–75% of experience bullets include concrete scale or measurable results (%, latency, users, records, coverage, cost, team size, delivery frequency). No duty-only job descriptions. |
| **3. Bullet Craft & Seniority** | 20 pts | Starts with strong past-tense action verbs (present tense only for ongoing work); bans weak verbs (*Worked on, Helped, Responsible for, Collaborated on* without ownership); bans vague filler (*significantly, various, modern, robust, scalable* without proof); 1–2 lines max per bullet; no redundant titles (*"Managed as Project Manager"*). |
| **4. Technical Depth & Keyword Sync** | 20 pts | Every major technology mentioned in `Experience` appears in `Skills` (and vice versa); categorized skills (`Languages`, `Frameworks & Libraries`, `Cloud & DevOps`, `Databases & Tools`); exact-match JD keywords integrated naturally when tailoring. |
| **5. Hygiene & Red Flags** | 10 pts | No high school / technical high school once university degree is complete or nearly complete (unless space allows and it adds signal); no typos; no personal discrimination triggers (age, photo, marital status); clean contact URLs (`linkedin.com/in/...`, `github.com/...`). |

---

### Phase 2: Socratic Metric Interview

When bullets lack numbers or read like job duties, interview the user **role by role** (3–5 focused questions per batch, never overwhelming). Probe for:

- **Scale:** How many users, requests/day, rows/records, endpoints, services, or clients?
- **Performance / Cost:** Before vs. after load time, query latency, bundle size, memory, or cloud spend?
- **Quality & Reliability:** Test coverage %, bug/incident reduction, CI/CD deploy frequency, rollback time, security issues found & fixed (e.g., OWASP, authz/authn)?
- **Scope & Leadership:** Team size mentored/led, number of PRs/services audited, architecture decisions owned, budget/projects delivered on time?
- **Target Role / JD:** What exact seniority and stack are you targeting next (e.g., Mid-level/Senior Full-Stack, Backend Java/Go, Frontend Angular/React)?

Never guess answers — wait for the user's real context, then draft improved bullets for confirmation.

---

### Phase 3: Writing Rules (Adapted from ResumeSkills + Harvard + r/EngineeringResumes)

#### Bullet Formula (Google X-Y-Z / Action-Context-Impact)
> **[Strong Action Verb] + [What you built/changed + Tech] + [Measurable Result or Concrete Scale]**

- **Weak:** *"Implemented serverless functions with Python for AWS Lambda, enabling efficient and scalable cloud data processing while reducing operational costs."*
- **Strong:** *"Engineered Python AWS Lambda pipelines processing 50k+ daily records, cutting cloud compute costs by 35% vs. always-on EC2 instances."*

#### Verb Upgrades & Grammar Hygiene
- Replace *Collaborated / Helped / Worked on / Maintained / Supported* with *Architected, Engineered, Designed, Led, Migrated, Automated, Reduced, Eliminated, Hardened, Refactored, Shipped, Orchestrated*.
- Avoid repeating the same opening verb within a single role.
- **Tense consistency:** Use **present tense** for active (`present`) roles (*Architect, Audit, Refactor* / *Arquiteta, Conduz, Refatora*) and **past tense** for completed roles.
- **Spellchecker hygiene:** Avoid non-dictionary compound words (*over-coupled*, *multi-thousand-row*) and keep hyphenation consistent (*Full-Stack*, not mixed with *Full Stack*).
- **Portuguese headings:** Quote accented YAML section keys (`"Experiência Profissional"`, `"Educação"`) so RenderCV renders proper Portuguese diacritics.

#### Summary Guidelines (2–3 lines max)
- State role + years of experience + primary stack + 1–2 headline achievements.
- Match target seniority without inflating or underselling.

#### RenderCV Design Defaults for High ATS Compatibility (`design.yaml`)
- **Theme:** Current repo default is `moderncv` (without profile photo) with navy accent (`rgb(38, 66, 139)`). `classic` and `engineeringresumes` are also ATS-safe alternatives — always verify `pdftotext` reading order after switching themes.
- **Page budget:** Strictly **1 page** for `< 10` years of experience (~450–650 words). Trim older/less-relevant items (like high school or redundant bullets) before shrinking body font below `9pt`.
- **Fonts & Alignment:** Use universally ATS-safe system fonts (`Liberation Sans`, `Open Sans`, `Arial`, `Calibri`). **Never use `New Computer Modern`** — its OpenType/ToUnicode glyph encoding corrupts text extraction in older ATS PDF parsers (e.g., ResumeGo turning words into `Gro\f`, `Proje\b` and failing to detect phone/email/LinkedIn/Education). Always set `small_caps: false` and `typography.alignment: left` (prevents Typst mid-word hyphenation across lines).
- **Date Column Width:** Keep `entries.date_and_location_width` wide enough (e.g., `3.6cm` in `moderncv`) so date ranges (`June 2025 – Apr 2026`) stay on a single line in `pdftotext`.
- **Links:** Display clean readable URLs without `https://www.`, `underline: false`, `show_external_link_icon: false`, and `show_icons: false` in header connections.
- **Headers/Footers:** `show_footer: false`, `show_top_note: false`.

---

### Phase 4: Tailoring to a Job Description (Optional)

When the user provides a JD:
1. Extract required hard skills, frameworks, cloud/infra tools, and domain terms.
2. Compute a quick match/gap list against `Antonio Gabriel Resume.yaml`.
3. Only add keywords the user genuinely has experience with (confirmed via interview).
4. Mirror the JD's exact terminology (e.g., `RESTful APIs`, `Micro-frontends`, `CI/CD`, `RBAC`) naturally in Summary, Experience, and Skills.

---

### Phase 5: Render & Verification Gate

After updating YAML/design files:
1. Render both resumes:
   ```bash
   mise run all
   ```
2. Verify page count is **1 page** for both EN and PT PDFs:
   ```bash
   pdfinfo "pdfs/Antonio Gabriel Resume.pdf" | grep Pages
   pdfinfo "pdfs/Antonio Gabriel Curriculo.pdf" | grep Pages
   ```
3. Inspect `pdftotext` output on both PDFs to confirm:
   - Clean linear reading order (no interleaved columns, broken words, or mid-word hyphenation)
   - Word count in the 1-page sweet spot (`pdftotext "pdfs/Antonio Gabriel Resume.pdf" - | wc -w`, target ~450–650)
   - Single-line date ranges (`pdftotext "pdfs/Antonio Gabriel Resume.pdf" - | grep -E "202[0-9]"`)
   - Properly accented Portuguese section headings (`Resumo`, `Experiência Profissional`, `Educação`, `Habilidades`)
   - No garbled ligatures or missing characters
4. Report the updated local ATS score breakdown and highlight any remaining gaps to re-test in external ATS checkers (e.g., Enhancv, ResumeGo, Jobscan). Note: ignore SaaS upsell warnings (such as Enhancv flagging any non-Enhancv PDF as a "generic layout" even when `ATS Parse Rate` passes with no issues).
