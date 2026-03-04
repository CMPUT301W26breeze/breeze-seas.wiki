# Sprint Planning and Reviews

This document records the sprint planning and development progress for the Breeze-Seas project.

The team follows weekly development sprints aligned with lab sessions. Each sprint defines a goal, the user stories being worked on, and the responsible team members.

Stories marked **✓** were prioritized for the **Half-Way Checkpoint** milestone.

---

# Sprint 1 — Project Setup
**Feb 5 – Feb 11**

## Sprint Goal
Establish project structure and complete initial design planning.

## Work Completed
- Created CRC cards for core system classes
- Defined responsibilities and collaborators for major components
- Created initial UI mockups using Figma
- Organized the GitHub repository
- Uploaded all user stories as GitHub Issues
- Assigned risk levels and story points to user stories

## Outcome
The team established the system design and project structure necessary to begin implementation.

---

# Sprint 2 — Design Refinement
**Feb 12 – Feb 25**

## Sprint Goal
Refine system design and prepare the project for implementation.

## Work Completed
- Expanded and refined CRC cards
- Created storyboard sequences for major user flows
- Continued developing UI mockups in Figma
- Organized GitHub issues and development priorities
- Defined responsibilities for each team member

## Outcome
The system architecture and UI design were finalized, allowing development of the prototype to begin.

---

# Sprint 3 — UI Implementation
**Feb 26 – Mar 4**

## Sprint Goal
Begin implementing the user interface components for the application prototype.

## Work Focus
This sprint focuses primarily on implementing the **UI structure and navigation flow** of the application.  
Screens are being built for entrants, organizers, and administrators. Backend functionality and Firestore integration will be connected in later stages.

## Stories Being Worked On

### Bryant Liu
- ✓ US 01.01.03 — See a list of events to join
- ✓ US 01.01.01 — Join the waiting list for a specific event
- ✓ US 01.01.02 — Leave the waiting list for a specific event

### Ahmed Jama
- ✓ US 01.02.03 — View history of events registered for
- ✓ US 01.05.02 — Accept invitation when selected
- ✓ US 01.05.03 — Decline invitation when selected
- ✓ US 01.05.01 — Receive another chance if a selected entrant declines

### Alan Yu
- ✓ US 02.01.01 — Create a new event and generate promotional QR code
- ✓ US 02.01.04 — Set a registration period
- ✓ US 02.03.01 — Optionally limit the number of entrants in the waiting list

### Abhinav Bhattarai
- ✓ US 02.02.01 — View the list of entrants on the waiting list
- ✓ US 02.05.02 — Run the lottery to sample entrants
- ✓ US 02.05.03 — Draw a replacement entrant if someone declines

### Osman Akman
- ✓ US 01.02.01 — Provide personal information
- ✓ US 01.02.02 — Update personal information
- ✓ US 01.06.01 — View event details by scanning a QR code
- ✓ US 01.06.02 — Sign up for an event using a QR code

### Guang Hua Liang
- ✓ US 03.04.01 — Browse all events
- ✓ US 03.08.01 — View system logs and notification logs

## Status
UI components and screen layouts are currently being implemented.  
Core navigation and interface elements are being prepared for integration with backend logic.

---

# Sprint 4 — Continued Prototype Development
**Mar 5 – Mar 11**

## Sprint Goal
Continue implementing core UI components and begin connecting interface elements to application logic.

## Work Focus
This sprint continues the development of the prototype interface and prepares the application structure for Firestore integration.

## Stories Being Worked On

### Bryant Liu
- ✓ US 01.01.03 — Event browsing interface
- ✓ US 01.01.01 — Join waiting list interaction
- ✓ US 01.01.02 — Leave waiting list interaction

### Ahmed Jama
- ✓ US 01.02.03 — Ticket history interface
- ✓ US 01.05.02 — Accept invitation interaction
- ✓ US 01.05.03 — Decline invitation interaction
- ✓ US 01.05.01 — Replacement draw notification interface

### Alan Yu
- ✓ US 02.01.01 — Event creation interface
- ✓ US 02.01.04 — Registration configuration
- ✓ US 02.03.01 — Waiting list capacity configuration

### Abhinav Bhattarai
- ✓ US 02.02.01 — Organizer waiting list view
- ✓ US 02.05.02 — Lottery interface
- ✓ US 02.05.03 — Replacement draw interface
- ✓ US 02.06.01 - View chosen entrants who are invited (Pending).


### Osman Akman
- ✓ US 01.02.01 — User profile interface
- ✓ US 01.02.02 — Profile update interface
- ✓ US 01.04.03 - Opt out of receiving admin/organizer notifications.
- ✓ US 01.04.01 / 01.04.02 - Receive notifications when chosen or not chosen.
- ✓ US 02.05.01 / US 02.07.01 / 02.07.02 / 02.07.03 - (Organizer) Send notifications to Waitlist, Selected, or Cancelled entrants.
- ✓ US 01.06.01 — QR event scanning interface
- ✓ US 01.06.02 — Event sign-up via QR code

### Guang Hua Liang
- ✓ US 03.04.01 — Admin event browsing interface
- ✓ US 03.08.01 — Admin system logs interface

## Status
The prototype interface is continuing to evolve as screens and interactions are implemented. Backend connectivity and full feature logic will continue to be developed after the UI structure is established.

