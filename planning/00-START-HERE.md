# Start here

Last updated: 2026-12-09

## One-paragraph summary
We are entering the **Odisha Energy Innovation Hackathon 2027** (AI/ML, software only, teams of 1 to 5, free). We chose **Problem 6: Consumer Grievance Intelligence**: from a complaint's intake details, predict what it is about, which office should handle it and how long it will take, and flag complaints likely to miss their deadline. Our idea, **Dhara-Setu**, wraps this in a simple flow for the public: a phone call plus WhatsApp, no app or website. Behind it is an AI "complaint control desk" for staff.

## Key dates (IST)
| Date | What |
|---|---|
| **15 Dec 2026, 23:59** | Stage 1 closes: register, signed NDA, 6-slide deck on the official template |
| 16 Dec 2026 | Stage 2 (build) starts |
| by 18 Dec | Jury feedback on Stage 1 (feedback only, nobody is eliminated) |
| **3 Jan 2027, 23:59** | Stage 2 closes: repo link, prediction file, final deck, 3-minute video, technical note |
| 4 to 5 Jan | Live online demos for shortlisted teams |
| by 6 Jan | Winners announced |
| 9 Jan | Felicitation, PanIIT Odisha Summit, Bhubaneswar |
| 31 Jan 2027 | Delete all challenge data and trained model files |

## The idea in five lines
1. A person calls (any phone, even a button phone). Danger (fallen wire, fire, spark, shock) goes straight to a human.
2. The call checks for a known area outage, then uses a keypad menu and safe self-checks.
3. If it is not solved, a ticket is made. WhatsApp (or SMS) can ask for a photo or video, only if safe. After repair it asks "Is it fixed?" and for a rating from 1 to 5.
4. The AI brain groups complaints from the same area, predicts type, office and time needed, applies safety rules and counts down to the deadline. Late tickets go to a senior officer.
5. Staff see the ticket, approve or correct the AI, send help and close. A separate manager dashboard shows hotspots, late tickets and ratings.

Pictures: `images/architecture.png` and `images/screens.png`. They still show the old title "Odisha Power Complaint Assistant" and do not yet show Storm Mode or the forecast.

## What is judged for Problem 6 (the real focus)
The core is the **control desk**, not the phone flow. Ten judged parts: complaint type, danger caught, right office, safe automation, time to resolve, missed-deadline warning, duplicates and outage groups, explanation and officer control, privacy, link and cost. See `03-design.md`.

## Where we are
- Problem 6 chosen. Working name Dhara-Setu (see decisions).
- Research and design done at idea level. No code written, no data loaded, no slides drafted yet.
- Next: draft the 6-slide Stage 1 deck, get the NDA signed by every member and the eligibility proof ready, register before 15 Dec.

## What to do next (in order)
1. Register on the portal. Each member signs the NDA (one PDF under 5 MB). Eligibility proof PDF under 5 MB (no Aadhaar or PAN).
2. Draft the 6 slides: problem and who it affects; AI approach and data; what is new; impact with assumptions; how we build and test; privacy and explainability; business case (who pays, cash flow, ROI, payback, MVP cost).
3. After 16 Dec: build the minimum (see `03-design.md`).

## Warnings
- **Handing over a laptop:** if the challenge data or trained model files are on a laptop, delete them before it goes to anyone who is not a signed team member. Data may only sit on password-protected team devices.
- Never paste challenge data into any AI chat.
- Several statements in earlier chats were unverified. See `02-odisha-research.md`.
