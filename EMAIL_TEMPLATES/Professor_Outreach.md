# Professor Outreach Email Template & Rules (EU — MSc to PhD)

Reference template: `EMAIL_TEMPLATES/template.txt`

## Mandatory Structure
- **Subject:** `Prospective PhD Application from Tehran Polytechnic` *(use this clean default for cold outreach; only append a specific call/topic like `Prospective PhD Application from Tehran Polytechnic: <Position Title / Topic>` when replying to a specific advertised opening)*
- **Paragraph 1 (Hook & Fit):**
  - Introduce yourself: M.Sc. graduate in Mechatronic Engineering from Amirkabir University of Technology (with a B.Sc. in Electrical Engineering – Control Systems from Isfahan University of Technology), planning to apply for a PhD at **[University / Institute]** for **[2027]** entry.
  - State alignment with the professor's research and **mention at least one specific recent paper or active project** of theirs (from their university/lab page, Google Scholar, or LinkedIn) using natural phrasing: `"My research background in [X] aligns closely with your work on [Y], and I would be keen to build on this direction in your group."` (or `"I would value your advice on whether you would consider supervising a proposal from me."`). Avoid `"your work fits my background"` and stiff closers like `"I would welcome the opportunity to..."`.
- **Paragraph 2 (Tailored Research & MSc Highlights):**
  - Select the most relevant work from your CV, M.Sc. thesis, and `PROFILE/Papers/` that directly connects to the professor's group.
  - Attach your configured CV per `GEMINI.md` Section 1 (track-matched split CV if applicable, or primary CV).
  - Keep it concise and easy to scan so busy supervisors can read it quickly without missing key points.
- **Paragraph 3 (Direct Questions & Attachment):**
  - Ask:
    1. Whether they expect to have funded PhD openings (salaried positions, project grants, MSCA, or doctoral school seats) for **[Target Intake]** entry,
    2. Whether there are specific eligibility requirements or funding routes open to international M.Sc. applicants,
    3. Any guidance on applying or shaping a competitive research proposal / motivation letter.
  - Note `My CV is attached.` on its own separate line (do not include the filename in parentheses).
  - Keep the entire email concise (~150–180 words) and easy to scan for busy supervisors without dropping any key point.
- **Sign-off:**
  - `Kind regards,`
  - `Ali Salehi`
  - `ali.salehi.eng.98@gmail.com`

## Sending & Follow-up Rules
- **Humanizer + Academic Tone:** Apply all 4 humanizing layers (`humanizer`, `humanized-writing` `genres/email.md`, `academic-humanizer`, `ai-writing-signs`) + `ai-writing-detector` when drafting or polishing emails to remove AI-sounding phrasing and clichés, while strictly preserving the mandatory 3-paragraph structure, ~150–180 word length, sign-off, and an academic, respectful register.
- **Genuine Fit & No Unsolicited Project Files:** Read the professor's work yourself and explain the connection in your own words (not an AI summary). Attach only your CV (and transcript/cover letter only if explicitly requested on the lab's "Join Us" page).
- **Plain-Text Formatting:** Always write and send emails as plain text (no italics, bold, or Markdown formatting; never pass `--md` when sending), so the 3-line sign-off preserves its exact line breaks.
- **Explicit Approval:** Never send emails automatically without explicit user approval of recipient, subject, and body.
- **Follow-up Cadence:**
  - Initial email = `try 1`.
  - After **> 3 days** with no reply: send a polite, professional reminder (replying in the same thread) and update `feedback` to `try 2`.
  - After **> 3 days** again with no reply: send a newly written reminder (not identical to `try 2`) and update `feedback` to `try 3` (and so on).
  - **Stop on Rejection / No Capacity:** Follow-ups apply **only to unanswered emails**. If a professor replies that they have no funding, capacity, or openings, mark the lead closed in `PROFESSORS/PhD_supervisors_cleaned.csv` and do not send further follow-ups.
  - **Weekend Rule:** If a follow-up is due on a weekend, schedule/send it on **Sunday**.
  - **Already Applied Rule:** Do **not** send `try 1`/`try 2` outreach or follow-up emails to universities/positions where you have already applied.

## Try 2 Reminder Template (Same Thread)
```text
Dear [Professor/Dr. LastName],

I hope this message finds you well. I am writing to kindly follow up on my earlier email regarding a prospective PhD position in your group at [University/Institute] for [Target Intake] entry.

I understand this is a busy time of year, so I would be very grateful for a brief note on whether you expect to have funded PhD openings for international M.Sc. applicants, or if there is a specific doctoral school or funding route you would recommend.

Thank you very much for your time and consideration.

Kind regards,
Ali Salehi
ali.salehi.eng.98@gmail.com
```
