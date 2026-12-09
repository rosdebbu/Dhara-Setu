# Design

![Architecture](images/architecture.png)
![Screens](images/screens.png)

## The flow
```
1. Person calls. Odia, Hindi or English.
2. "Fallen wire, fire, spark, shock? Press 9" -> human at once
3. Known outage in this area? -> tell caller, add to that ticket
4. Keypad menu -> questions -> safe self-checks
5. Solved? close.  Not solved? ticket number
6. AI brain: group, predict, apply safety rules, deadline countdown
7. WhatsApp (SMS if no WhatsApp): optional photo or video, only if safe
8. Staff screen: see, approve or correct, send help, close
9. After repair: "Is it fixed? Yes/No", rate 1 to 5. "No" reopens the ticket
10. Manager dashboard: hotspots, late tickets, ratings
```
Safe self-checks must never ask anyone to touch wires, the pole, or the inside of a meter. Only things like "do your neighbours have power?" and "is your main switch down, with dry hands and no burning smell?". Never ask for video in a danger case. The ticket never waits for a photo or video.

## The AI brain (what we actually train and score)
- Predict complaint type, office and hours to resolve from intake details only (channel, time, area, rural/urban, tariff category).
- Add features such as "how many complaints came from the same area in the last hour".
- Group same-area, same-time complaints into one outage job.
- Safety rules sit above the model. If the model is unsure, a human checks.
- Predict deadline risk by comparing predicted hours with the official response-time rules.
- Show a plain reason for each decision. Officers can override, and the override feeds back.
- In the real flow the keypad answer gives the type, so the model **double-checks** the label (agents often pick the wrong one).

## Mapping to the ten judged parts
| Judged part | Our answer | Risk |
|---|---|---|
| Complaint type | Model, rare types included | Medium: little signal |
| Danger caught | Safety rules, Press 9, tuned threshold | **High**: no text, emergencies are rare |
| Right office | Model and rules | Medium: almost all go to one office |
| Safe automation | Auto-handle only above a confidence threshold with 95% accuracy | Low |
| Time to resolve | Time model | Medium |
| Missed-deadline warning | Predicted time vs official limit | Medium |
| Duplicates and outage groups | Same area and hour grouping | **Low: our strongest part** |
| Explanation and officer control | Staff screen, reasons, correct button | Low |
| Privacy | Masked data only, can run on the utility's own servers | Low |
| Link and cost | Cost per 1,000 complaints, simple integration | Medium: needs honest figures |

## Extra ideas (design only; not scored by the data)
- **Neighbour check:** after repair, call or message three homes in the area: "Is power back? 1 Yes, 2 No". Stops tickets being closed while homes are still dark.
- **We call you first:** when an area fails, call or SMS everyone there so fewer people call.
- **Medical priority:** homes with a patient on a medical machine register once and are served earlier (needs registration and checking).
- **Anyone can report danger:** a passer-by can report a fallen wire without a consumer number, sharing a WhatsApp location pin.
- **Keypad phones:** missed call and call-back (no waiting on hold), record a voice complaint in Odia, we call first, neighbour check.
- **Smartphones:** location pin, picture guide for the safe main-switch check, "status" message, meter photo for bill disputes.
- **Storm Mode (staff are few):** group complaints, order by danger then medical homes then number of homes then age, answer repeat callers automatically, warn the supervisor which jobs will miss the deadline, give honest waiting times ("not known yet" if unknown).
- **Next-day forecast:** predict complaint volume per section from past complaints so staff can be planned. Can be built and measured from the data. Check first whether outside data such as weather is allowed for Problem 6.
- AI must never: mark a danger report false, close a physical-problem ticket by itself, or tell anyone to touch wires or the meter.

## Minimum to build (Stage 2)
1. Data preparation and features.
2. Model plus the **prediction file** (type, office, optional hours).
3. Outage grouping, safe-automation threshold, deadline flag.
4. One simple Streamlit staff screen with reasons and a correct button, plus the manager view.
5. A **simulated** phone and WhatsApp flow on screen (real telephony costs money). Odia voice prompts from Indic-TTS if time allows.
6. Neighbour check and forecast only if the above is finished.

Do **not** build: a citizen website or app, a chatbot on complaint text (no text exists), photo or spark detection (no training images), route planning (no team locations), Docker, AWS or Spark.

## What is demo vs real
Phone, WhatsApp and video upload are simulated in the demo. Model, grouping, rules and staff screen are real. Demo and video must use **made-up complaints**, not real rows.

## Business case ingredients (still to calculate honestly)
Who pays (the DISCOMs), cost per 1,000 complaints (telephony, WhatsApp messages, hosting), savings (fewer unnecessary visits, fewer compensation payments if the draft rule is adopted, staff hours), payback, MVP cost. Label every assumption. Do not invent a percentage of "problems solved without an engineer".
