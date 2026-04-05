# Meeting Minutes — April 2, 2026

## Attendance
- [x] Abhinav Bhattarai
- [x] Ahmed Jama
- [x] Alan Yu
- [x] Bryant Liu
- [x] Guang Hua Liang
- [x] Osman Akman

---

## Topics Discussed
- Final progress check on user stories
- UI polish and consistency issues
- Testing improvements based on feedback
- Final UML updates
- Demo preparation and coordination

---

## Progress Update
- All core user stories have been implemented.
- The application is functionally complete.
- Remaining work is focused on:
  - UI consistency and polish
  - improving test coverage
  - refining UML diagrams and documentation

---

## UI / UX Improvements
- The app currently feels inconsistent across screens.
- Issues identified:
  - buttons lack visual hierarchy (all look the same)
  - inconsistent dialog styles (default Android vs custom)
  - spacing and layout inconsistencies

### Action Items
- standardize button styles (primary, secondary, destructive)
- replace default Android dialogs with a consistent design
- unify spacing and layout across all screens
- ensure event cards look consistent across Explore, Tickets, and Organizer pages

---

## Testing Improvements
- Tests must move beyond basic UI checks.
- Focus should be on:
  - data flow verification
  - correct data mapping from database to UI
  - behavior after actions (e.g., accept/decline, join/leave waitlist)

### Action Items
- add unit tests for logic-heavy classes (Event, User, status-related classes)
- add meaningful tests for TicketDB and organizer flows
- implement async-safe testing (e.g., waiting for Firebase callbacks)

---

## UML Updates
- UML diagram needs final refinement:
  - add multiplicities (1, 0..*)
  - include missing relationships (User–Event, Admin–User, Admin–Event)
  - label all relationships (e.g., uses, manages, organizes)

---

## Demo Planning
- Demo should follow a clear user flow:
  - explore → join event → ticket flow → organizer actions
- Each member will present their own implemented features
- Focus on:
  - usability
  - smooth transitions
  - clean UI presentation

---

## Notes
- Final stage should prioritize:
  - polish over new features
  - consistency across the app
  - stability and reliability
- Ensure all deliverables (code, tests, UML, wiki) are complete and aligned