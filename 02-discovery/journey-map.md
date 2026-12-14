# Future-State Journey Map: RouteLogic Velocity

**Persona:** Fleet dispatcher at a regional delivery company or 3PL, coordinating a team of drivers in real time.
**Goal:** Keep every route moving and every delivery on time, adjusting live to delays, breakdowns and failed drops.
**Friction:** Reassignments take 8 to 15 minutes to reach drivers and the board shows stale status, so dispatch runs on WhatsApp and phone calls instead of RouteLogic.
**Strategy:** Strip & accelerate. Reclaim operational simplicity by stripping away legacy noise and ensuring the tool is the fastest for everyday work.
**Value proposition:** For frontline fleet coordinators at regional delivery companies, we will make real-time dispatch the fastest path in RouteLogic, with the core daily jobs a step away and enterprise compliance and reporting still there but out of their way, because our largest account is trialing a leaner competitor now.

## Timeline

```
 TODAY (workaround)                                   FUTURE STATE (Velocity)
 WhatsApp + phone + stale board      ─────────────▶   One trusted dispatch view

  ①  START OF SHIFT  ──▶  ②  SPOT THE PROBLEM  ──▶  ③  REASSIGN  ──▶  ④  CLOSE THE LOOP
  Board is accurate        Live status, alerts       Driver gets it      Record updates
  at a glance              surface exceptions        in seconds          itself
```

## The four stages

1. **Start of shift: see the whole fleet at once**
   - **User action:** Opens a focused dispatch view → sees every driver, route and stop status without menus.
   - **Internal state:** "I can trust this board, I don't need to ring round first."
   - **Pain point addressed:** Board shows "in progress" for stops delivered an hour ago (UXR-09, BUG-2072).

2. **Spot the problem: exceptions come to the dispatcher**
   - **User action:** Gets an alert for a late or failed stop → acts before the customer calls.
   - **Internal state:** "I'm ahead of the problem, not chasing it."
   - **Pain point addressed:** Status lag and silent failures hide problems until too late (BUG-2072, BUG-2061).

3. **Reassign: one action, delivered in seconds**
   - **User action:** Drags a stop to another driver → driver gets a push notification instantly.
   - **Internal state:** "Done. No WhatsApp message, no follow-up call."
   - **Pain point addressed:** 8–15 minute reassignment delay; drivers act on stale routes (UXR-02, BUG-2044).

4. **Close the loop: the record stays true without re-entry**
   - **User action:** Driver marks delivered in one tap → board and reports update automatically.
   - **Internal state:** "What I see is what happened. Reporting is accurate for once."
   - **Pain point addressed:** Three-tap completion pushes drivers to text instead, leaving gaps (UXR-01, BUG-2055).

Enterprise compliance and reporting stay available to admins, one click away, outside the dispatcher's main view.

## Three competitive advantages over the manual workaround

1. **Faster than a message:** a reassignment reaches the driver sooner than typing it into a WhatsApp group.
2. **One source of truth:** status, routes and proof of delivery live in one place, so nothing is re-entered after the shift.
3. **Better data for the business:** dispatch happens inside RouteLogic, so the reporting the enterprise bought finally reflects reality.
