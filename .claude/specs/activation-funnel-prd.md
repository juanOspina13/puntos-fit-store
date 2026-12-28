# PRD — Activation Funnel: Value Proposition → Free Trial → First Booking

**Status:** Draft v1 · **Date:** 2026-12-10 · **Owner:** _TBD_
**Scope:** Gym Connect mobile app (Ionic/Angular), new-user path from first open to first class booked.

> Items marked **[ASSUMPTION]** are inferred from code, not confirmed with data. Validate them before committing to targets.

---

## 1. Problem Statement

New users, mainly women aged 20–38 in Pereira who do cycling, trampolines or boxing, install Gym Connect but too few of them **reach a booked class**. The funnel loses people at three points:

1. They don't understand what they're buying (a multi-gym pass paid in **Puntos Fit**).
2. They hesitate when the trial asks for a card in an **external MercadoPago browser**.
3. After activating, they hit a **"wait while we validate"** state that contradicts the paywall's promise of "Reserva clases desde hoy".

Every user who doesn't book in the first 7 days almost certainly doesn't convert to paid. That cost lands straight on revenue and on CAC payback from Meta Ads.

### Current flow (as built)

| Step | What happens today | Where |
|---|---|---|
| 1. Onboarding | 2 slides: welcome ("Pereira entrena diferente…") + activity picker (≥1 required, can't dismiss). CTA reads **"Ver clases →"** but navigates to `/satelite` (the **spaces** list, not classes). | `home/onboarding-modal` |
| 2. Home | Hero card driven by backend `next_p_l_g_step` (`semanaPrueba` → trial card, `primeraReserva` → first-booking card). Tour on first visit. | `home.component.ts` |
| 3. Trial paywall | Never opens automatically (review F03). It opens from the hero CTA, from booking without points, or from `goToBuyClasses`. It shows 7-day steps, plans priced in points, and "Necesitarás ingresar tu método de pago". | `packages-free-trial-modal` |
| 4. Activation | Creates 2 quotes (`cotizaciones`) → fires `FreeTrialActivated` → closes the modal → opens **MercadoPago in an external browser** to save the card. After 10 s a toast says "Apenas validemos tus datos, podrás reservar…" and then navigates to `/satelite`. | same + `packages-monthly-reservation-modal` |
| 5. First booking | Home "Tu primera clase te espera" card links to `/satelite`. Booking from "Para ti" calls `reserveNextClass`. | `home.component.*` |

### Defects found in the current build (evidence for this PRD)

| # | Finding | Impact |
|---|---|---|
| D1 | `FreeTrialActivated` fires **before** the user saves a card in MercadoPago. | The activation metric is inflated, and Meta optimizes toward a false conversion. |
| D2 | `handleNoPoints()` sends **non-subscribers to `/packages`** before checking `showTrialCard`, so trial-eligible users who book from "Para ti" never see the trial. `goToBuyClasses()` handles this correctly. | Trial-eligible users are pushed to the paid plans page, which loses them. |
| D3 | "¡Primera clase reservada!" fires when the user **taps the first-booking card**, before any booking exists. | A false celebration, and the `firstReservationDone` flag is wrong. |
| D4 | Errors while creating the trial quotes are swallowed (the error handler is commented out). | Silent failure: the user taps the button and nothing happens. |
| D5 | The onboarding CTA "Ver clases →" goes to the spaces list. | Breaks the promise the user just tapped. |
| D6 | Onboarding and first-booking state live only in `localStorage`. | A reinstall or new device repeats onboarding, and the data can't be used in analytics. |
| D7 | The paywall promises "Reserva clases desde hoy", but after activation the user is told to wait for validation. | Trust breaks at the most fragile moment. |
| D8 | Puntos Fit are never explained in onboarding; the slides that explained them (`classes`, `levels`, `ready`) exist in i18n but aren't shown. The only explanation is a small "¿Cómo usar mis puntos?" link inside the paywall. | Users see "X puntos" prices without knowing what a point buys. |

---

## 2. Goals

| # | Goal | Type |
|---|---|---|
| G1 | **Raise install → first class booked within 7 days** (the North Star input for activation). Target: +30% relative over baseline. | Business |
| G2 | Users understand the offer before the paywall: ≥70% correctly answer "what does a Puntos Fit plan give me?" in a 5-user usability test. | User |
| G3 | **Raise paywall view → trial with card saved** by +20% relative. | Business |
| G4 | **Cut median time from trial activated → first booking to < 24 h.** | User |
| G5 | Activation tracking is accurate: every funnel event fires on the **confirmed** state, with no client-side false positives. | Business / data |

## 3. Non-Goals

| Non-goal | Why out of scope |
|---|---|
| Changing trial length (7 days) or pricing | Pricing decision; test it separately to avoid confounding results. |
| Replacing MercadoPago or adding in-app card capture | Payment provider / PCI work. v1 only improves the hand-off and the return. |
| Social / squad features ("entrena con amigos") | This happens after activation (`entrenaConAmigos` step). Separate initiative. |
| Partner-side (aliados) changes, e.g. class inventory | Lives on the `feature/aliados` branch. This spec consumes inventory as-is. |
| Rebuilding the post-booking experience (reminders, check-in, review) | That's `primeraExperienciaExitosa`. Next spec. |

---

## 4. User Stories

**Persona A — New user (woman 20–38, Pereira, curious about cycling/boxing), not yet in a trial**
1. As a new user, I want to understand in under 30 seconds that one plan gets me into many studios, so that I see why this beats a single gym membership.
2. As a new user, I want to see real classes for the activities I picked (time, place, price in points) right after onboarding, so that the value feels concrete before I pay anything.
3. As a new user, I want to know what one Puntos Fit plan gets me in classes (e.g. "≈ 8 cycling classes"), so that I can judge if it's worth it.
4. As a new user, when I try to book without points, I want to be offered the free trial (not a price list), so that I can book the class I just chose.

**Persona B — User activating the trial**

5. As a user starting the trial, I want to know exactly what happens when I leave for MercadoPago and that I won't be charged today, so that I feel safe entering my card.
6. As a user returning from MercadoPago, I want the app to confirm my trial is active (or tell me clearly what failed and how to retry), so that I'm not left guessing.
7. As a user whose trial just activated, I want to go straight to the class I was trying to book, so that I don't lose my intent.

**Persona C — Trial user who hasn't booked yet**

8. As a trial user with no booking after 24 h, I want a nudge with 2–3 upcoming classes that match my activities, so that booking takes one tap.
9. As a trial user, I want to see how many trial days I have left, so that I'm motivated to use them.

**Edge cases**

10. As a user whose card is declined or who abandons MercadoPago, I want a retry path back in the app, so that one failed attempt doesn't end my trial.
11. As a user who already used a trial (`used_free_trial`), I want to see paid plans instead of a trial offer I can't use.
12. As a user in a zone or for an activity with no upcoming classes, I want an alternative (nearby activity or time) instead of an empty screen.

---

## 5. Requirements

### P0 — Must-have

**R1. Fix funnel event integrity (D1, D3)**
- `FreeTrialActivated` fires only when the backend confirms the trial (card saved / MercadoPago webhook), not when the modal closes.
- `first_booking_completed` fires only on a successful `crearReservas` response for the user's first booking ever. Remove the celebration from the card tap.
- Keep the existing events and add `trial_checkout_opened` and `trial_checkout_returned` (with `status`).
- _AC:_ Given the user closes MercadoPago without saving a card, then no `FreeTrialActivated` event is recorded.

**R2. Route every "no points" path to the trial when the user is eligible (D2)**
- Use one shared rule (`pagoMensualidadService.puedeEmpezarPrueba()`) in `handleNoPoints`, `goToBuyClasses` and the booking list.
- Remember the class the user was trying to book (`pendingBookingIntent`).
- _AC:_ Given a non-subscriber whose `next_p_l_g_step = semanaPrueba`, when they tap "Reservar" on a "Para ti" class, then the trial paywall opens (not `/packages`).

**R3. Explain the value proposition and Puntos Fit in onboarding (D8)**
- Add one slide (3 total) that explains Puntos Fit in concrete terms: "1 plan = ~N clases en +40 espacios", with a real example class from the activities the user picked.
- The onboarding CTA lands on **classes filtered by the chosen activities** (fixes D5), or the CTA label changes to match where it goes.
- _AC:_ The onboarding stays ≤ 3 screens, and the activity picker is still the last step.

**R4. Make the MercadoPago hand-off and return clear (D4, D7)**
- Before opening the browser, show an interstitial: "Te llevamos a MercadoPago para guardar tu tarjeta. $0 hoy. Vuelves aquí automáticamente."
- When the app regains focus, poll the trial status and show one of: **Active** ("¡Listo! Ya puedes reservar") / **Pending** (honest wait time, with a reminder that we'll notify) / **Failed** (retry button).
- Show an error toast with retry if creating the quotes fails.
- Align the paywall copy with reality. If booking really is blocked until validation, remove "Reserva clases desde hoy".
- _AC:_ Given the quote API returns an error, when the user taps "Activar prueba gratuita", then an error message with a retry action appears within 2 s.

**R5. Resume booking after activation**
- If `pendingBookingIntent` exists and the trial is Active, open that class's booking confirmation directly.
- Otherwise go to the classes list filtered by preferred activities (not `/satelite`).
- _AC:_ Given a user who started the trial from class X, when the trial becomes Active, then the booking confirmation for X opens.

### P1 — Nice-to-have

- **R6. Trial countdown on Home:** "Te quedan N días de prueba · N clases reservadas".
- **R7. 24 h no-booking nudge:** a push notification with up to 3 matching classes in the next 48 h (needs push infrastructure — see open questions).
- **R8. Server-side onboarding state (D6):** store `onboarding_completed_at` and the preferred activities on the user profile, so they sync across devices and appear in analytics.
- **R9. Real first-booking celebration:** after the first successful booking, a confirmation screen with the class details, "add to calendar", and an "invita a una amiga" CTA (which feeds `entrenaConAmigos`).

### P2 — Future considerations

- In-app card capture (MercadoPago Bricks / SDK) to remove the external browser step. Design R4's status states so they still work with it.
- Personalized value-prop copy by acquisition campaign (`campanaService.campaign`).
- A/B testing framework hooks on onboarding slides (extend `FeatureFlagService` with variants).

---

## 6. Success Metrics

**Funnel definition** (each step measured per install cohort, 7-day window):
`install → onboarding_completed → paywall_viewed → trial_checkout_opened → trial_activated (confirmed) → first_booking_completed`

| Metric | Type | Baseline | Success | Stretch | Evaluate at |
|---|---|---|---|---|---|
| Install → first booking in 7 d | Lagging / primary | _TBD (needs R1 to measure)_ | +30% rel. | +50% rel. | 4 weeks post-launch |
| Paywall view → trial activated (confirmed) | Leading | _TBD_ | +20% rel. | +35% rel. | 2 weeks |
| MercadoPago opened → returned with Active | Leading | _TBD_ | ≥ 70% | ≥ 80% | 2 weeks |
| Median time from trial activated → first booking | Leading | _TBD_ | < 24 h | < 6 h | 2 weeks |
| Trial users with ≥ 2 bookings in trial | Leading | _TBD_ | ≥ 40% | ≥ 55% | 4 weeks |
| Trial → paid conversion | Lagging | _TBD_ | +15% rel. | +25% rel. | 6 weeks (one full cohort) |

Measurement: Meta Pixel (existing `pixelService`) plus backend events. Baselines must be captured for 2 weeks **after R1 ships and before R2–R5**. Without that window, the uplift can't be attributed.

---

## 7. Open Questions

| # | Question | Owner | Blocking? |
|---|---|---|---|
| Q1 | What are the current conversion rates per step? Today's `FreeTrialActivated` is inflated (D1). Is there a backend source of truth? | Data | **Yes** (for targets) |
| Q2 | When exactly do trial users get Puntos Fit: on quote creation, on the MercadoPago card webhook, or after manual validation? How long is "apenas validemos tus datos"? | Engineering / Ops | **Yes** (R4, R5) |
| Q3 | Does the MercadoPago flow have a return deep link to the app, or is the browser just closed? | Engineering | **Yes** (R4) |
| Q4 | Is the backend (`next_p_l_g_step`) the source of truth for eligibility, or are `used_free_trial` + feature flag + campaign also needed? Today they're mixed across 3 code paths. | Engineering | No |
| Q5 | What does a typical plan's points buy, in classes (for the "≈ N clases" copy)? Does it vary by studio? | Business | No |
| Q6 | Is push notification infrastructure available (for R7)? | Engineering | No |
| Q7 | Is "+700 personas" social proof current and verifiable? | Marketing | No |

---

## 8. Timeline & Phasing

| Phase | Scope | Why this order |
|---|---|---|
| **Phase 0 — Measure (≈1 week)** | R1 (event integrity) | Without accurate events, nothing else can be measured. Collect a 2-week baseline. |
| **Phase 1 — Unblock (≈1–2 weeks)** | R2, R4, R5 | Bug-level fixes and the largest leaks (wrong routing, opaque hand-off, lost intent). |
| **Phase 2 — Clarify value (≈1 week)** | R3 + copy alignment | Copy/UX change. Run it through `/review-copy` and `/ux-expert` before shipping. |
| **Phase 3 — Nudge & retain** | P1 items (R6–R9) | Depends on answers to Q2 and Q6. |

**Dependencies:** answers from the backend team on Q2 and Q3, and the MercadoPago webhook/return URL configuration.
**No hard external deadlines identified.**
