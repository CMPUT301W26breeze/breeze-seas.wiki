# Sprint Planning

This document records weekly sprint goals, assigned user stories, and development progress.  
Riskier features and core system functionality were prioritized early in development.

---

# Sprint Summary

| Sprint | Dates | Goal | Status |
|------|------|------|------|
| Sprint 1 | Feb 5 – Feb 11 | Project setup and design planning | Completed |
| Sprint 2 | Feb 12 – Feb 25 | Finalize architecture and UI design | Completed |
| Sprint 3 | Feb 26 – Mar 4 | Implement core UI components for milestone stories | Completed |
| Sprint 4 | Mar 5 – Mar 13 | Integrate UI with application logic and complete milestone prototype | Completed |

Stories marked **✓** represent higher-risk or milestone-critical requirements.

---

# Sprint 1 — Project Setup (Feb 5 – Feb 11)

## Sprint Goal
Establish project structure and plan the system architecture.

## Weekly SCRUM Focus
- Define responsibilities of core classes
- Identify high-risk areas of the system
- Organize development workflow and repository

## Work Completed
- CRC cards created for major system components
- GitHub repository structure established
- User stories uploaded as GitHub Issues
- Risk levels and story points assigned

## Outcome
The team established the architectural design needed to begin implementation.

---

# Sprint 2 — Design Refinement (Feb 12 – Feb 25)

## Sprint Goal
Finalize system architecture and UI design.

## Weekly SCRUM Focus
- Expand CRC cards and responsibilities
- Develop UI mockups and storyboard flows
- Prepare development environment

## Work Completed
- Expanded CRC cards
- Completed storyboard flows
- Created UI mockups in Figma
- Organized GitHub issues and task assignments

## Outcome
The system architecture and UI design were finalized and ready for development.

---

# Sprint 3 — Core UI Implementation (Feb 26 – Mar 4)

## Sprint Goal
Implement the main UI structure and navigation for the application.

## Risk-Prioritized Stories

### Bryant Liu
- ✓ **US 01.01.03** — See a list of events to join  
- ✓ **US 01.01.01** — Join the waiting list for a specific event  
- ✓ **US 01.01.02** — Leave the waiting list for a specific event  

### Ahmed Jama
- ✓ **US 01.02.03** — View event registration history  
- ✓ **US 01.05.02** — Accept invitation when selected  
- ✓ **US 01.05.03** — Decline invitation when selected  
- ✓ **US 01.05.01** — Replacement draw opportunity  

### Alan Yu
- ✓ **US 02.01.01** — Create event with QR code  
- ✓ **US 02.01.04** — Configure registration period  
- ✓ **US 02.03.01** — Optional waiting list capacity limit  

### Abhinav Bhattarai
- ✓ **US 02.02.01** — View waiting list entrants  
- ✓ **US 02.05.02** — Run lottery draw  
- ✓ **US 02.05.03** — Replacement draw  

### Osman Akman
- ✓ **US 01.02.01** — Provide personal information  
- ✓ **US 01.02.02** — Update personal information  
- ✓ **US 01.02.04** — Delete profile  

### Guang Hua Liang
- ✓ **US 03.04.01** — Browse all events  
- ✓ **US 03.08.01** — View system logs  

## Outcome
The primary UI screens and navigation flows for entrant, organizer, and admin roles were implemented.

---

# Sprint 4 — Prototype Integration (Mar 5 – Mar 13)

## Sprint Goal
Integrate UI with application logic and prepare the milestone prototype.

## Weekly SCRUM Focus
- Connect UI components to Firestore data
- Implement ticket status flows
- Stabilize navigation and application logic

## Risk-Prioritized Stories

### Bryant Liu
- ✓ Event browsing interface
- ✓ Join / Leave waiting list functionality

### Ahmed Jama
- ✓ Ticket history system
- ✓ Accept / Decline invitation flow
- ✓ Replacement draw ticket behavior

### Alan Yu
- ✓ Event creation logic
- ✓ Registration configuration
- ✓ Waiting list capacity configuration

### Abhinav Bhattarai
- ✓ Organizer waiting list interface
- ✓ Lottery system implementation
- ✓ Replacement draw interface

### Osman Akman
- ✓ User profile management
- ✓ Notification preferences
- ✓ Profile editing

### Guang Hua Liang
- ✓ Administrator event browsing
- ✓ System log viewing interface

## Outcome
The milestone prototype supports key user flows for entrants, organizers, and administrators, including event discovery, waiting list management, ticket handling, and organizer lottery management.


