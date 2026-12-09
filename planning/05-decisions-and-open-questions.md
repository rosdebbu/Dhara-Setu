# Decisions and open questions

## Decided
| Date | Decision | Why |
|---|---|---|
| 2026-12-08 | Take **Problem 6** (complaints) | The user chose it; matches the 2026 outage protests and the regulator's concerns |
| 2026-12-08 | Core product is an AI **control desk** for staff; the public gets a **phone call plus WhatsApp**, no app or website | Problem 6's ten judged parts reward the control desk; the user wants no app for the public |
| 2026-12-08 | Mix ideas from NYC 311 (time model), ticket-priority (rules and human check), Sambodhan (dashboard ideas), government CCRS (escalation) | See `04-repos-and-reuse.md` |
| 2026-12-08 | Keypad menu for the caller, safe self-checks, then optional photo or video by WhatsApp | The user's own idea |
| 2026-12-09 | Add feedback after repair ("Is it fixed? Rate 1 to 5", "No" reopens) and a separate manager dashboard | The user's request |
| 2026-12-09 | Project and repo name **Dhara-Setu** (Dhara = flow or current, Setu = bridge) | The user created the repo with this name |
| 2026-12-09 | Repo is private and holds planning notes only; no challenge data ever | NDA and Terms |

## Open questions
- Does anyone in the team know Python? (Needed for the prediction file.) Team size and who is who?
- Is the name final? It has not been searched for clashes with existing products.
- Is outside data (for example weather or holidays) allowed for Problem 6? It is allowed for Problem 1; check the Guide or ask `paniit.bbsr@paniit.org`.
- Is the next-day forecast worth the time compared with the core prediction file?
- Real numbers for the business case: telephony and WhatsApp message costs, savings, payback.
- Which laptop will hold the data, and is it password-protected and used only by signed team members?

## Corrections to earlier chat advice
- The 2025 OERC compensation rule is a **draft**.
- Video triage is not a world first; it is sold commercially elsewhere.
- "Most problems need no engineer" has no evidence behind it. Do not claim it.

## Chat summary (how we got here)
1. Learned what the hackathon is: software AI/ML, six problems, two stages.
2. Searched GitHub for similar projects; built a 494-project list (`reference/hackathon-repos.html`).
3. Researched what Odisha needs most: power cuts and complaints felt ignored come first.
4. Compared all six problems; the user settled on Problem 6.
5. Designed the phone and WhatsApp flow with the user, then matched it to Problem 6's ten judged parts.
6. Reviewed outside projects and worldwide tools; drew the architecture and screens pictures.
7. Suggested extra ideas for keypad and smartphone users, and Storm Mode for low staff.
8. Honest view: strong story, realistic shot at the top group; winning depends on the model score, a working demo and the business case. No promise.
