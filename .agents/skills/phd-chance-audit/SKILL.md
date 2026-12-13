---
name: phd-chance-audit
description: Use when evaluating realistic PhD admission and funding chances for a specific university, CDT, or supervisor, or when auditing a CV against admitted lab peers, university stats, and supervisor emails/talks.
---

# PhD Chance Audit (No-Mercy Realistic Evaluation)

## Overview

Evaluate an applicant's **true** admission and funding odds for a specific university, CDT, or PhD supervisor—without optimism bias, grade-inflation sympathy, or generic encouragement. Compare the applicant's actual CV and background against **real university/CDT statistics**, **profiles of current/past PhD students in that exact lab**, and **actual supervisor emails/talks**, then output a calibrated probability band and concrete, high-leverage actions to raise the odds (or a blunt recommendation to drop the target).

## Core Principles

1. **No Mercy, Evidence Only:** Never round up borderline stats or assume "holistic review" will rescue a hard gate. State exact gaps (e.g., MSc thesis/grade conversion, missing 1st-author venue, language/visa/funding eligibility, or unaligned lab background).
2. **Separate Offer/Position Odds from Funding Odds:** In the EU, salaried PhD positions (e.g., TV-L E13 in Germany, Dutch PhD employee contracts, MSCA Doctoral Networks, FWO/FNRS/SNSF) bundle admission and salary, whereas doctoral schools or individual professors may admit a candidate subject to winning an external fellowship. Always score **both** admission/interview odds and funding odds separately.
3. **Lab Peers (Pre-Admission Snapshot) > University Averages:** University-wide acceptance rates hide huge variance. The strongest signal of who gets accepted is **who got admitted to that supervisor's lab**—specifically their **CV/resume *at the time of admission*** (before joining the lab: prior degrees, pre-PhD papers, pre-PhD awards/competitions, and internships), **not** papers/awards earned *during* the PhD.
4. **Search and Store:** Never rely on memory for university stats or lab members. Search live, verify sources, and persist findings to `UNIVERSITIES/Admission_Intel/<UNI_OR_LAB_SLUG>.md` so future audits reuse and update cached intel.
5. **Never Fabricate:** If a stat, GPA conversion, or lab member's prior degree cannot be verified, mark it `UNVERIFIED` and explain how that uncertainty widens the probability band.

---

## Workflow

