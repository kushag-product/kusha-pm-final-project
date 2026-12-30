# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A frontline delivery driver who repeats the same few actions up to 30 times a shift, often one-handed and outdoors.
- **Goal, what is this user ultimately trying to achieve?:** Finish each stop and move to the next without the app slowing him down or losing his work.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** He's standing at a doorstep in the rain with a package in one hand, and marking the stop delivered takes three taps across three screens. So he texts his dispatcher instead. Behind that is a deeper fear: on a long route the app might crash and wipe his remaining stops (BUG-2031)
- **External tools, the outside platforms or tools the user is forced to use:** The Doorstep Driver relies mainly on text messages to mark stops done, because the in-app flow takes three taps across three screens (UXR-01). They use phone calls to get their remaining stops back after a crash wipes them (UXR-03), and phone screenshots of the route because offline mode shows a blank route (UXR-06). Dispatch adds a WhatsApp group as "the real system" (UXR-02). Drivers don't use spreadsheets or Google Maps anywhere in the research.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Prepare backups before the shift: carry a paper manifest and screenshot the route in case the app crashes or loses signal (UXR-03, UXR-06).
Retake the proof-of-delivery photo up to three times, because the app never confirms the upload (UXR-07).
Text the dispatcher that the stop is done instead of tapping through three screens to mark it delivered (UXR-01).
Find the next stop on paper or a screenshot, since the app may be out of date or blank. This step is inferred from the research, not described directly.
If the app crashes, call dispatch and write down the remaining stops as they're read out (UXR-03).
- **Core frustration, the exact moment the process feels most “broken”:** The process feels most broken at the doorstep. The driver is standing in the rain with a package in one hand, and the app wants three taps across three screens to mark one stop delivered. They give up and text dispatch instead, which means the app that's supposed to record their work has become something they work around (UXR-01). Underneath that moment is a constant fear that, on a long route, the app will crash and wipe the rest of the day (UXR-03).
- **The evidence, a specific quote or behavior from the research that proves this:** Quote: five of the seven drivers in the focus group carry a paper manifest "just in case the app dies" (UXR-03).

Behavior: marking a stop delivered is the top frontline complaint, and drivers text the dispatcher instead of using the app (UXR-01, BUG-2055). All seven drivers said speeding up these core actions matters more than any new feature (UXR-12).
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** I saved the journey to 02-discovery/competitive-and-journey.md and pushed it to claude/youthful-turing-yiig2d.

---

## Future State Journey: The Doorstep Driver with Velocity

```
  STAGE 1              STAGE 2               STAGE 3                 STAGE 4
  START SHIFT ───────► AT THE DOORSTEP ────► SHIFT GOES SIDEWAYS ──► CLOSE OUT
  ─────────────        ───────────────       ───────────────────     ───────────
  One tap, route       One tap delivered,    Change alert,           Every stop
  saved offline        photo confirmed       crash-safe resume       already synced
  Feels: READY         Feels: IN FLOW        Feels: STEADY           Feels: DONE
  Retires: paper,      Retires: texts,       Retires: WhatsApp,      Retires: double
  screenshots          photo retakes         phone calls             entry
```

1. **Start Shift**
   - **User Action:** Tap "Start Route" on the home screen → the day begins in one step.
   - **Internal State:** Trusts the app holds the route → leaves the paper manifest behind.
   - **Pain Point Addressed:** Blank offline route (BUG-2050) → no daily screenshots needed.

2. **At the Doorstep**
   - **User Action:** Tap "Delivered" once and the photo confirms → back to the van in seconds.
   - **Internal State:** Package in hand, no menus to hunt → stays in flow.
   - **Pain Point Addressed:** Three-screen flow, failed uploads (BUG-2055, BUG-2061) → no texts or retakes.

3. **Shift Goes Sideways**
   - **User Action:** Gets an instant route-change alert; the app resumes after a crash → stays on course.
   - **Internal State:** No fear of losing the day → no reason to call dispatch.
   - **Pain Point Addressed:** Silent reassignments, crash wipe (BUG-2044, BUG-2031) → WhatsApp and calls retired.

4. **Close Out**
   - **User Action:** Finish the last stop with everything already synced → no end-of-shift catch-up.
   - **Internal State:** Certain the work was recorded → trusts the app again tomorrow.
   - **Pain Point Addressed:** Stale dispatch board (BUG-2072) → dispatch sees the real day.

### 3 Competitive Advantages over the Manual Workaround
1. **Faster than a text:** one tap beats typing a message one-handed in the rain.
2. **The work counts:** every stop reaches RouteLogic, feeding the board and the reports buyers paid for.
3. **Survives failures:** offline mode and crash recovery beat paper that misses live reassignments.
