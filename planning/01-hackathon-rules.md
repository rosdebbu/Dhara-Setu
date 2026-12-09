# Hackathon rules and scoring

Source: the Applicant Brief, Applicant Guide, Terms and Conditions (final 22 Nov 2026) and NDA. The PDFs are not in this repo. Details from the Data Guide are in `private/` only.

## What it is
An AI/ML **software** hackathon. No hardware. Organised by PanIIT Alumni India, powered by the Government of Odisha and Tata Power, using masked DISCOM data. Teams of 1 to 5. Free. Prize money "to be announced" and may be withheld. A prize is not a procurement or pilot.

## The six problems
1 Demand forecasting, 2 Smart meter analytics, 3 AT&C loss and theft, 4 Transformer predictive maintenance, 5 Rooftop solar, **6 Consumer grievance intelligence (ours)**.

## Scoring (100 marks, same for every problem)
| Criterion | Marks |
|---|---|
| Problem understanding and industry relevance | 15 |
| Innovation and originality | 15 |
| Technical feasibility and performance | 20 |
| Impact, scalability and commercial viability | **30** |
| Economic viability and adoption readiness | 15 |
| Security, privacy and responsible AI | 5 |

## Problem 6 statement (from the Applicant Guide)
Develop an AI-enabled system that classifies, routes and predicts resolution times for complaints from their intake details, and flags those likely to miss their response-time deadline. Success measures: classification accuracy, response-time reduction, automation percentage.

Problem-specific criteria (ten): category classification quality (average across types, rare ones included), urgency ranking and safety-critical recall, routing accuracy, safe automation rate (share handled automatically while accuracy stays at 95% or more, with the confidence threshold shown), resolution-time prediction, deadline-breach flagging, duplicate and outage-cluster detection, explainability and officer workflow, privacy and responsible use, integration and running cost (cost per 1,000 complaints).

Data (public description): masked complaints, about 956,000 rows, April 2025 to March 2026. Training April to November 2025, validation December 2025 to January 2026, hidden test February to March 2026 (intake details only; type, sub-type, status, completion time and resolving office are held back). **No complaint text.** Plus a reference file of response-time rules.

## Stage 1 (concept)
- Up to 3 problems allowed; we are doing one.
- Upload the signed NDA, a 6-slide deck per problem on the official template (PPTX or PDF), proof of eligibility.
- Feedback only. Nobody is eliminated. Does not count toward the final score.
- No late submissions.

## Stage 2 (build), 16 Dec to 3 Jan 23:59 IST
- A working prototype: a functional software application integrating a trained AI/ML model.
- Prediction file uploaded to the portal (scored automatically on the hidden test set).
- GitHub repo link (code only, never the data; public or private with organisers given read access), final deck, 3-minute demo video, short technical note.
- A 24-hour late window exists, but late teams are not eligible for the live-demo shortlist.
- Organisers may run the code on the hidden test set. A technical committee checks headline claims.
- Keep the repo unchanged until 9 Jan.

## Rules that matter
- Open to residents of India. One application per team, one team per person. No adding members after Stage 1.
- **Data:** use only for the hackathon. Never share, sell, publish. **Never put the data, or any extract or sample, in a code repository (public or private, including history) or in a public AI tool.** Only on password-protected team devices or private cloud accounts. Do not try to identify anyone. Decks and video show aggregates only. A breach means disqualification.
- Delete data and trained model files by 31 Jan 2027.
- Third-party and open-source code is allowed if you are entitled to use it. **Declare it and its licence** in the repo and technical note. AI tools are allowed but must be declared. Do not copy other teams' work.
- IP stays with the team.
- NDA: signed by every member; obligations last 2 years after the hackathon.
