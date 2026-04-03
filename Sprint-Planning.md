# Sprint Planning

This document records the **weekly sprint goals, assigned user stories, and development progress** for the Breeze-Seas project.

Riskier features and milestone-critical requirements were prioritized earlier in development.

---

# Sprint Overview

| Sprint | Dates | Focus | Status |
|------|------|------|------|
| Sprint 1 | Feb 5 – Feb 11 | Project setup and architecture planning | Completed |
| Sprint 2 | Feb 12 – Feb 25 | System design and UI mockups | Completed |
| Sprint 3 | Feb 26 – Mar 4 | Core UI implementation | Completed |
| Sprint 4 | Mar 5 – Mar 13 | Logic integration and milestone prototype | Completed |

Stories marked **✓** represent milestone-critical features.

---

# Sprint 1 — Project Setup  
**Feb 5 – Feb 11**

## Sprint Goal
Establish project structure and define the system architecture.

## SCRUM Questions

**What did we plan to do?**
- Create CRC cards for major classes
- Organize GitHub repository
- Upload user stories as issues
- Assign story points and risk levels

**What was completed?**
- CRC cards created for major components
- GitHub repository structure finalized
- Product backlog uploaded to GitHub
- Story point estimation completed

**What challenges did we face?**
- Determining responsibilities for several core classes
- Defining relationships between components early in design

---

# Sprint 2 — Design Refinement  
**Feb 12 – Feb 25**

## Sprint Goal
Finalize architecture and prepare UI design for implementation.

## SCRUM Questions

**What did we plan to do?**
- Expand CRC cards
- Develop UI mockups
- Create storyboard flows
- Assign development responsibilities

**What was completed?**
- CRC cards refined and expanded
- Figma UI mockups created
- Storyboard sequences finalized
- Development tasks distributed across team members

**What challenges did we face?**
- Ensuring consistency between UI design and system architecture
- Planning navigation structure across multiple roles

---

# Sprint 3 — Core UI Implementation  
**Feb 26 – Mar 4**

## Sprint Goal
Implement the main UI structure and navigation flows for the application.

## Assigned User Stories

| Member | User Stories |
|------|------|
| **Bryant Liu** | ✓ US 01.01.03 — See a list of events to join<br>✓ US 01.01.01 — Join the waiting list<br>✓ US 01.01.02 — Leave the waiting list |
| **Ahmed Jama** | ✓ US 01.02.03 — Event registration history<br>✓ US 01.05.02 — Accept invitation<br>✓ US 01.05.03 — Decline invitation<br>✓ US 01.05.01 — Replacement draw opportunity |
| **Alan Yu** | ✓ US 02.01.01 — Create event with QR code<br>✓ US 02.01.04 — Set registration period<br>✓ US 02.03.01 — Optional waiting list capacity |
| **Abhinav Bhattarai** | ✓ US 02.02.01 — View waiting list entrants<br>✓ US 02.05.02 — Run lottery draw<br>✓ US 02.05.03 — Replacement draw |
| **Osman Akman** | ✓ US 01.02.01 — Provide personal information<br>✓ US 01.02.02 — Update profile<br>✓ US 01.02.04 — Delete profile |
| **Guang Hua Liang** | ✓ US 03.04.01 — Browse all events<br>✓ US 03.08.01 — View system logs |

## Sprint Outcome
The team successfully implemented the **core UI screens and navigation structure** for entrant, organizer, and admin roles.

---

# Sprint 4 — Prototype Integration  
**Mar 5 – Mar 13**

## Sprint Goal
Integrate UI components with application logic and prepare the milestone prototype.

## Assigned User Stories

| Member | User Stories |
|------|------|
| **Bryant Liu** | ✓ Event browsing interface<br>✓ Join/leave waiting list functionality |
| **Ahmed Jama** | ✓ Ticket history interface<br>✓ Accept/decline invitation flow<br>✓ Replacement user notify |
| **Alan Yu** | ✓ Event creation logic<br>✓ Registration configuration<br>✓ Waiting list capacity configuration |
| **Abhinav Bhattarai** | ✓ Organizer waiting list interface<br>✓ Lottery interface<br>✓ Replacement draw functionality |
| **Osman Akman** | ✓ User profile management<br>✓ Notification preferences<br>✓ Profile editing |
| **Guang Hua Liang** | ✓ Administrator event browsing<br>✓ System log viewing interface |

