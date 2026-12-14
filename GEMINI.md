---
description: Always-on workspace rules for an EU MSc-to-PhD application project. Enforces live reading of canonical project rules whenever updated.
---

# PhD Application Workspace Rules (EU — MSc to PhD)

> **Template Notice:** If `SETUP_TODO.md` still has unchecked `[ ]` items or `<PLACEHOLDER>` values remain below, follow `SETUP_TODO.md` (and run `init` once the applicant has filled in `PROFILE/`, `UNIVERSITIES/`, `PROFESSORS/`, and `Latex/`).

## 0. Live Rule-Sync Requirement
- Before any university search, supervisor discovery, professor outreach, or proposal/statement drafting, **read the current versions** of the canonical workspace rule files so any updates are always honored:
  - `main.md` (master workflow & structure)
  - `EMAIL_TEMPLATES/Professor_Outreach.md` (outreach template, sign-off, cadence, and attachment rules)
  - `RESEARCH_PROPOSALS/Guidelines.md` (RP & Motivation Letter / SoP / PS guidelines)
  - `PROFILE/Preferences.md` & `PROFILE/Research_Background.md` (target areas, MSc/BSc GPAs, thesis, papers)

## 1. CV Attachment Rule
- **Track-Matched or Primary CV:** During `init`, configure whether the applicant uses:
  - **Split Track CVs** (e.g., `PROFILE/CV_<Track1>/CV_<Name>.pdf` vs. `PROFILE/CV_<Track2>/CV_<Name>.pdf`, keeping a clean professional filename and **never** attaching a generic un-tailored CV), **or**
  - **Single Tailored CV** (`PROFILE/CV_<Name>.pdf`).
- **Configured CV Path(s):** Split Track CVs — `PROFILE/CV_Control/CV_Ali_Salehi.pdf` (Control & Mechatronics), `PROFILE/CV_Robotics/CV_Ali_Salehi.pdf` (Robotics & Visual Servoing), `PROFILE/CV_Automation/CV_Ali_Salehi.pdf` (Industrial Automation), `PROFILE/CV_Computer_Vision/CV_Ali_Salehi.pdf` (Applied Computer Vision)

## 2. Target Eligibility & Recognition Rule (EU)
- Target **MSc → PhD** positions, doctoral schools, and funded programmes across the **European Union (EU)** (per `PROFILE/Preferences.md` and `UNIVERSITIES/EU_Uni.csv`).
- **Optional Recognition Filter (e.g., Iran MSRT Group A & B):** If `PROFILE/Preferences.md` specifies that MSRT-approved universities (Group A / Group B) are required, **only** target, recommend, add, or email universities on that approved list; otherwise, target any accredited EU university/research institute matching `PROFILE/Preferences.md`.
- **Current Recognition Setting:** **Schengen + Fully Funded** is the primary requirement (university rank is not a barrier). Target **all** accredited Schengen universities and research institutes (Max Planck, Fraunhofer, Helmholtz, Inria, CNRS, imec, CWI, TNO, etc.) offering fully funded M.Sc. → PhD positions across the target tracks.