### Step 1: Load Applicant Baseline (Track-Matched)
Before evaluating any target:
1. Identify the relevant research track (if the applicant uses split/track-specific CVs in `PROFILE/CV_<Track>/`, read **only** the matching CV; otherwise read the applicant's primary CV in `PROFILE/`).
2. Read `PROFILE/Research_Background.md`, `PROFILE/Preferences.md`, and the target's entry in `APPLY_TODO.md` (if present).
3. Extract hard facts:
   - Highest degree (MSc + BSc) & institution tier (QS/national tier, thesis quality)
   - Raw GPA (MSc and BSc) + conservative target-country / ECTS grade conversion (do not cherry-pick optimistic scales)
   - Publications (count, 1st-author vs. co-author, peer-reviewed journal/conference vs. preprint/under-review, exact venue tier)
   - Technical stack & domain overlap with the target lab
   - English/language test status (met / expired / pending) and visa/mobility constraints (e.g., MSCA mobility rule)

### Step 2: Check Supervisor Email & Talk History
Inspect `PROFESSORS/PhD_supervisors_cleaned.csv`, `EMAIL_TRACKER/`, `emails.md`, and (if requested) Gmail threads for this supervisor/university:
- **Email status:** Cold / `try 1` / `try 2` / `try 3` / Replied / Ghosted.
- **Signal strength:**
  - *Strong PI Backing:* Interviewed/talked, offered to co-develop RP or nominate for funding.
  - *Warm / Neutral:* Replied "interesting profile, apply formally" (often polite boilerplate — treat cautiously unless they offered a call or RP feedback).
  - *Cold / No Reply / No Funding:* Zero PI endorsement; application goes into the general pool.
- **Talk / Interview Notes:** Record any specific concerns, topic pivots, or expectations the supervisor mentioned during calls or emails.

### Step 3: Search & Store University Stats + Lab Member Backgrounds
Check if `UNIVERSITIES/Admission_Intel/<SLUG>.md` already exists and is recent (< 60 days). If missing or stale, run web searches and **write/update** the file.

Gather and store:
1. **University & Program / Doctoral School Stats:**
   - Minimum degree & GPA/ECTS requirement (e.g., MSc required, minimum grade/classification, thesis requirement).
   - International funding mechanism & rules (e.g., salaried employment contract vs. fellowship, Horizon/MSCA mobility rule, DFG/NWO/FWO/SNSF/national grants, tuition/semester fee structure).
   - Program/doctoral school cohort size, application volume, or acceptance rate (if published).
2. **Supervisor & Lab Peer Audit (Critical — Pre-Admission Baseline Only):**
   - Find the supervisor's lab page, Google Scholar, and current/recent PhD students (search `"<Supervisor Name>" "<University>" PhD student`, lab `People` page).
   - For **3–6 recent/current PhD students** in that group, **search LinkedIn** (`"<Student Name>" "<University>" LinkedIn` / `site:linkedin.com/in`) and Google Scholar/ORCID to reconstruct their **profile *before* joining the lab** (filter out all papers, grants, and awards dated *after* their PhD start year):
     - Prior degree(s) & institution tier (BSc vs. MSc, and from which universities)
     - **Pre-PhD** publications/preprints (count & venue tier dated $\le$ PhD start year)
     - **Pre-PhD** awards, competitions, scholarships, and research/industry experience (before admission)
   - Note the supervisor's recent grant funding (e.g., EPSRC, Wellcome, MRC, Horizon, industry) and whether they appear to be actively recruiting.

Save to `UNIVERSITIES/Admission_Intel/<SLUG>.md` using this structure:
```markdown
# <University> — <Supervisor / CDT / Department>
Last Updated: YYYY-MM-DD

## Program & Funding Gates
- Minimum Degree / GPA: ...
- Direct BSc Policy: ...
- International Funding Mechanism & Cap: ...
- Published Stats (if any): ...
- Sources: [links]

## Supervisor & Lab Profile
- PI: ...
- Active Grants / Recent Focus (2024–2026): ...
- Admitted PhD Student Benchmarks (Pre-Admission Profiles, 3–6 peers):
  1. <Name> (PhD start: YYYY) — Pre-PhD Degrees: <BSc/MSc & Uni>, Pre-PhD Papers: <count/tier ≤ YYYY>, Pre-PhD Awards/Exp: <awards/internships before YYYY>, Source: <LinkedIn/Lab/Scholar link>
- Sources: [links]
```

### Step 4: No-Mercy Scoring & Chance Measurement
Evaluate 6 dimensions explicitly against the gathered evidence:

| Dimension | Weight | What to Audit Strictly |
| :--- | :--- | :--- |
| 1. Hard Gates & Degree/GPA | Gate / 20% | MSc & thesis requirement; converted GPA/ECTS vs. Uni threshold; English score |
| 2. Research & Publications | 25% | 1st-author vs. co-author; venue quality vs. admitted lab peers |
| 3. Domain & Technical Fit | 20% | Exact overlap with PI's 2024–2026 papers & lab methods |
| 4. PI Backing (Emails & Talks) | 20% | Cold pool vs. boilerplate reply vs. interview/nomination |
| 5. Funding Reality | 15% | Salaried contract availability, fellowship competition, MSCA/grant odds |

**Hard-Gate Rule:** If a mandatory requirement is missed (e.g., missing required MSc degree/credits, GPA below hard cutoff, zero funding available, or failed mobility rule), cap the **Realistic Funded Chance** at `< 5%` regardless of other strengths, and flag it as a **Hard Gate**.

Assign calibrated probability bands:
- **High Confidence (65%+):** All gates cleared, PI actively backing/nominating, CV matches or beats current lab peers, funding route clear.
- **Strong Match (45–65%):** Gates cleared, solid PI interest or strong peer parity, main risk is cohort competition.
- **Realistic Target (25–45%):** Competitive on research fit, but facing 1–2 real handicaps (e.g., cold PI, GPA conversion gap, or competitive national fellowship).
- **Competitive Longshot (10–25%):** Multiple handicaps (e.g., borderline GPA + no PI backing + low acceptance rate); needs a standout differentiator (e.g., exceptional RP or pre-deadline paper/talk).
- **Reach / Hard-Gate Risk (<10%):** Below peer baseline or blocked by funding/degree gate; do not prioritize without a structural fix.

### Step 5: Actionable Plan to Increase Chances
Do **not** give generic advice like "write a good SoP." Give **specific, ranked interventions** tied to the gaps found:
- **Research Proposal (RP) / Motivation Letter Leverage:** Does a strong, technical RP or Motivation Letter actually move the needle here? If yes, specify *exactly* what it must prove (e.g., propose a concrete methodology extending PI's 2025 paper X, include preliminary feasibility/baselines, highlight MSc thesis depth).
- **PI Engagement:** Exact next move based on email/talk state (e.g., send a 1-page technical pitch before formal submission to convert a neutral reply into a 15-min call; if ghosted after `try 3`, switch PI or treat as cold).
- **Artifact / Credibility Boosters:** Concrete items achievable before deadline (e.g., push under-review manuscript to arXiv/bioRxiv with DOI, publish clean GitHub repo with benchmarks, get a referee to explicitly address GPA or research independence in RL).
- **Drop / Redirect Verdict:** If ROI is poor, explicitly say so and point to a better-fit route/PI at the same or peer university.

---

## Output Format

Present the audit in this exact structure:

```markdown
## No-Mercy Chance Audit: <University> — <Program / Supervisor>

### 1. Verdict & Probability
- **Offer Chance:** XX–XX% (<Tier>)
- **Funded Chance:** XX–XX% (<Tier>)
- **Primary Bottleneck:** <1-sentence blunt diagnosis>
- **Hard Gates:** <None | List exact blockers>

### 2. Evidence Scorecard (You vs. Lab Peers & Uni Stats)
| Axis | Your Reality | Uni / Lab Peer Baseline | Verdict |
| :--- | :--- | :--- | :--- |
| Degree & GPA | ... | ... | ... |
| Publications | ... | ... | ... |
| Technical/Domain Fit | ... | ... | ... |
| PI Backing (Email/Talk) | ... | ... | ... |
| Funding Eligibility | ... | ... | ... |

### 3. Lab & University Intel (Cached to `UNIVERSITIES/Admission_Intel/<SLUG>.md`)
- Key stats & admitted peer summary with sources.

### 4. How to Increase Your Chances (Ranked by Impact)
1. **[Highest Impact]** ...
2. **[Medium Impact]** ...
3. **[Before Submitting]** ...

### 5. Worth Applying?
<Blunt Go / Conditional Go / Skip recommendation>
```
