# RouteLogic: Product Health & Insights Summary

## Problem Hook

RouteLogic is built for feature breadth and admin control, but its drivers and dispatchers need speed and reliability. The actions drivers repeat dozens of times a day, such as Start Route and Mark Delivered, are now slow, hard to find and unreliable. As a result, frontline teams do their real work in texts, WhatsApp groups, screenshots and paper manifests. Adoption is falling, an enterprise account is evaluating a leaner competitor, and renewal is at risk.

## Executive Summary

RouteLogic's admin and reporting features are strong enough to win enterprise contracts, but drivers are struggling with the app. Crashes, sync delays and offline failures make it unreliable, and a growing feature set has buried the actions drivers use every day. Drivers and dispatchers now keep paper manifests, screenshots, text messages and WhatsApp groups as backups. Adoption is falling, one enterprise account is considering a simpler competitor, and at least one renewal is at risk.

---

## Thematic Synthesis

### 1. Core Workflow Efficiency and Discovery/UX

Each release has added features without removing any. The few actions drivers repeat all day now sit behind menus they rarely use. Drivers care much more about speed of the core actions than about new features; all seven in the focus group said so. This is now an adoption problem for the account: an ops manager estimates frontline staff use about 5% of the product and can't find that 5%.

- **High:** Marking a stop delivered takes 3 taps across 3 screens, often at a doorstep in the rain with a package in hand. It is the top frontline complaint, and some drivers text their dispatcher instead. (BUG-2055, UXR-01, UXR-12)
- **Medium:** Start Route and Mark Delivered are now 2–3 levels deep after recent releases, and drivers can't set up their own home screen. (BUG-2079, UXR-11)
- **Medium:** The navigation is too deep for new drivers to learn. One driver in her second week still couldn't find how to report a failed delivery. (UXR-08, UXR-04)

### 2. Technical Stability and Offline Resilience

The app fails at the moments drivers rely on it most: mid-route, on long routes and where the signal is weak. A crash can wipe the remaining stops, and offline mode doesn't work. Drivers no longer trust the app as their record of the route; five of seven drivers in the focus group carry a paper manifest "just in case the app dies."

- **Critical:** The Android 12/13 app crashes on routes with more than about 40 stops, and the remaining route is lost. One driver lost 20 minutes getting her stops read to her over the phone. (BUG-2031, UXR-03)
- **High:** Offline mode doesn't cache the stop list, so drivers with no signal see a blank route. This blocks rural routes entirely, and drivers screenshot their routes as a backup. (BUG-2050, UXR-06)
- **High:** About 35% of proof-of-delivery photo uploads fail silently on weak signal. There is no retry queue and no confirmation, so drivers retake photos several times. (BUG-2061, UXR-07)

### 3. Platform Sync (Dispatch ↔ Driver)

Updates between dispatchers and drivers are delayed in both directions. Drivers act on old routes, and dispatchers can't trust their dashboard. The app has stopped being the shared source of truth, and WhatsApp groups have taken over as the "real system."

- **Critical:** Route reassignments take 8–15 minutes to reach drivers, with no push notification, so drivers drive the wrong way. (BUG-2044, UXR-02)
- **Medium:** Driver status updates take 20–60 minutes to appear on the dispatcher dashboard, so delivered stops still show as "in progress." Taken together with the reassignment delay, this means sync can't be trusted in either direction. (BUG-2072, UXR-09)

### 4. Algorithmic Curation (Route Optimization)

The route optimizer doesn't know about real-world conditions such as road closures, traffic or how to reach a particular stop. Experienced drivers override it every day, which cancels out a core part of the product's value.

- **High:** Routes ignore road closures, one-way streets and access details such as rear loading docks, and drivers can't save local corrections. The bug is logged as Medium, but it is rated High here because drivers work around it every day. (BUG-2068, UXR-05)

---

**Minor Technical Debt:** In dense urban areas the GPS pin drifts by up to 200m, which triggers incorrect "arrived at stop" detection (BUG-2085). The onboarding tutorial can't be reopened after first launch, and there is no in-app help for reporting a failed delivery (BUG-2090).