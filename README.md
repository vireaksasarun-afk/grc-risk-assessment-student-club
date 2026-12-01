# Information Security Risk Assessment: University Student Club

A complete governance, risk and compliance (GRC) project: a qualitative information security risk assessment of a university student club, with the risk register, controls, policy and procedures that follow from it.

**Author:** Vireaksa Sarun, BSc Cybersecurity student
**Date:** December 2026 · **Version:** 1.0

**Frameworks:** NIST SP 800-30 Rev. 1 · ISO/IEC 27001:2022 Annex A · CIS Controls v8

---

## Results at a glance

- **15** information assets identified and classified
- **12** risks assessed, each scored as inherent, current and target risk
- **14** controls mapped to ISO/IEC 27001:2022 Annex A and CIS Controls v8
- **14** remediation actions with owners, due dates and evidence requirements
- **6** key risk indicators with green, amber and red thresholds

| Rating | Inherent | Current | Target |
| --- | --- | --- | --- |
| Critical | 3 | 2 | 0 |
| High | 3 | 3 | 1 |
| Medium | 5 | 6 | 1 |
| Low | 1 | 1 | 10 |

After treatment, **1 risk remains outside the club's risk appetite** (R-001, phishing of the club Gmail). It is escalated to the President through a formal [risk acceptance form](docs/04-risk-acceptance-form-R-001.md).

![Current and target risk heat maps](images/heat-map.png)

## What's in this repository

| File | What it is |
| --- | --- |
| [`risk-register/risk-register.xlsx`](risk-register/risk-register.xlsx) | The workbook: cover, organization profile, asset inventory, risk register, control library, action plan, KRIs, heat maps and scoring criteria |
| [`docs/01-risk-assessment-report.md`](docs/01-risk-assessment-report.md) | Report for management: executive summary, method, findings, roadmap |
| [`docs/Risk-Assessment-Summary-Report.pdf`](docs/Risk-Assessment-Summary-Report.pdf) / [`.docx`](docs/Risk-Assessment-Summary-Report.docx) | The same summary report, formatted for printing or sending |
| [`docs/02-information-security-policy.md`](docs/02-information-security-policy.md) | Club security policy, with each rule mapped to a control |
| [`docs/03-officer-handover-checklist.md`](docs/03-officer-handover-checklist.md) | Procedure for removing and granting access when officers change |
| [`docs/04-risk-acceptance-form-R-001.md`](docs/04-risk-acceptance-form-R-001.md) | Formal acceptance of the one risk above appetite |
| [`docs/05-account-takeover-playbook.md`](docs/05-account-takeover-playbook.md) | Incident response steps for a hacked club account |
| [`docs/06-security-awareness-briefing.md`](docs/06-security-awareness-briefing.md) | 30-minute officer training outline with speaker notes |

## Methodology

1. **Context:** defined the organization, scope and assessment boundaries.
2. **Asset inventory:** listed 15 assets with owner, data classification and criticality.
3. **Risk identification:** for each asset, identified threats and vulnerabilities.
4. **Risk analysis:** scored likelihood and impact (1–5) against written criteria. Score = likelihood × impact.
5. **Three-level scoring:**
   - *Inherent*: no controls
   - *Current*: with the controls that exist today
   - *Target*: after the planned controls
6. **Risk evaluation:** compared target risk with the risk appetite (Medium, score 9 or lower). Anything above appetite needs formal acceptance.
7. **Risk treatment:** chose reduce, accept, transfer or avoid, and mapped each control to ISO 27001 and CIS.
8. **Monitoring:** an action plan with evidence of completion, plus key risk indicators.

| Rating | Score | Response |
| --- | --- | --- |
| Critical | 16–25 | Report to the President; fix within 2 weeks; never accepted |
| High | 10–15 | Treatment plan within 1 month, or written acceptance by the President |
| Medium | 5–9 | Within tolerance; fix when practical |
| Low | 1–4 | Within appetite; monitor |

## Top findings

| ID | Risk | Current | Target |
| --- | --- | --- | --- |
| R-002 | Former officers keep access to club accounts after handover | 16 Critical | 8 Medium |
| R-003 | Shared passwords leak from chat messages | 16 Critical | 4 Low |
| R-001 | Phishing takes over the club's main Gmail account | 15 High | 10 High |
| R-004 | Member personal data exposed through public Drive links | 12 High | 4 Low |
| R-006 | Club records and know-how lost when leaders graduate | 12 High | 4 Low |

**Root cause:** accounts, passwords and files belong to individual officers rather than to the club, and access isn't reviewed when leadership changes.

## Skills demonstrated

- Risk assessment using NIST SP 800-30 (asset-based, qualitative)
- Risk appetite, risk acceptance and governance escalation
- Control selection and mapping to ISO/IEC 27001:2022 Annex A and CIS Controls v8
- Policy writing and procedure design (access management, incident response)
- Remediation planning and tracking with key risk indicators
- Security awareness training design

## Limitations

- Point-in-time assessment; based on self-reported information. Findings marked "Assumption — to verify" in the register have not yet been confirmed.
- No technical testing (vulnerability scanning, phishing simulation) was performed.
- The organization is anonymized; details have been generalized.

## What I learned

<!-- DRAFT: rewrite this in your own words before publishing. -->
- **Scoring is only half of risk management.** My first version only rated risks. Adding a risk appetite and an acceptance process showed me that the real question is who decides what is acceptable, and on what evidence.
- **Current risk is not inherent risk.** Separating what the club already does from what it plans to do made the register far more honest, and showed that most of the improvement comes from a few cheap controls.
- **One control can fix several risks.** Mapping controls to risks showed that 2-step verification and a password vault reduce most of the Critical and High risks at once, which made prioritizing easy.
- **Evidence matters.** Every finding is still marked as an assumption. My next step is to confirm each one through interviews and screenshots, and then re-score the register.
