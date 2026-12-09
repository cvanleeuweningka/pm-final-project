# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check

- **Role , who you are solving for (from M2):** Delivery driver: frontline user on the RouteLogic mobile app, completing dozens of stops per shift, often at a doorstep in poor conditions or on low-signal routes.
- **Goal , what this user is ultimately trying to achieve:** Finish each stop in seconds so he can stay on schedule without fighting the app.
- **Friction / moment of misery , the specific pain blocking their goal:** At a doorstep in the rain with a package in one hand, marking a stop delivered takes 3 taps across 3 screens (UXR-01, BUG-2055). Start Route, used ~30x a day, is buried 2–3 levels deep (UXR-11, BUG-2079). On top of that the app crashes on long routes and fails offline (BUG-2031, BUG-2050).
- **Current workaround , the external tool or manual process they rely on (M2):** Texting/WhatsApp the dispatcher instead of marking stops in the app, plus route screenshots and paper manifests as backup (5 of 7 drivers carry one). Stops stay open in RouteLogic and the dispatcher reconciles manually, so stops get marked late or never.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** RouteLogic is built for admin breadth, but the actions drivers repeat dozens of times a day are now slow, buried and unreliable, pushing frontline teams onto texts, WhatsApp and paper while adoption falls and an enterprise account evaluates a leaner competitor, putting renewal at risk.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For people responsible for real-time fleet coordination, RouteLogic Velocity returns to our roots of fast, reliable operations support, making the core daily actions quick and dependable so drivers and dispatchers work in the app instead of around it. Urgent now because top accounts are already trialling competitors ahead of renewal.

## Read your data snapshots

_Scenario A (StreamLine) questions skipped. This project follows Scenario B (RouteLogic)._

- **Snapshot 1 · Feature adoption: does the low adoption confirm your persona is burdened by tools they don't use?:** Partly, and it changes the focus. Drivers are not abandoning the app: they use the core features heavily (Live Dispatch Board 88%, Route Optimizer 72%) and rate Core Dispatch 4.3/5. The problem is not tools they ignore but **specific moments** inside the core flow (doorstep completion, offline, crashes). Low Scheduling adoption (42%) and the 11% use of AI Predictive ETAs show that investment went into features the frontline doesn't need.
- **Snapshot 2 · Coordinator workflow: does the workflow data match the manual process or hack you documented in M2?:** Yes. 69% of coordinators stop using the app after Route Assignment; only 31% complete Shift Handoff and 18% file the Daily Report. Compliance takes 14.6 min vs a 3-min benchmark, and Handoff 11.3 vs 4.5 min. This is the other end of the M2 workaround: drivers text the dispatcher, so the board is wrong, so coordinators finish the day in WhatsApp.
- **Snapshot 3 · CSAT & NPS: which specific cell most directly maps to your persona's friction?:** Coordinator × Compliance (2.2) and Driver × Compliance (2.8). Reporting rates lowest for drivers (1.1), but only 3% of them use it, so it is not their pain. The 30-point NPS collapse (+18 to -12), time lost to workarounds tripling (9 to 31 min) and 4 of 5 churning accounts citing complexity confirm the urgency of the M1 hook.

## Qualitative vs quantitative: what each source shows

The research notes (qualitative) mostly describe drivers, while the M3 data (quantitative) mostly describes coordinators. On drivers the two sources disagree; on coordinators they agree on the symptom but point to different causes.

| | **Research notes (qualitative)** | **M3 data (quantitative)** |
|---|---|---|
| **Drivers** | A strong pain signal. 7 of 12 notes come from drivers: Mark Delivered takes 3 taps, the app crashes and fails offline, daily actions are buried, and 5 of 7 keep a paper manifest. | Looks fairly healthy. 88% use the dispatch board, Core Dispatch scores 4.3/5, and the low scores are for features drivers barely use (Reporting 1.1, Scheduling 1.9). |
| **Coordinators** | Only 2 notes, both from dispatchers: "WhatsApp is the real system" (UXR-02) and "I can't trust the board" (UXR-09). The cause they give is **trust and stale data**. | A strong pain signal. 69% stop after Route Assignment, compliance takes almost 5× the benchmark, NPS dropped from +18 to -12, and 31 min a day are lost. The cause it suggests is **slow steps**. |

**Drivers: why the two sources disagree.** The data likely misses their pain rather than contradicting it:

- **Using the app isn't liking it.** Drivers have to use the core flow, so 88% usage says nothing about how it feels.
- **The scores are too broad.** "Core Dispatch" covers the board and the route as a whole. The pain is in short moments, like tapping at a doorstep or a crash at stop 41, which a feature-level score won't show.
- **Workarounds hide the problem.** A stop texted to the dispatcher never appears as a failure in the driver's data. It shows up later as the coordinator's mess.

**Coordinators: what each source shows.**

- **The data shows what and where:** coordinators leave after Route Assignment, and the steps that follow are slow.
- **The research notes add why:** coordinators can't trust the board, so every later step needs checking by hand, which makes those steps slow.
- **This changes the fix.** The data alone would suggest speeding up the compliance screens. The notes suggest the bigger fix is making the status data trustworthy.

**What this means for the hypothesis.**

- **The driver pain is real but doesn't appear in the data as a driver problem.** It shows up later as coordinator drop-off and lost time.
- **That's why the keystone has to be tested as a cause and effect.** If drivers record more stops in the app, coordinators should complete more of their workflow.

**Evidence gaps to close:**

- Interview more coordinators; there are only 2 notes so far.
- Measure driver moments directly: time to Mark Delivered, crash rate, stops recorded outside the app.
- The research notes say "dispatcher" and the M3 data says "coordinator". They are treated here as the same role; check that with the course material.

