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

### Supervisor
| View | What it shows |
|---|---|
| Dashboard | Safety items, service window, gate holds, pilot adherence and the live demo patient's day |
| Patients | The demo patient's profile, history, target weight (set or update), today's food and activity, a full activity feed and a notification composer that targets a page of the patient app; plus synthetic patients |
| Care queue | Safety items sorted by level with working-hour deadlines; new medicines and target requests from the demo patient appear here |
| Medicines | Verify each medicine; insulin/sulfonylurea withhold the calorie target until released, GLP-1 sets caution; follow-up by class (proposed for Blueprint v1.3) |
| BMI, Rules, Research, Data & privacy | BMI tool, proposed safety rules, simulated pilot cohort, food provenance and role-based access |

**Demo limits:** entries are stored in the browser (localStorage), not on a server. A Patient tab and a Supervisor tab in the same browser update each other live; different devices do not share data. The real system needs a secure backend with individual accounts and two-step verification on the approved study server (Blueprint §10.5). Every threshold is a proposed prototype rule pending clinical-expert panel review and JEPeM/USM ethics approval.
