# Setup Todo List (New System Onboarding)

> **How to use this template:**
> Follow Steps 1–5 below to add your personal files, target EU universities, professor leads, and LaTeX templates.
> Once done, open this folder in **Antigravity / Gemini** and say:
> **`init`** (or **`Initialize my EU PhD workspace using SETUP_TODO.md`**).
> Gemini will read your files, configure all rules/templates automatically, and mark this checklist complete.

---

## Step 1: Personal Profile & Documents (`PROFILE/`)
- [x] **1.1 Fill in `PROFILE/Preferences.md`:**
  - Set your target intake (e.g., `Autumn 2027` or `Rolling 2027`), target EU countries, funding/salary requirements, whether you need Iran MSRT (Group A/B) recognition, and your target research areas/tracks.
- [x] **1.2 Fill in `PROFILE/Research_Background.md`:**
  - Add your full name, primary email (for Gmail outreach), optional academic email, M.Sc. & B.Sc. degrees/universities/GPAs, M.Sc. thesis summary, publications/manuscripts, key projects, technical stack, English score, and referees.
- [x] **1.3 Add your CV PDF(s) to `PROFILE/`:**
  - If you use **one primary CV**, place it at `PROFILE/CV_<YourName>.pdf`.
  - If you use **track-specific split CVs** (recommended when applying to 2 distinct research tracks), create `PROFILE/CV_<Track1>/CV_<YourName>.pdf` and `PROFILE/CV_<Track2>/CV_<YourName>.pdf`.
- [x] **1.4 Add Transcripts & Papers:**
  - Place `PROFILE/Transcript_MSc.pdf` and `PROFILE/Transcript_BSc.pdf` in `PROFILE/`.
  - Place your published/submitted/preprint PDFs in `PROFILE/Papers/`.
  - *(Optional)* Place any existing Motivation Letter / SoP samples in `PROFILE/Personal_Statements/` and referee notes in `PROFILE/Reference_Letters/`.

## Step 2: Target EU Universities (`UNIVERSITIES/`)
- [x] **2.1 Fill in `UNIVERSITIES/EU_Uni.csv`:**
  - Add your target EU universities / research institutes (keep the existing CSV header row). You can leave `Total Supervisors`, `Professors`, `Dr` as `0` or blank if Gemini will discover supervisors in Phase 2.
- [ ] **2.2 Update `UNIVERSITIES/EU.md` (Optional):**
  - Add any country-specific notes or MSRT-approved university lists (if applicable).

## Step 3: Professor / PI Leads (`PROFESSORS/`)
- [ ] **3.1 Fill in `PROFESSORS/PhD_supervisors_cleaned.csv` (Optional / Partial):**
  - Add any professors/PIs you already have in mind (keep the existing CSV header row).
  - If you only have names/universities/emails, fill those columns (`id,university,country,supervisor,email,research_areas`) and Gemini can verify profiles, papers, and eligibility during Phase 2.

## Step 4: LaTeX Templates (`Latex/`)
- [x] **4.1 Add your LaTeX templates to `Latex/`:**
  - Drop your own `.tex` templates (e.g., `Latex/CV/`, `Latex/RP/`, `Latex/SoP/`) into `Latex/`.

## Step 5: Gmail & Humanizer Prerequisites (On Your Machine)
- [x] **5.1 Connect Gmail in Antigravity (if using Gmail CLI for outreach):**
  - Connect your Gmail account in the Antigravity Plugins Manager (never run `gmail auth login` manually).
- [x] **5.2 Verify Node.js & Python (for `ai-writing-detector` & `style_check.py`):**
  - Ensure `node` and `python` are available on your system PATH so the 4-layer humanizer + detector checks work smoothly.

## Step 6: Run Project Initialization (`init`)
- [x] **6.1 Tell Gemini to run `init`:**
  - In chat, send: `init` (or `Initialize the project using SETUP_TODO.md`).

---

## Instructions for Gemini (When User Says `init`)

When the user asks to **`init`** / initialize this workspace:
1. **Read** `PROFILE/Preferences.md`, `PROFILE/Research_Background.md`, `UNIVERSITIES/EU_Uni.csv`, `PROFESSORS/PhD_supervisors_cleaned.csv`, and list files in `PROFILE/` and `Latex/`.
2. **Validate completeness:** If critical fields in `PROFILE/Preferences.md` or `PROFILE/Research_Background.md` are still `<placeholders>` or no CV PDF is found in `PROFILE/`, ask the user for the missing items before finalizing.
3. **Configure `GEMINI.md`:**
   - Replace `<TO BE CONFIGURED ON INIT>` in Section 1 with the exact CV path(s) found in `PROFILE/` (enforcing split-CV rule if multiple track folders exist, or primary CV if single).
   - Replace `<TO BE CONFIGURED ON INIT>` in Section 2 with the user's EU target countries and MSRT Group A/B filter setting from `PROFILE/Preferences.md`.
   - Replace `<YOUR_GMAIL_ADDRESS>` in Section 4 with the user's primary email from `PROFILE/Research_Background.md`.
4. **Configure `main.md`:**
   - Populate Section 2 (`Applicant Summary`) with the user's real name, email(s), MSc & BSc degrees/universities/GPAs, thesis title, and target intake/countries.
   - Update Section 1 (`Workspace Structure`) if they use specific CV folder names or LaTeX template folder names.
5. **Configure `EMAIL_TEMPLATES/Professor_Outreach.md` and `EMAIL_TEMPLATES/template.txt`:**
   - Update the `Subject:` line, M.Sc./B.Sc. intro sentence, sign-off (`<Full Name>`, `<Primary Email> | <Academic Email>`), and `Try 2 Reminder Template` sign-off with the user's actual details.
6. **Audit CSVs:**
   - Check `UNIVERSITIES/EU_Uni.csv` and `PROFESSORS/PhD_supervisors_cleaned.csv` for valid CSV structure and non-empty IDs.
7. **Finalize & Commit:**
   - Mark completed items in `SETUP_TODO.md` as `[x]`.
   - Initialize git (`git init`) if `.git/` does not exist, and create an initial commit (`chore: initialize EU PhD application workspace`).
   - Summarize what was configured and ask the user which phase/task they want to start next (e.g., Phase 1 university discovery, Phase 2 supervisor discovery, or Phase 3 outreach drafts).
