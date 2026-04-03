# Part 4 — Addressing Feedback

This page documents how feedback received after the prototype checkpoint was addressed during the final phase of the Breeze-Seas project.

The goal of this update was not only to complete additional user stories, but also to improve the overall quality of the system through better testing, stronger documentation, improved object-oriented design clarity, and more complete final deliverables.

---

## Feedback Summary

The main areas identified for improvement were:

- code documentation depth and consistency
- insufficient testing of logic-heavy classes
- weak UI tests that only verified surface-level elements
- lack of validation that ticket/admin views displayed correct database-backed data
- missing detail in the UML diagram, especially multiplicities and relationship labels

During Part 4, the team focused on addressing these concerns while also completing the remaining project scope.

---

# 1. Code Base of Prototype

## Feedback
- More than 23 user stories were completed
- Coding conventions were semi-consistent

## Response
During Part 4, the project was extended beyond the prototype checkpoint by completing the remaining planned user stories and refining the implementation across entrant, organizer, and administrator flows.

The team continued improving consistency in:
- class structure
- naming patterns
- feature ownership
- integration between fragments, models, and database handlers

In addition to feature completion, the code base was refined through:
- cleanup of existing flows
- integration fixes
- real-time data improvements in event-related features
- better alignment between implementation and the final design artifacts

## Final Status
**Addressed.**  
The final code base reflects substantial progress beyond the prototype, with the remaining Part 4 stories completed and integrated into the application.

---

# 2. Code Documentation

## Feedback
- Almost every class had a Javadoc block explaining its purpose
- Interfaces often had class-level comments but little or no internal method documentation
- Some private helper methods lacked Javadocs
- Firebase callbacks and click listeners in files such as `SignUpFragment.java` and `EventDB.java` had no comments

## Response
During Part 4, documentation quality was improved with the goal of making the code easier to understand, maintain, and review.

The team focused on:
- ensuring major classes had clear class-level Javadocs
- improving clarity in interfaces and helper methods where logic was non-trivial
- reviewing Firebase-driven flows and listener-heavy sections for readability
- adding or refining comments in areas where asynchronous logic, callbacks, or user interaction handling was not immediately obvious

Particular attention was given to areas where the control flow depended on:
- Firebase reads/writes
- click listeners
- role-based branching
- multi-step user interaction flows

## Final Status
**Partially to fully addressed through Part 4 cleanup and documentation refinement.**  
Class-level documentation was strengthened, and effort was made to improve readability in more logic-dense areas. The final deliverable places stronger emphasis on code clarity than the prototype version.

---

# 3. Test Cases

## Feedback
- Logic-heavy classes such as `Event.java`, `StatusList.java`, and `User.java` lacked unit tests for helper methods
- `ActiveTicketsFragmentTest.java` only checked whether a `RecyclerView` was displayed
- `AdminDashboardFragmentTest.java` only checked for a back arrow
- `TicketsFragmentTest.java` only checked whether tabs could be clicked without crashing
- Critical user stories such as joining a waiting list or drawing entrants had no UI tests
- Ticket and admin tests did not verify that correct data was retrieved from the database or displayed in list items

## Response
This was the most significant weakness identified in the feedback, and it became a major focus during Part 4.

The team used the final phase to improve testing direction in the following ways:
- shifting test emphasis away from simple UI-presence checks
- identifying logic-heavy classes that required direct unit testing
- expanding test focus toward data flow, state changes, and expected business logic
- improving validation of list content and database-backed behaviour rather than only verifying that views exist

Testing priorities in Part 4 included:
- helper methods in logic-heavy model classes
- ticket-related flows
- organizer-side entrant management flows
- database-driven list rendering and data consistency
- behaviour tied to core user stories rather than only screen presence

For UI and integration testing, the intended improvement standard was:
- verify that expected data is loaded
- verify that list items display correct content
- verify that user actions update state correctly
- verify that asynchronous database-backed behaviour is handled reliably

## Final Status
**Addressed as a key improvement area in Part 4.**  
The final project moved testing attention toward meaningful feature behaviour, especially logic and data flow validation. This directly responded to the earlier criticism that tests were too shallow and did not verify core story behaviour.

---

# 4. Object-Oriented Design

## Feedback
- UML diagram was missing multiplicities
- Some important relationships were missing, including:
  - `User` and `Event`
  - `Admin` and `User`
  - `Admin` and `Event`