## Cause & effect

1. **Root cause:** the product is built for manager reporting, not for frontline speed and reliability.
2. **Driver friction:** core actions are buried and take too many taps (3 taps to Mark Delivered); the app crashes, fails offline and drops POD photos.
3. **Driver workaround:** drivers text the dispatcher, keep paper manifests and skip in-app updates.
4. **The data goes wrong:** stop status is late or missing, so the board shows the wrong state (20–60 min lag, BUG-2072).
5. **Coordinator friction:** they can't trust the board, and compliance, handoff and reporting run 2–5× over benchmark.
6. **Coordinator workaround:** 69% leave after Route Assignment, and WhatsApp becomes "the real system".
7. **Cost:** 31 min a day lost, coordinator NPS +18 to -12, and 4 of 5 churning accounts cite complexity.
8. **Business effect:** enterprise accounts trial leaner competitors, and renewals are at risk.

**The loop:** fewer in-app updates mean worse data, worse data means less trust, and less trust means fewer in-app updates. That is why adoption keeps falling rather than levelling off.

**Symptoms vs causes:** steps 3, 6 and 7 are symptoms. Steps 2 and 5 are the causes we can act on.

**Confidence:** steps 5–7 come from the M3 data. Steps 2–4 come only from UXR notes and bug reports. The link from step 4 to step 5 (bad data causing distrust) is an assumption the pilot must test.

## Keystone problem

**Stop status from drivers doesn't reach the board fast or reliably enough to trust.**

- **Every downstream step depends on it.** Board trust, compliance, handoff and the daily report all run on stop status.
- **It removes the reason for the WhatsApp loop.** If tapping is faster than texting, drivers stop texting; the board becomes accurate, and coordinators lose their reason to double-check.
- **One fix serves both personas.** "3 taps at the doorstep" (driver) and "I can't trust the board" (coordinator) are the same failure seen from either end.
- **Not solved by the keystone:** the compliance checklist's own design (a second fix if compliance time stays high), and route optimizer data and GPS drift (backlog, outside Velocity).

## Step 3 · Craft your hypothesis

- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Driver: "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01). Dispatcher: "We keep a WhatsApp group as the real system" (UXR-02) and "I can't trust the board" (UXR-09). 5 of 7 drivers keep a paper manifest "just in case the app dies" (UXR-12).
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** 69% of coordinators abandon the workflow after Route Assignment (31% complete Shift Handoff, 18% file the Daily Report). Compliance takes 14.6 min vs a 3-min benchmark; Handoff 11.3 vs 4.5 min. Daily time lost to manual workarounds is 31 min (was ~9). Coordinator NPS fell from +18 to -12; 4 of 5 churning accounts cite complexity. Core Dispatch itself is healthy (CSAT 4.1–4.3, 88–91% adoption), so the leak sits downstream of it.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** The driver and the coordinator as one loop. **Driver** (source): wants to finish each stop in seconds; friction is a slow, unreliable Mark Delivered at the doorstep, so they text instead. **Coordinator** (where the pain shows in the data): wants to run the shift from one trusted board; friction is a board that is wrong, so compliance and handoff turn into manual double-checking and get abandoned.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Stop status from drivers doesn't reach the board fast or reliably enough to trust, so drivers text instead of tapping, coordinators stop relying on the board, and the day's dispatch moves into WhatsApp and onto paper.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Drivers complete stops in the app (one tap, offline-safe) instead of texting. The board becomes accurate in near real time, so coordinators finish compliance and handoff in RouteLogic rather than in WhatsApp, recovering most of the 31 lost minutes a day. Frontline teams become active users again, coordinator NPS recovers, and 'complexity' stops being the churn reason, which protects enterprise renewals (retention) and stops losses to leaner competitors (churn).
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Leading: the share of stops marked delivered in the app within 2 min of arrival, rising to 90% or more. Outcome: Shift Handoff completion rising from 31% to 50% or more.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Manager Reporting CSAT stays at 4.3 or higher (currently 4.5), and Core Dispatch CSAT for drivers and coordinators stays at 4.0 or higher. Simplifying the frontline must not hurt the admin and reporting power that wins and renews the contract, or the dispatch features that already work.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** An 8-week pilot with 3–5 accounts (at least 50 coordinators and their drivers), compared against non-pilot accounts. **Scale** if in-app stop completion reaches 85% or more and Shift Handoff completion 45% or more, with no guardrail breach. **Iterate** if stop completion rises but handoff doesn't move; that points to the compliance checklist design as a second bottleneck, so fix that next. **Kill or pivot** if in-app stop completion stays below 70% (drivers still prefer texting) or Manager Reporting CSAT drops below 4.3.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on drivers texting dispatchers instead of tapping through 3 screens to mark a stop delivered (UXR-01), and the data showing 69% of coordinators abandon the workflow after Route Assignment because they "can't trust the board" (UXR-09), I believe that making stop status one-tap, offline-safe and synced in near real time for drivers will result in coordinators running the full shift inside RouteLogic instead of WhatsApp. This will be measured by Shift Handoff completion rising from 31% to 50% (with 90% or more of stops marked in the app within 2 min). I will protect Manager Reporting CSAT (4.3 or higher) and Core Dispatch CSAT (4.0 or higher), and make a go/no-go decision after an 8-week pilot with 3–5 accounts.

## Key learning

The M1 hook blamed "admin overload" in general. The data shows the core dispatch features work. The failure is one upstream input, stop status, which isn't fast or reliable enough to trust. That breaks everything downstream and pushes the frontline into WhatsApp. Velocity should first fix that keystone, not add or remove features.
