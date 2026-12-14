# Future-State Journey Map: RouteLogic Velocity

**Persona:** Fleet dispatcher: the frontline coordinator who assigns and reassigns drivers' routes in real time.
**Goal:** Get route changes to drivers in time to act on them, and trust the board to show the true status of every stop.
**Friction:** Reassignments take 8 to 15 minutes to reach drivers and the board shows stale status, so a WhatsApp group has become the real system (UXR-02, BUG-2044, BUG-2072).
**Strategy:** Strip & accelerate. Reclaim operational simplicity by stripping away legacy noise and ensuring the tool is the fastest for everyday work.
**Value proposition:** For frontline fleet coordinators, we will make RouteLogic the fastest tool for everyday work by stripping the distractions from the core daily actions and keeping the high-end enterprise capabilities available but out of their way, because our largest enterprise account is already trialing a leaner competitor.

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

The high-end enterprise capabilities stay available, out of the everyday user's way.

## Three competitive advantages over the manual workaround

1. **Faster reassignments:** drivers get a route change in seconds, with no separate WhatsApp message.
2. **One source of truth:** status, routes and proof of delivery live in one place, not across WhatsApp, texts and paper.
3. **Better data for the business:** dispatch happens inside RouteLogic, so the admin reporting enterprise buyers value (UXR-10) reflects what happened.