## Sprint Outcome
The prototype now supports the **core application flows**, including:

- Event discovery
- Waiting list participation
- Ticket management
- Organizer lottery selection
- Administrator monitoring tools
# Sprint 5 — Final Integration, Testing, and Deliverable Completion  
**Mar 14 – Apr 6**

## Sprint Goal
Complete the remaining milestone work required for the final deliverable by focusing on unfinished user stories, integration stability, testing, documentation quality, and final demo readiness.

Following the halfway checkpoint, the team shifted from prototype construction to **feature completion, refinement, validation, and project packaging**. This sprint prioritized unfinished stories that directly affected the final system completeness, role coverage, and presentation quality for the final submission.

---

## Sprint Priorities
1. Complete as many remaining user stories as possible across entrant, organizer, and administrator roles.
2. Strengthen integration between UI, controllers, models, and Firebase-backed data flows.
3. Improve project quality through debugging, refinement, and verification of implemented features.
4. Finalize documentation artifacts required for Part 4, including updated backlog, UML, mockups, and wiki content.
5. Prepare the application for the final demonstration by ensuring core flows are functional and coherent.

---

# Week 1 — Assignment and Final Sprint Planning  
**Mar 14 – Mar 20**

## Weekly Goal
Establish the post-checkpoint plan, assign the remaining unfinished user stories, and organize the final phase of development.

## Assigned User Stories

| Member | Assigned User Stories |
|------|------|
| **Bryant Liu** | US 01.01.04 — Filter events based on availability and event capacity<br>US 01.01.05 — Search for events by keyword<br>US 01.01.06 — Use keyword search together with filtering<br>US 01.05.04 — View how many entrants are on the waiting list<br>US 02.02.03 — Enable or disable geolocation requirement |
| **Osman Akman** | US 01.02.04 — Delete my profile<br>US 01.05.06 — Receive invitation to join a private event waiting list *(shared)*<br>US 01.06.01 — View event details by scanning a QR code<br>US 01.09.01 — Receive notification when invited as a co-organizer |
| **Ahmed Jama** | US 01.05.07 — Accept or decline a private event waiting list invitation<br>US 01.08.01 — Post a comment on an event<br>US 01.08.02 — View comments on an event<br>US 02.01.02 — Create a private event<br>US 02.01.03 — Invite entrants to a private event waiting list<br>US 02.08.01 — View and delete entrant comments<br>US 02.08.02 — Comment on events as organizer |
| **Abhinav Bhattarai** | US 01.05.05 — View lottery selection criteria or guidelines<br>US 01.05.06 — Receive invitation to join a private event waiting list *(shared)*<br>US 02.02.02 — View where entrants joined from on a map<br>US 02.06.04 — Cancel entrants who did not sign up<br>US 02.06.05 — Export final list of entrants to CSV<br>US 02.09.01 — Assign entrant as co-organizer |
| **Alan Yu** | US 02.04.01 — Upload event poster<br>US 02.04.02 — Update event poster |
| **Guang Hua Liang** | US 03.01.01 — Remove events<br>US 03.02.01 — Remove profiles<br>US 03.03.01 — Remove images<br>US 03.05.01 — Browse profiles<br>US 03.06.01 — Browse uploaded images<br>US 03.07.01 — Remove organizers that violate app policy<br>US 03.09.01 — Admin can also act as organizer or entrant<br>US 03.10.01 — Remove event comments that violate policy |

## SCRUM Questions

### What did we plan to do?
- Review all incomplete stories remaining after the halfway checkpoint
- Assign unfinished work based on earlier ownership and subsystem familiarity
- Prioritize features needed for final role completeness
- Prepare the final sprint structure for implementation and integration

### What was completed?
- The team reviewed remaining entrant, organizer, and administrator stories
- Story ownership was finalized for the last phase of development
- Work was distributed according to each member’s previous implementation area
- The final sprint scope was established for the Part 4 deliverable

