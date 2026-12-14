# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Fleet dispatcher: the frontline coordinator who assigns and reassigns drivers' routes in real time.
- **Goal, what is this user ultimately trying to achieve?:** Get route changes to drivers in time to act on them, and trust the board to show the true status of every stop.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** When they reassign a route, the driver doesn't see it for 8 to 15 minutes and gets no push notification (BUG-2044). Driver status also lags 20 to 60 minutes on the dashboard (BUG-2072), so they can't trust the board.
- **External tools, the outside platforms or tools the user is forced to use:** A WhatsApp group used "as the real system" (UXR-02), plus texts from drivers (UXR-01) and phone calls to the office (UXR-03). Drivers keep their own backups: route screenshots (UXR-06) and paper manifests (UXR-12).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1) Reassign the route in RouteLogic, where the driver doesn't see it for 8 to 15 minutes (BUG-2044). 2) Use the WhatsApp group as the real system for coordinating with drivers (UXR-02). 3) Receive delivery updates by text, because drivers skip the three-screen "Mark delivered" flow (UXR-01). 4) When the app crashes mid-route, the driver calls and the office reads out the remaining stops (UXR-03).
- **Core frustration, the exact moment the process feels most “broken”:** The reassignment. The change is made in RouteLogic, but by the time the driver sees it, they have already driven the wrong way (UXR-02).
- **The evidence, a specific quote or behavior from the research that proves this:** "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02, fleet dispatcher, mid-size 3PL; supported by BUG-2044, Critical.)
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** [02-discovery/journey-map.md](journey-map.md)
