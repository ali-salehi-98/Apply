# EU PhD Applications Master Project (`main.md`)

## 1. Workspace Structure
```
EU_PhD_Template/
├── SETUP_TODO.md                   # Step-by-step setup & `init` checklist for new applicant
├── GEMINI.md                       # Always-on workspace rules
├── APPLY_TODO.md                   # Deadlines & #TAG application tracker
├── apply_links_by_deadline.csv     # Structured deadline tracker synced with APPLY_TODO.md
├── PROFILE/
│   ├── CV_Control/                 # Track CV: Control & Mechatronics
│   ├── CV_Robotics/                # Track CV: Robotics & Visual Servoing
│   ├── CV_Automation/              # Track CV: Industrial Automation
│   ├── CV_Computer_Vision/         # Track CV: Applied Computer Vision
│   ├── Transcript_MSc.pdf          # MSc transcript
│   ├── Transcript_BSc.pdf          # BSc transcript
│   ├── Research_Background.md      # Applicant degrees, GPAs, thesis, papers, skills, referees
│   ├── Preferences.md              # Target EU countries, research areas, funding, MSRT preference
│   ├── Personal_Statements/        # Reusable base statements / cover letters
│   ├── Reference_Letters/          # Referee notes & letter templates
│   └── Papers/                     # Published / submitted / preprint PDFs
├── EMAIL_TEMPLATES/
│   ├── Professor_Outreach.md       # Outreach & follow-up rules + try 2 template
│   └── template.txt                # Plain-text outreach example/skeleton
├── UNIVERSITIES/
│   ├── EU.md                       # Country-by-country EU PhD notes & recognition rules
│   ├── EU_Uni.csv                  # Target EU universities, doctoral schools & funding status
│   └── Admission_Intel/            # Cached lab peer & university stats from phd-admission-audit
├── PROFESSORS/
│   └── PhD_supervisors_cleaned.csv # Verified PI leads, papers, email drafts & outreach status
├── RESEARCH_PROPOSALS/
│   └── Guidelines.md               # Baseline RP & Motivation Letter / SoP guidelines (50/30/20 rule)
├── EMAIL_TRACKER/
│   ├── Unsent_Drafts.md            # Single canonical store for unsent outreach drafts
│   └── Gmail_Feedback_Summary.md   # Summary of replies & follow-up dates
├── Latex/                          # User-provided LaTeX templates (CV, RP, SoP/Motivation Letter)
├── applied_unis/                   # Submitted university folders moved here after submission
└── main.md
```

---

## 2. Applicant Summary
- **Applicant:** **Ali Salehi** (`ali.salehi.eng.98@gmail.com`)
- **MSc Degree:** M.Sc. in Mechatronic Engineering, Amirkabir University of Technology (AUT), Sep. 2022 – Sep. 2025, **GPA:** `15.93 / 20.00` (Core: `16.19 / 20.00`) | **Thesis:** *Modeling and Control of a Tracking Platform with Object Detection Capability*
- **BSc Degree:** B.Sc. in Electrical Engineering (Control Systems), Isfahan University of Technology (IUT), Sep. 2017 – Feb. 2022, **GPA:** `14.95 / 20.00` (Specialized: `16.84 / 20.00`)
- **Target:** **MSc → PhD** (salaried PhD positions, doctoral schools, MSCA Doctoral Networks, or funded fellowships) across Europe (`UNIVERSITIES/EU_Uni.csv` — 15 countries + top EU research institutes) for **2027** (Spring/Summer 2027 project starts and Oct. 2027 intakes), **fully funded** (salary/stipend + tuition covered/waived).
- **EU Grade / Recognition Notes:** Prefer MSRT 2027 Group A/B universities in `UNIVERSITIES/EU_Uni.csv` plus top EU institutes (Max Planck, Fraunhofer, Helmholtz, Inria, CNRS, imec); IELTS planned in ~2–3 months.

---

## 3. Mandatory Step-by-Step Workflow

