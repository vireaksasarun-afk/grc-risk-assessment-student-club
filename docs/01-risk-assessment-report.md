# Information Security Risk Assessment Report

**Organization:** University student club (anonymized)
**Assessor:** Vireaksa Sarun, BSc Cybersecurity student
**Assessment date:** 1 December 2026
**Version:** 1.0 (Draft) · **Classification:** Internal

---

## 1. Executive summary

The club faces **12 information security risks**. With the controls it has today, **2 are Critical and 3 are High**. Most of them come from one root cause: accounts, passwords and files belong to individual officers instead of to the club, and nothing changes when officers hand over each year.

The planned controls cost nothing and take about one semester. If they are put in place, **no Critical risks remain and only 1 risk stays outside the club's risk appetite**: phishing of the club's main Gmail account (R-001). This risk needs either the President's written acceptance or an additional control (a hardware security key).

**Three actions remove most of the risk:**

1. Turn on 2-step verification for the club Gmail and every social media admin account (by 15 January 2027).
2. Move all club passwords into a shared password-manager vault, and change every password that was ever sent in chat (by 31 January 2027).
3. Adopt an officer handover checklist that removes former officers' access every term (by 31 January 2027).

## 2. Scope and methodology

**In scope:** the club's 15 information assets: its Google Workspace account and Drive, member data, Telegram group, Facebook and Instagram pages, registration forms, finances and payment QR, officers' personal devices used for club work, shared passwords, and the officer handover process.

**Out of scope:** university-owned IT systems.

**Method:** qualitative risk assessment based on NIST SP 800-30 Rev. 1.

1. Built an asset inventory with owners, data classification and criticality.
2. Identified threats and vulnerabilities for each important asset.
3. Scored likelihood (1–5) and impact (1–5) against defined criteria. Score = likelihood × impact.
4. Rated each risk: **Critical** 16–25 · **High** 10–15 · **Medium** 5–9 · **Low** 1–4.
5. Scored every risk three times: **inherent** (no controls), **current** (existing controls) and **target** (after planned controls).
6. Mapped each control to ISO/IEC 27001:2022 Annex A and CIS Controls v8.
7. Compared target risk with the club's risk appetite: **Medium (score 9) or lower**.

## 3. Risk profile

| Rating | Inherent | Current | Target |
| --- | --- | --- | --- |
| Critical | 3 | 2 | 0 |
| High | 3 | 3 | 1 |
| Medium | 5 | 6 | 1 |
| Low | 1 | 1 | 10 |
| **Total** | **12** | **12** | **12** |

The club's existing controls (Google's spam filtering, a second Facebook admin, phone screen locks) reduce only a few risks. The planned controls do most of the work.

## 4. Key findings

The five risks rated Critical or High today:

| ID | Risk | Current | Planned control | Target |
| --- | --- | --- | --- | --- |
| R-002 | Former officers keep access to club accounts and Drive after handover | 16 Critical | Handover checklist; access review every term (C-03, C-04) | 8 Medium |
| R-003 | Shared passwords leak from chat messages or notes | 16 Critical | Shared password-manager vault (C-02) | 4 Low |
| R-001 | Phishing email takes over the club's main Gmail account | 15 High | 2-step verification; awareness briefing (C-01, C-05) | 10 High |
| R-004 | Member personal data exposed through public Drive links or forms | 12 High | Restricted sharing; data minimization and retention (C-06, C-07) | 4 Low |
| R-006 | Club records and know-how lost when leaders graduate | 12 High | Club-owned Drive; yearly handover document (C-03, C-08) | 4 Low |

**Why R-001 stays High:** the club Gmail is the master account for its other services. Even with 2-step verification, losing it would still be severe (impact 5). Only phishing-resistant authentication, such as a hardware security key, would lower the score further.

## 5. Recommendations and roadmap

| When | Action | Owner | Risks |
| --- | --- | --- | --- |
| By 15 Jan 2027 | Turn on 2-step verification for Gmail and all social admins (A-01, A-02) | Tech Lead, Media Lead | R-001, R-005 |
| By 31 Jan 2027 | Password vault; change exposed passwords (A-03) | Tech Lead | R-003 |
| By 31 Jan 2027 | Adopt the handover checklist; remove former officers (A-04, A-05) | President | R-002, R-006 |
| By 31 Jan 2027 | Pin the official payment QR; restrict group posting (A-09) | Treasurer | R-007, R-010 |
| By 15 Feb 2027 | Awareness briefing; Drive sharing review; reduce form data (A-06–A-08) | Tech Lead, Secretary | R-001, R-004, R-007, R-011 |
| By 31 Mar 2027 | Finance report and two-person approval; photo consent (A-10, A-12) | Treasurer, Media Lead | R-009, R-011 |
| By 30 Jun 2027 | Move files into the club Drive; event fallback kit (A-13, A-14) | President, Events Lead | R-006, R-012 |

**Decision needed from the President:** accept R-001 in writing at target score 10 (see the Risk Acceptance Form), or approve a hardware security key for the club Gmail.

## 6. Monitoring

Progress is tracked through six key risk indicators, reviewed monthly. Examples: admin accounts without 2-step verification (target 0), former officers with access (target 0), and overdue actions (target 0). The full risk register should be reviewed every semester and at every officer handover.

## 7. Limitations

- Point-in-time assessment as of 1 December 2026.
- Based on self-reported information. Findings are marked "Assumption — to verify" until they are confirmed by interview, observation or a screenshot.
- No technical testing (for example vulnerability scanning or a phishing simulation) was performed.
- Scores are qualitative judgments; another assessor may score differently.

## Appendix: full risk summary

| ID | Risk | Category | Current | Target | Owner |
| --- | --- | --- | --- | --- | --- |
| R-001 | Phishing takes over the club's main Gmail account | Identity & access | 15 High | 10 High | President |
| R-002 | Former officers keep access after handover | Identity & access | 16 Critical | 8 Medium | President |
| R-003 | Shared passwords leak from chat or notes | Identity & access | 16 Critical | 4 Low | Tech Lead |
| R-004 | Member data exposed through public links or forms | Data protection & privacy | 12 High | 4 Low | Secretary |
| R-005 | Social media page hijacked for scam posts | Identity & access | 9 Medium | 4 Low | Media Lead |
| R-006 | Records and know-how lost when leaders graduate | People & process | 12 High | 4 Low | President |
| R-007 | Fake payment QR sent to members | Fraud & social engineering | 6 Medium | 3 Low | Treasurer |
| R-008 | Lost or stolen officer device exposes accounts | Device security | 6 Medium | 4 Low | All officers |
| R-009 | Error or misuse of club dues money | Fraud & social engineering | 8 Medium | 4 Low | Treasurer |
| R-010 | Telegram group spammed or disrupted | Identity & access | 6 Medium | 4 Low | President |
| R-011 | Event photos posted without consent | Data protection & privacy | 6 Medium | 2 Low | Media Lead |
| R-012 | Google or Telegram outage during an event | Availability | 4 Low | 4 Low (accepted) | Events Lead |
