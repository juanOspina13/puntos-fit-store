# Gym Connect Roadmap — Now / Next / Later

**Updated:** 2026-12-10 · **Source:** Jira ECS (363 issues) + app repo + `activation-funnel-prd.md`
**North Star for this period:** **50 active subscribers by Jan 30, 2027** (ECS-440), with GymCo top-of-mind by Jan 1 (ECS-436).

> **[ASSUMPTION]** Capacity: app engineering = Juan Manuel + Sebastián (part-time, shared with partner onboarding/ops); Sofía = marketing; Lucho/Jonathan = partners & sales. Confirm. If it's wrong, the "Now" column has to shrink.

---

## Status Overview

| | Count | Note |
|---|---|---|
| Themes | 5 | Activation, January campaign, Supply, Retention & community, Company ops |
| **Now** (to Jan 30) | 9 initiatives | 3 **At Risk** |
| **Next** (Feb–Mar) | 7 initiatives | |
| **Later** (Q2+) | 6 initiatives | |
| Proposed **cut / archive** | ~180 stale issues | Untouched since before 2026-09-10 |

---

## NOW — committed through Jan 30, 2027

Everything here has to serve **"50 subscribers by Jan 30"**. Nothing else gets into Now.

| # | Initiative | Theme | Status | Target | Owner | Jira | Depends on |
|---|---|---|---|---|---|---|---|
| N1 | **2027 class calendar loaded for every space.** Duplicate 2027 classes for all ~40 spaces. With no classes in January there's nothing to book while the campaign runs. | Supply | **At Risk** (18 in review since Nov 19–24, 22 not started) | **Dec 20** | Sebastián / Juan Manuel | ECS-452…491 | — |
| N2 | **Funnel tracking fixed (PRD Phase 0).** `FreeTrialActivated` only on confirmed card; real `first_booking_completed`; start the baseline. | Activation | Not Started | Dec 17 | Juan Manuel | ECS-547 | Backend: trial-confirmed signal (PRD Q2) |
| N3 | **Trial and booking leaks fixed (PRD Phase 1).** "No points" → trial for eligible users; clear MercadoPago hand-off and return; resume the class the user was booking. | Activation | **On Track** (v1.5.55 fixed part of it) | Dec 31 | Juan Manuel | ECS-441, ECS-443 | MercadoPago return deep link (PRD Q3) |
| N4 | **Value proposition in onboarding (PRD Phase 2).** One slide explaining Puntos Fit; the CTA lands on classes; copy matches reality. | Activation | **On Track** (onboarding reworked Nov 30–Dec 2) | Jan 7 | Juan Manuel + Sofía (copy) | ECS-439 | N3 (consistent copy) |
| N5 | **January campaign ready by Jan 1:** "nuevo comienzo / transformación" creative and Meta ads plan with Santiago. | January campaign | In Progress | **Dec 26** | Sofía | ECS-437, ECS-444, ECS-515 | N2 (so ads optimize toward a real conversion) |
| N6 | **Win back inactive users and lifecycle emails:** automations for inactive users; biweekly emails by segment (not started, cancelled, paused, active). | January campaign | **At Risk** (4 biweekly tasks have no owner) | Jan 5 | _Unassigned_ → propose Sofía | ECS-442, ECS-528…531, ECS-429/427 | — |
| N7 | **15 + 15 user interviews** (downloaded but no trial / started trial) to validate the activation hypotheses. | Activation | Not Started | Dec 23 | Lucho | ECS-532, ECS-533 | — |
| N8 | **New spaces live:** Maldonado, La Fábrica, Cerritos Mall. | Supply | In Progress | Dec 20 | Sebastián / Juan Manuel | ECS-492, ECS-523, ECS-363 | — |
| N9 | **+5 partner benefits** (Ruge, Rikmah, Monte Sagrado, D'Abejaz…). | Supply | **At Risk** (epic has no owner; criteria still being defined, ECS-522/535) | Jan 15 | _Unassigned_ → propose Juan Manuel | ECS-505, ECS-518…522, ECS-438 | Acceptance criteria (ECS-522) |

## NEXT — Feb–Mar 2027 (planned, dates flexible)

| # | Initiative | Theme | Why it waits | Jira |
|---|---|---|---|---|
| X1 | **Trial nudges & countdown (PRD P1):** "N días de prueba", 24 h no-booking push, real first-booking celebration + invite a friend | Activation | Needs the baseline from N2 to measure the uplift | ECS-548 |
| X2 | **Onboarding state on the server** (sync across devices, usable in analytics) | Activation | Backend work; not needed for Jan 30 | ECS-549 |
| X3 | **Self-serve class scheduling for partners:** no more duplicating classes by hand every year | Supply / Aliados | N1 shows the manual process doesn't scale (40 tickets). Fits the `feature/aliados` branch | ECS-550 |
| X4 | **Plan Partners for gyms:** re-scope the 43-task epic into 1 pilot | Supply | Too large as written; pick the 1–2 gyms with the most demand | ECS-198 |
| X5 | **Social training / squad:** "entrena con amigos", which feeds the `entrenaConAmigos` PLG step | Retention | Only matters once users book; overdue since Aug 14, so re-date it | ECS-312 |
| X6 | **Dosquebradas & Cerritos flywheel:** demand vs. supply by zone | Supply | Use the January data to decide where to invest | ECS-26, ECS-27, ECS-364, ECS-384 |
| X7 | **Fix space photo upload endpoint** | Supply / tech | Small; batch it with X3 | ECS-404 |

## LATER — Q2 2027+ (directional)

| # | Initiative | Theme | Jira |
|---|---|---|---|
| L1 | Transfer points between users | Retention / monetization | ECS-255 |
| L2 | Additional revenue streams (B2B sales, Only community subscription) | Monetization | ECS-132, ECS-240, ECS-545 |
| L3 | In-app card capture (remove the external MercadoPago step) | Activation | PRD P2 |
| L4 | AI First initiative | Platform | ECS-122 |
| L5 | Team ready for 10x growth (processes, roles) | Company ops | ECS-28, ECS-516 |
| L6 | Community events program (Visus, brunches, social runs) as a repeatable growth loop | Retention / acquisition | ECS-81 |

**Company ops (runs alongside the product roadmap, not product work):** shareholding & cap table (ECS-78, ECS-178, ECS-539), 2026 investment (ECS-176), monthly billing to spaces (ECS-103, ECS-449). Several are overdue since July–Sept. Give them an owner and a date, or close them.

---

## Risks & Dependencies

| Risk / dependency | Impact | Mitigation | Owner | Need by |
|---|---|---|---|---|
| **2027 class calendar not loaded** (N1) | Empty calendar during the January campaign means paid traffic lands on nothing to book | Finish the 18 in review now; split the 22 between two people; spot-check the 10 most-booked spaces first | Sebastián | **Dec 20** |
| **Backend trial-confirmed signal** (PRD Q2) | Without it N2 can't ship, and Meta optimizes toward a false conversion during the biggest campaign of the year | Agree on the field/webhook this week; fallback is to fire on the MercadoPago return URL | Backend | Dec 15 |
| **MercadoPago return deep link** (PRD Q3) | N3 can't show "trial active" or resume booking | Check the MercadoPago `back_urls` config | Juan Manuel | Dec 17 |
| **Engineering capacity is shared with partner onboarding** | N1 and N8 take the same people as N2–N4 | Freeze new app scope until Jan 7; Activation items only | Juan Manuel | now |
| **Unowned work** (N6, N9, 157 issues) | Nothing ships without an owner | Assign in the next team sync | Team | Dec 12 |
| **Jira doesn't reflect reality** | Can't track progress toward Jan 30 | Statuses synced Dec 10; archive pending review | Juan Manuel | Dec 12 |

---

## Changes This Update

This is the first roadmap built from the ECS board.

- **New focus:** everything in Now ties to ECS-436 and ECS-440 (Jan 1 / Jan 30).
- **Status corrections (done 2026-12-10):** ECS-436, ECS-439, ECS-441 and ECS-443 → **En proceso** (the code shipped Nov 30–Dec 9). ECS-377 is Done but it's an Epic with no children; check whether it's the right type.
- **Re-scoped:** ECS-198 Plan Partners (43 tasks) → pilot in Next.
- **Re-dated:** ECS-312 Social training (overdue Aug 14) → Next. ECS-39 Capacitar espacios (overdue Aug 15, 30 tasks not started) → Later, or merge into X3.
- **Proposed archive:** ~180 issues not updated since before Sep 10, plus past one-off events (ECS-108 LePavilion Jul 23, ECS-215 Visus Aug 27, ECS-109 Social run Piura, ECS-110 Brunch Piura).
- **New Jira items (created 2026-12-10):** ECS-547 funnel tracking (N2, under ECS-436, due Dec 17), ECS-548 trial nudges (X1), ECS-549 server-side onboarding (X2), ECS-550 self-serve scheduling (X3, under ECS-198).
- **Archive candidates:** 167 issues listed in `jira-archive-candidates.md`, pending review.