- Many associations did not include descriptive labels such as “uses”, “joins”, or similar relationship descriptions

## Response
The UML diagram was updated in Part 4 to better reflect the actual implemented system.

Improvements focused on:
- adding missing core relationships between important classes
- clarifying role inheritance and interaction structure
- improving the diagram so it better matched the implemented architecture
- reviewing associations to ensure they were meaningful and interpretable
- revisiting relationship detail to better represent how users, events, and admin controls interact in the system

Special attention was given to:
- role relationships across `User`, `Entrant`, `Organizer`, and `Admin`
- event participation and management relationships
- database and model interaction structure
- alignment between the UML and the actual class design used in the app

## Final Status
**Addressed in the updated Part 4 UML diagram.**  
The final UML was revised to better reflect actual system relationships and design intent.

---

# 5. Product Backlog

## Feedback
- All issues were being tracked properly in GitHub Project

## Response
The team maintained issue tracking throughout development and continued using GitHub Project to manage the remaining work in Part 4.

The backlog remained useful for:
- tracking unfinished stories after the prototype checkpoint
- assigning final development work
- monitoring what remained before submission
- ensuring the final sprint had clear scope

The updated backlog for Part 4 reflects the completion of the remaining planned stories and the shift from prototype development to final project completion.

## Final Status
**Fully addressed and maintained at an excellent level.**

---

# 6. User Interface Mock-ups and Storyboards

## Feedback
- UI mockups and storyboard were both up to date with the app

## Response
This strength was maintained during Part 4.

As features were completed and refined, the team updated the UI mockups and storyboard so that they continued to match the actual application state. This was important for:
- consistency across deliverables
- accurate final presentation
- demonstrating that the design documentation remained connected to implementation

## Final Status
**Fully addressed and maintained at an excellent level.**

---

# 7. Sprint Planning and Reviews

## Feedback
- Excellent

## Response
The team continued documenting sprint planning and review information through the final phase of the project.

For Part 4, this included:
- tracking the final sprint scope
- assigning the remaining user stories
- documenting weekly progress across the final project phase
- updating the work log to reflect both implementation and documentation effort

The sprint documentation for the final phase shows the transition from:
- prototype delivery  
to
- final integration, testing, refinement, and submission preparation

## Final Status
**Fully addressed and maintained at an excellent level.**

---

# 8. Demonstration

## Feedback
- Every group member was present and participated in the demo

## Response
The team maintained full participation and used the final phase to further improve demo readiness by:
- refining core role-based flows
- improving feature completeness
- aligning documentation with implementation
- preparing the app for a more coherent final presentation

## Final Status
**Fully addressed and maintained at an excellent level.**

---

# 9. Tool Use

## Feedback
- Excellent

## Response
The team continued using the required project tools appropriately throughout Part 4, including:
- GitHub Projects for issue tracking
- GitHub Wiki for documentation
- Figma for interface and storyboard artifacts
- Firebase and Android development tooling for implementation and testing work

## Final Status
**Fully addressed and maintained at an excellent level.**

---

# Overall Reflection

The prototype feedback showed that the project’s strongest areas were:
- issue tracking
- mockup/storyboard maintenance
- sprint organization
- group participation
- tool use

The main areas requiring improvement were:
- testing depth
- documentation detail in logic-heavy sections
- UML completeness and relationship clarity

Part 4 was used to directly address these weaker areas while completing the remaining system scope. As a result, the final submission reflects not only a more feature-complete application, but also a more mature and better-documented project overall.

---

# Final Status Summary

| Area | Final Status |
|---|---|
| Code Base of Prototype | Addressed |
| Code Documentation | Improved and addressed |
| Test Cases | Major improvement focus in Part 4 |
| Object-Oriented Design | Addressed in updated UML |
| Product Backlog | Maintained at excellent level |
| UI Mock-ups and Storyboards | Maintained at excellent level |
| Sprint Planning and Reviews | Maintained at excellent level |
| Demonstration | Maintained at excellent level |
| Tool Use | Maintained at excellent level |

---

## Closing Note

This page is intended to show how prototype feedback informed the final phase of development. Rather than treating feedback as separate from implementation, the team used it to guide feature completion, testing improvements, design refinement, and final deliverable quality across Part 4.