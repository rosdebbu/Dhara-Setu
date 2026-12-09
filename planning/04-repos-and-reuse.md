# Projects to learn from, and traps

Checked by reading readmes and main files on 8 to 9 Dec 2026. Nothing was run. Under the Terms you may reuse third-party code only if you are entitled to, and you must **declare it and its licence**. Ideas are free; code needs a licence.

## Use (ideas or code)
| Project | Licence | Take | Trap |
|---|---|---|---|
| [SplitRabbit/nyc311-pipeline](https://github.com/SplitRabbit/nyc311-pipeline) | MIT | Time-of-day features, resolution-time model (XGBoost, log target), Streamlit pages | Its "gold" averages are computed over **all** data, including future rows (leakage). It uses complaint type and agency as inputs, which are our targets. PySpark is not needed for our small data. |
| [devsutharsystems/ai-ticket-prioritization-system](https://github.com/devsutharsystems/ai-ticket-prioritization-system) | MIT | Rules above the model, "needs human check" when confidence is under 0.6, officer correction endpoint, metrics | Its model reads text and was trained on about 200 invented sentences. Our data has no text. |
| [fuseai-fellowship/Sambodhan](https://github.com/fuseai-fellowship/Sambodhan-AI-Powered-Grievance-Redressal-System-for-Local-Governance) | MIT | Dashboard ideas: hotspots, response times, misclassification manager, admin levels | Built for Nepal, text-based, big web stack, chatbot uses an outside LLM service (never send challenge data there). |
| [egovernments/Citizen-Complaint-Resolution-System](https://github.com/egovernments/Citizen-Complaint-Resolution-System) | MIT | Idea: escalation ladder (late tickets move to a senior officer), WhatsApp chatbot channel | Huge Java platform. Take the idea, not the code. Its readme says it is used in cities in India and Africa. |
| [Bhuvanesh3602/AI-Powered-Grievance-Redressal-System](https://github.com/Bhuvanesh3602/AI-Powered-Grievance-Redressal-System) | MIT | Hotspot idea (counts per region) | Uses Gemini and coordinates. Our data has area codes, not coordinates. |
| [Mominuddin07/It-Incident-SLA-Breach-Prediction](https://github.com/Mominuddin07/It-Incident-SLA-Breach-Prediction) | none seen | Ideas only: predict deadline breach at ticket creation, risk bands, split by date | No licence, so do not copy code. |
| [AI4Bharat/Indic-TTS](https://github.com/AI4Bharat/Indic-TTS) | MIT | Odia text-to-speech for the demo call | Last updated Nov 2024. Not tested; setup effort unknown. |
| [AI4Bharat/IndicConformerASR](https://github.com/AI4Bharat/IndicConformerASR) | MIT | Odia speech-to-text (optional) | Demo only. |

## For the "how it grows" slide (not for the demo)
- [Somleng](https://github.com/somleng/somleng) (MIT): open source phone call and SMS platform. Its [case studies](https://www.somleng.org/case_studies.html) show Cambodia early warning and UNICEF programmes, **none for taking complaints**.
- [Glific](https://github.com/glific/glific) (AGPL-3.0): WhatsApp platform from India. Uses Gupshup for WhatsApp.
- [RapidPro](https://github.com/rapidpro/rapidpro) (UNICEF-backed): SMS and voice flow builder. GitHub did not recognise its licence; check before use.
- [Zammad](https://github.com/zammad/zammad) (AGPL-3.0) and [Frappe Helpdesk](https://github.com/frappe/helpdesk) (AGPL-3.0): ready-made helpdesks. AGPL can require sharing your code in more cases than MIT.

## Rejected
- [Ka1003ik/FinRoute-AI](https://github.com/Ka1003ik/FinRoute-AI): US bank complaints from text, no licence. Only lesson: test honestly once at the end, show per-class scores, try simple models first.
- [waqas-gul/Ai-Powered-Complaint-Management-System-main](https://github.com/waqas-gul/Ai-Powered-Complaint-Management-System-main): text TF-IDF Flask app, readme shows an MIT badge but no licence file.

## Other teams (look, do not copy)
Five public repos name this hackathon (see `reference/hackathon-repos.html`). None found for Problem 4.

## Full list
`reference/hackathon-repos.html` has about 490 clickable projects (80 per problem). A keyword scan of the 80 for Problem 6 found 19 with an open licence, 4 mentioning resolution time, 3 mentioning phone or WhatsApp, and none covering our whole flow.

## Declare in the Stage 2 technical note
Every project above whose code or idea is used, with its licence, and every AI tool used (including Claude).