## 3. Professor Outreach & Follow-Up Rules
- Follow `EMAIL_TEMPLATES/Professor_Outreach.md`, referencing **at least one specific recent paper/project** of the professor.
- Always write/send **plain text** (never pass `--md` or `--html`).
- **Explicit Approval:** Never send any email without explicit user approval. Always show the full draft (recipient, subject, body, and attachment) to the user first and wait for their explicit instruction on which emails to send and which to skip.
- **Already Applied Rule:** Do not send outreach/follow-up emails to universities/positions where the user has already applied (tracked in `applied_unis/` and `APPLY_TODO.md`).
- **Follow-up Cadence & Weekend Rule:** `try 1` → after > 3 days no reply, `try 2` (same thread) → after > 3 days, newly written `try 3`. Stop immediately if the professor replies that they have no funding, capacity, or openings. If a follow-up is due on a weekend, send on **Sunday**.
- **Single Canonical Drafts File:** Store and maintain **all** unsent outreach drafts in `EMAIL_TRACKER/Unsent_Drafts.md` (synced with `PROFESSORS/PhD_supervisors_cleaned.csv`'s `email_draft` column). Never scatter drafts across separate batch files or CSV-only columns; when a draft is sent, remove it from `EMAIL_TRACKER/Unsent_Drafts.md` and log `try 1` in `PROFESSORS/PhD_supervisors_cleaned.csv`.
- Keep `PROFESSORS/PhD_supervisors_cleaned.csv` and `UNIVERSITIES/EU_Uni.csv` synced with any new leads or `try` updates.

## 4. Gmail CLI Sandbox Invocation (Windows PowerShell)
- Set `$env:AGY_ACCOUNT = "ali.salehi.eng.98@gmail.com"` and invoke `gmail` **directly in PowerShell** (never wrap `gmail` inside a Python `subprocess` call, as child processes lose the sandbox credential proxy).
- Never run `gmail auth login`.

## 5. Git Commit Rule
- **Always commit changes** to the repository after completing workspace edits, CSV updates, or rule/template updates (use a clear Conventional Commits message).

## 6. Academic Writing & Humanizer Rule
- Whenever drafting or revising a **Statement of Purpose (SoP), Motivation Letter, Personal Statement (PS), Research Proposal (RP), Reference Letter (RL), CV/cover letter, or outreach/follow-up email**, apply all **four** humanizing layers: **`humanizer`** (`~/.agents/skills/humanizer/SKILL.md`), **`humanized-writing`** (`~/.agents/skills/humanized-writing/SKILL.md` with its matching `genres/*.md` and `scripts/style_check.py`), **`academic-humanizer`** (`~/.agents/skills/academic-humanizer/SKILL.md` — for academic claim-evidence discipline, proposal feasibility, removing em-dashes/clause-stacking/over-claiming verbs, and matching the author's voice), and **`ai-writing-signs`** (`~/.agents/skills/ai-writing-signs/SKILL.md` + `references/patterns.md` — for restoring concrete specifics, plain copulas, direct relationships, and stripping significance puffery, vague attribution, `-ing` analysis tails, formulaic endings, and 2025–2026 LLM tells) to eliminate AI tells (not-X-but-Y contrasts, forced triads, inflated claims, filler, excessive em dashes, stock AI vocabulary) and ground claims in concrete facts.
- **Post-Humanizer Detector Pass:** After humanizing, run `ai-writing-detector` (`node ~/.agents/skills/ai-writing-detector/scripts/detect.js --file <path> --context technical`) to catch any residual AI signals and refine further.
- **Burstiness & Structural Entropy:** Break uniform runs of 3+ consecutive sentences within ±4 words of each other, vary sentence openers (flag 3+ consecutive sentences starting with the same syntactic pattern), and avoid repeating the exact same paragraph template back-to-back (e.g., identical *claim → evidence → implication* ordering) — all while keeping a formal scholarly register (no fragments, rhetorical questions, or casual filler).
- **Genre Priority:** For **PS, RP, SoP, Motivation Letter, RL, and CV**, `humanized-writing`'s academic section (`genres/academic.md`, plus `genres/proposal.md` for RP and `genres/cv.md` for CV, and `--genre academic`/`proposal`/`cv` in `style_check.py`) has priority over `genres/email.md` (use `genres/email.md` only for outreach/follow-up emails).
- **Preserve all workspace rules and templates:** strictly keep the required structure, word limits, plain-text formatting, and sign-offs from `EMAIL_TEMPLATES/Professor_Outreach.md` and `RESEARCH_PROPOSALS/Guidelines.md`.
- **Tune for academic register:** keep the tone formal, precise, and scholarly — natural and human, never casual or conversational.

## 7. Application Tag Workflow (`APPLY_TODO.md`)
- `APPLY_TODO.md` holds all PhD applications **sorted by deadline month, and within each month sorted by `phd-admission-audit` Tier (Tier 1 → Tier 4) and Weighted Score (highest first)**, each with a unique `#TAG` (e.g., `#ETH-ROBOTICS-01`, `#TUDELFT-CV-1501`, `#LMU-IMPRS-01`).
- **Mandatory Todo-List Sync, Audit & Email Link Inspection:** Whenever checking inbox/emails, **always search/verify any new links found in emails** and immediately add any valid apply options, PhD positions, MSCA Doctoral Networks, or doctoral schools found in **professor/admissions email replies** or **web/LinkedIn/university searches** to `APPLY_TODO.md` (sorted by **deadline month, then Tier & Score**, with a unique `#TAG`, funding/salary/MSc notes, and link) and sync with **both `apply_links_by_deadline.csv` and `PROGRAM_RL_REQUIREMENTS.md`** (recording whether RL is `Self-Upload PDF`, `Direct Referee Email/Link`, or `Contact Info Only` + number of referees required). **Mandatory Audit on Add:** Whenever any position is added to `APPLY_TODO.md`, immediately run `phd-admission-audit` (Rule 11) and place its inline badge (`[Tier N | XX/100 | Funded: X–Y% | Verdict]`) **right next to `#TAG | Deadline | University`** on that `APPLY_TODO.md` entry so Tier-4 / Hard-Gate `Skip` targets are never mixed silently with viable `Go` / `Conditional Go` targets.
- When the user starts a conversation by mentioning an application `#TAG`, immediately read `APPLY_TODO.md`, locate that tag's details, and guide/execute the application step by step (requirements check → RP/Motivation Letter/PS drafting with `humanizer` + `humanized-writing` + `academic-humanizer` + `ai-writing-signs` + `ai-writing-detector` + LaTeX → CV/documents check → submission & status update).

## 8. Per-University Folder & `applied_unis/` Rule
- For every university application process, **create a dedicated `<University>/` folder** (and project subfolder if needed, e.g., `TU_Delft/Lab_Project/`) in the workspace root and store all application-specific files (tailored RP/Motivation Letter/PS drafts, `.tex` sources, compiled PDFs, project details, and application summaries) inside it rather than scattering them across `RESEARCH_PROPOSALS/` or `PROFILE/Personal_Statements/`.
- Once an application is submitted, move that university's folder into `applied_unis/<University>/` and mark its `#TAG` as `[x]` in `APPLY_TODO.md`.

## 9. Response Language Rule
- **Always reply in English:** Regardless of the language the user writes in, always respond in clear, concise **English** to minimize token consumption.

## 10. Per-University Discovery Protocol (3-University Batches)
- Process target universities from `UNIVERSITIES/EU_Uni.csv` in **batches of 3**.
- Never skip a university just because prior casual leads exist from `Professor_Tracker.xlsx`; use `PROFESSORS/PhD_supervisors_cleaned.csv` and Gmail history strictly to **avoid duplicate outreach** or re-emailing closed/applied leads.
- For **each** university in a batch, systematically execute all 4 steps:
  1. **Faculties & Doctoral Schools:** Identify all relevant faculties/departments (Control/EE, Mechatronics/Mechanical, Robotics/Automation, Computer Vision/CS, Medical Imaging) and doctoral schools/RTGs.
  2. **Labs & PIs:** Find all matching research groups and PIs, verify official institutional emails, active supervision/hiring status, and 2024–2026 papers/projects, and assign the matching CV track (`CV_Control`, `CV_Robotics`, `CV_Automation`, `CV_Computer_Vision`).
  3. **Open Calls & Portals:** Check university job boards, lab "Open Positions" pages, **FindAPhD**, **EURAXESS**, and country portals (e.g., AcademicTransfer) for funded M.Sc. → PhD positions and MSCA Doctoral Networks.
  4. **Sync & Commit:** Add non-duplicate PIs to `PROFESSORS/PhD_supervisors_cleaned.csv` (with `last_email_date` tracked once emailed), update `UNIVERSITIES/EU_Uni.csv`, log active open calls with `#TAG` in `APPLY_TODO.md`, `apply_links_by_deadline.csv`, and `PROGRAM_RL_REQUIREMENTS.md` (recording whether RL is self-upload PDF or direct referee submission), and commit to Git.

## 11. PhD Admission & Funding Chance Audit (`phd-admission-audit`)
- Whenever evaluating a target university/supervisor, adding a **new open PhD/MSCA/doctoral school position** to `APPLY_TODO.md`, or processing a **warm, positive, or interview-invite professor email reply**, run the **`phd-admission-audit`** skill (`.agents/skills/phd-admission-audit/SKILL.md`).
- **Baseline & Equivalency:** Use the track-matched CV (`PROFILE/CV_<Track>/CV_Ali_Salehi.pdf`), `PROFILE/Research_Background.md`, and `UNIVERSITIES/Admission_Intel/IRAN_GPA_EQUIVALENCY.md` (strictly no optimistic GPA rounding).
- **Search & Cache Intel:** Check `UNIVERSITIES/Admission_Intel/<SLUG>.md` first; if missing or stale (> 60 days), search university/program stats and **pre-admission** profiles of 3–6 current/recent PhD students in that lab, and persist the verified findings to `UNIVERSITIES/Admission_Intel/<SLUG>.md`.
- **Calibrated Output & `APPLY_TODO.md` Sync:** Report the Weighted Score (`0–100`), separate **Offer vs. Funded** probability bands, Tier (`1–4`), any **Hard Gates**, and concrete high-leverage actions (or a drop/redirect recommendation) before investing time in a full application. Whenever the target is in `APPLY_TODO.md` (or being added to it), always record/update its inline `Audit: XX/100 | Funded: X–Y% (Tier N) | Verdict | Intel: <SLUG>.md` badge directly on that entry.
