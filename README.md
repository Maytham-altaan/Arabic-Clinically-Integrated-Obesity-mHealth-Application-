# Arabic-Clinically-Integrated-Obesity-mHealth-Application-

Live prototype: https://maytham-altaan.github.io/Arabic-Clinically-Integrated-Obesity-mHealth-Application-/

## Interactive dashboard prototype

`dashboard/index.html` is a self-contained, clickable prototype built from **Blueprint v1.2 (October 2026)**. Open it in any browser; it needs no build step.

| View | What it shows |
|---|---|
| Sign-in (demo) | Choose a role. Clinical pharmacist: Overview, Care queue, Medicines, BMI, Safety rules. Supervisor / PI: Research, BMI, Safety rules, Data & privacy (coded data only). Demo only, not real authentication |
| Overview | The participant's Arabic app screen (with BMI and first weight-loss goal) beside the pharmacist's priorities and the participant's BMI position |
| BMI | Body mass index calculator: WHO category, healthy weight range for height, 5% and 10% targets, waist-circumference risk, RCT BMI/age check, source label and a 12-week trend |
| Care queue | Asynchronous tele-support items sorted by safety level, with deadlines counted in staffed working time (Sun–Thu 09:00–17:00 Baghdad), source-labelled clinical values and an audit trail |
| Medicines | Participant enters medicines on the phone (Iraqi brand-name search, class filled automatically, dose, frequency, time, optional box photo). Pharmacist verifies each one; the class sets follow-up and the calorie-target gate (insulin/sulfonylurea withheld, GLP-1 caution). Proposed for Blueprint v1.3 |
| Safety rules | Live calorie-target gate (exclusions, cautions, 1,200/1,500 kcal floors), BP red-flag and weight-change rules from §10.1 and §10.3 |
| Research | Simulated Phase II pilot: active days, engaged weeks, ≥70% adherence, retention, SUS, and the RCT endpoints |
| Data & privacy | Food-composition source hierarchy and provenance, role-based access, security controls, tele-support staffing and the support week |

All records are synthetic. Every threshold is a proposed prototype rule pending clinical-expert panel review and JEPeM/USM ethics approval. The energy equation (Mifflin–St Jeor) is a placeholder for the panel to confirm.
