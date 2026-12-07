# Arabic-Clinically-Integrated-Obesity-mHealth-Application-

Live prototype: https://maytham-altaan.github.io/Arabic-Clinically-Integrated-Obesity-mHealth-Application-/

## Interactive dashboard prototype

`dashboard/index.html` is a self-contained, clickable prototype built from **Blueprint v1.2 (October 2026)**. Open it in any browser; it needs no build step.

Every visit starts with a choice: **Patient (المستخدم)** or **Supervisor (المشرف)**.

### Patient app (Arabic)
1. **Registration in four steps:** name, sex, age, height, weight and activity level; comorbidities, past medical and surgical history and a safety screen; current medicines (anti-obesity and others, Iraqi brand-name search); target weight set by the patient or requested from the supervisor.
2. **Home:** calorie target behind the safety gate, today's calories eaten and burned, BMI, target progress, weekly activity minutes, weight logging.
3. **Food:** calorie calculator with Iraqi example foods, portions and meals (example values, not validated).
4. **Activity:** activities with estimated calories for the patient's weight (MET × 3.5 × kg ÷ 200 per minute) and minutes toward 150 per week.
5. **Medicines, notifications and profile:** messages from the care team appear on the page the supervisor chose and in the notifications list.

### v1.3 review changes (Daily Summary update, 6 December 2026)
- **Daily summary:** "End-of-day summary" by default, or "Log each meal"; switch any time and meal entries appear in the summary without re-entry. Two prompts ("What did you eat today?" with familiar portions, "How active were you today?" or skip) and "Save summary".
- **Nutrition results:** calories, protein, total carbohydrates, fiber and total sugars (sugars are part of carbohydrates), added sugars only when known. Unknown portions or foods under review show "Incomplete estimate", never zero.
- **Neutral colour cues:** green "Within goal" or amber "Above goal" only with a complete log and a supervisor-approved calorie budget; "Below goal" is neutral.
- **Goals:** BMI is shown at onboarding; participants can continue without a goal or calorie budget. No automatic weight-loss target below BMI 25 (maintenance or care-team review instead). Patient-proposed goals and calorie budgets need supervisor approval.
- **Weekly weight card** with neutral trend wording and "No entry" rather than "non-adherent"; one evening reminder at a chosen time with an off switch.
- **Daily side-effect and symptom log** (hair loss, headache, tiredness, nausea and more) with the patient's suspected source: the diet, a specific medicine, or not sure; severity, onset and how the medicine is being taken. Severe entries show urgent advice and go to the pharmacist as priority. No cause is assumed.
- **Daily-life barriers** in the summary (work shift, social events, stress, sleep, cost of healthy food and others) for the pharmacist to discuss.
- **Lab results entered by the patient** (lipid profile, vitamin D, iron, ferritin, haemoglobin, HbA1c, fasting glucose, B12, TSH or other) with unit, date and optional report photo; self-reported until the pharmacist verifies them; no automatic interpretation.
- Optional known iron / vitamin D deficiency with "Unknown".
- **Medicine doses:** taken, missed or not sure, with optional reasons; missed doses because of side effects go to the pharmacist; no entry is never treated as missed.
- **Arabic/English switch** in the patient app that keeps unsaved input.
- **Fixes:** weight-change flag names the interval; severe asymptomatic BP says to contact a professional now; research histogram now matches the ≥70% count; medicine rules list no longer clips on phones; BMI tool separates trial eligibility from the clinical goal.

### Supervisor
| View | What it shows |
|---|---|
| Dashboard | Safety items, service window, gate holds, pilot adherence and the live demo patient's day |
| Patients | The demo patient's profile, history, target weight (set or update), today's food and activity, a full activity feed and a notification composer that targets a page of the patient app; plus synthetic patients |
| Care queue | Safety items sorted by level with working-hour deadlines; new medicines and target requests from the demo patient appear here |
| Medicines | Verify each medicine; insulin/sulfonylurea withhold the calorie target until released, GLP-1 sets caution; follow-up by class (proposed for Blueprint v1.3) |
| BMI, Rules, Research, Data & privacy | BMI tool, proposed safety rules, simulated pilot cohort, food provenance and role-based access |

**Demo limits:** entries are stored in the browser (localStorage), not on a server. A Patient tab and a Supervisor tab in the same browser update each other live; different devices do not share data. The real system needs a secure backend with individual accounts and two-step verification on the approved study server (Blueprint §10.5). Every threshold is a proposed prototype rule pending clinical-expert panel review and JEPeM/USM ethics approval.