### What challenges did we face?
- There were many unfinished stories still spanning all three roles
- Some stories had dependencies on previously implemented components
- Final-sprint planning had to balance implementation, testing, and documentation work at the same time

---

# Week 2 — Feature Completion and Integration  
**Mar 21 – Mar 27**

## Weekly Goal
Continue implementing assigned unfinished user stories and integrate them into the existing application structure.

## Focus Areas
- Entrant feature completion
- Organizer workflow expansion
- Administrator moderation and browsing features
- Integration of new screens and flows with existing controllers and data models

## SCRUM Questions

### What did we plan to do?
- Continue implementation of assigned user stories
- Connect new UI components to underlying logic and Firebase data flows
- Refine role-specific navigation and behaviour
- Reduce the number of incomplete features before final testing

### What was completed?
- Team members continued work on their assigned entrant, organizer, and administrator features
- Integration work progressed between fragments, adapters, and supporting logic classes
- Multiple feature areas were incorporated into the broader application structure
- The project moved closer to full role coverage across the system

### What challenges did we face?
- Some features required multi-step workflows and could not be completed in isolation
- Firebase-backed functionality required extra validation during integration
- Changes in one role flow sometimes affected related screens or dependent behaviour elsewhere in the app

---

# Week 3 — Testing, Refinement, and Documentation Alignment  
**Mar 28 – Apr 3**

## Weekly Goal
Stabilize implemented features, improve testing confidence, and align technical documentation with the current state of the project.

## Focus Areas
- Debugging integrated features
- Verifying expected data flow and role behaviour
- Updating UML, backlog, wiki pages, and related Part 4 artifacts
- Reviewing consistency across implementation and documentation

## SCRUM Questions

### What did we plan to do?
- Test implemented flows more carefully across roles
- Fix integration bugs and logic inconsistencies
- Verify that data is retrieved, updated, and displayed correctly
- Update project documentation to match the system as implemented

### What was completed?
- The team reviewed implemented features for stability and correctness
- Documentation updates began for the final checkpoint materials
- Work progressed on aligning backlog items, UML content, and other wiki records with the actual project state
- Greater attention was given to logic and data flow, not only UI presence

### What challenges did we face?
- Final testing revealed that some features needed stronger validation beyond simple UI interaction
- Keeping implementation artifacts and documentation synchronized required careful manual review
- Logic-heavy flows required more time to validate than basic screen navigation

---

# Week 4 — Final Consolidation and Submission Preparation  
**Apr 4 – Apr 6**

## Weekly Goal
Package the project for final submission by completing final refinements, improving readiness for demo, and finishing Part 4 documentation.

## Focus Areas
- Final cleanup and polishing
- Final documentation edits
- Demo flow preparation
- Submission readiness review

## SCRUM Questions

### What did we plan to do?
- Finalize remaining Part 4 wiki content
- Review the project for consistency and completeness
- Ensure the final build supported the major entrant, organizer, and administrator flows
- Prepare the application and documentation for final presentation and submission

### What was completed?
- The team consolidated the project into a submission-ready state
- Final documentation updates were incorporated into the wiki
- The application was reviewed with final deliverable expectations in mind
- Work during this period focused on presentation quality, consistency, and final project packaging

### What challenges did we face?
- The final days combined implementation, testing, polishing, and documentation work under a tight deadline
- Final review required attention to both technical completeness and deliverable quality
- The team had to ensure that the demo, wiki, backlog, UML, and implemented features all told a consistent project story

---

# Sprint 5 Outcome
Sprint 5 served as the **project completion sprint**, where the team moved from a working prototype toward a more complete and submission-ready application.

Across these weeks, the team focused on:
- completing unfinished user stories
- integrating new features into the broader system
- improving stability and validation
- aligning documentation with the implemented project
- preparing the final deliverable for evaluation

This sprint represents the transition from **prototype milestone delivery** to **final project packaging and refinement**.

---

# Final Sprint Notes
Since Sprint 5 ended on the final project due date, it functioned as both:
- the final development sprint, and
- the final project consolidation period

As a result, this sprint included not only implementation work, but also:
- cleanup and polishing
- documentation alignment
- testing improvements
- final demo preparation
- submission packaging