### Phase 1: EU University & Doctoral Programme Discovery (`UNIVERSITIES/`)
1. Identify EU universities, research institutes (e.g., Max Planck, Helmholtz, Inria, Fraunhofer, imec, CNRS, etc.), and MSCA/national doctoral networks offering **fully funded MSc → PhD** positions in the target areas (`PROFILE/Preferences.md`).
2. Record/maintain them in `UNIVERSITIES/EU_Uni.csv` (including `Country`, `Total Supervisors`, `Professors`, `Dr`, `Department / Doctoral School / Route`, `MSc Requirement & Equivalence`, `Funding / Salary Available`, `Key Deadlines`, `Relevant Research Areas`) and `UNIVERSITIES/EU.md`.
3. Cross-check against `PROFESSORS/PhD_supervisors_cleaned.csv` (`msc_eligibility`, `funding_notes`, and `entry_rule_evidence`).

### Phase 2: Supervisor Discovery & Verification (`PROFESSORS/`)
For each target university/institute in `UNIVERSITIES/EU_Uni.csv`:
1. Search official university/institute staff pages, lab/group pages, LinkedIn, and Google Scholar for PIs aligned with `PROFILE/Preferences.md`.
2. Verify official institutional email, active supervision/hiring status, and recent papers/projects (last 2–3 years).
3. Add non-duplicate leads to `PROFESSORS/PhD_supervisors_cleaned.csv` (fill `university`, `country`, `supervisor`, `research_areas`, `email`, `official_profile_url`, `relevant_papers_projects`).

### Phase 3: Personalized Professor Outreach (`EMAIL_TEMPLATES/` & `EMAIL_TRACKER/`)
1. **CV Attachment Rule:** Attach the configured CV from `GEMINI.md` Section 1 (track-matched split CV if configured, or primary CV).
2. Research the professor and pick **at least one specific recent paper/project** connecting to the applicant's MSc thesis, `PROFILE/Papers/`, and technical skills.
3. Follow `EMAIL_TEMPLATES/Professor_Outreach.md`: concise (~150–180 words), academic, easy to scan, plain text, no key point missing.
4. **Follow-up Cadence & Weekend Rule:**
   - Initial outreach = `try 1`.
   - If **> 3 days** pass with no reply, send a polite, professional reminder (`try 2`, same thread).
   - If **> 3 days** pass again with no reply, send a newly written reminder (`try 3`).
   - **Stop on Rejection / No Capacity:** If a professor replies that they have no funding/openings, mark the lead closed and stop.
   - **Weekend Rule:** If a follow-up falls on a weekend, send it on **Sunday**.
5. **Never** send without explicit user approval. Store all unsent outreach drafts in `EMAIL_TRACKER/Unsent_Drafts.md` (synced with `PROFESSORS/PhD_supervisors_cleaned.csv`), remove entries once sent, and sync all sent/replies into `feedback` in `PROFESSORS/PhD_supervisors_cleaned.csv` and `EMAIL_TRACKER/Gmail_Feedback_Summary.md`.

### Phase 4: Research Proposals, Motivation Letters & LaTeX (`RESEARCH_PROPOSALS/`, `Latex/`)
1. Maintain all application links sorted by deadline in `apply_links_by_deadline.csv` and `APPLY_TODO.md`.
2. **Per-University Rule:** When writing an RP, Motivation Letter, SoP, or PS for a specific application, **always follow that university/programme's official guidelines if they exist**; if none exist, use the baseline guidelines in `RESEARCH_PROPOSALS/Guidelines.md` (including the 50/30/20 RP Design Rule).
3. **Humanize & Detector Pass:** Apply all 4 humanizing layers (`humanizer`, `humanized-writing`, `academic-humanizer`, `ai-writing-signs`) and run `ai-writing-detector` before finalizing.
4. **LaTeX Template:** Format and deliver the final document using the applicant's LaTeX templates in `Latex/`.
