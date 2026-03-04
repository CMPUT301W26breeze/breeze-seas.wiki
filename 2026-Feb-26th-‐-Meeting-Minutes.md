# Meeting Minutes — February 26, 2026

## Attendance
- [x] Abhinav Bhattarai
- [x] Ahmed Jama
- [x] Alan Yu
- [x] Bryant Liu
- [x] Guang Hua Liang
- [x] Osman Akman

---

## Topics Discussed
- Reflection on progress: what went well and what went wrong during the previous development phase.
- Starting next week, **mini demos** will be held where each team member showcases the work they completed.
- Review and discussion of **Project Part 2 feedback**.

---

## Feedback from Project Part 2

### CRC Cards
- The **User class should be split into three subclasses**:
  - Entrant
  - Organizer
  - Admin
- System design should aim for:
  - **High cohesion**
  - **Low coupling**

Definitions discussed:

- **Cohesion** – how closely related the responsibilities of a class are.
  - Low cohesion means a class has **too many unrelated responsibilities**.
- **Coupling** – how dependent a class is on other classes.
  - High coupling means a class **interacts heavily with many other classes**.

The goal is to design classes that are **focused in responsibility and minimally dependent on other components**.

---

## Clarification on User Stories
- User stories are intentionally written **vaguely**.
- Developers are expected to **ask the project manager for clarification when needed**.

---

## Expectations for Project Part 3

### Codebase Prototype
- A **functional prototype** should be implemented.
- The prototype should complete **approximately half of the selected user stories**.
- The codebase must follow a **consistent coding convention**.
  - Implementation style and structure should remain consistent across the project.

### Javadoc Documentation
- All classes, interfaces, and methods must be documented.
- Each method should include documentation for:
  - Parameters
  - Return values

### Unit Testing
- Unit tests should be written for **all functions or methods that can be tested independently**.
- UI tests should focus on **data manipulation and behavior**, not just visual UI functionality.
- Consider using a **thread sleeper mechanism** when waiting for asynchronous Firebase responses during testing.

### UML Diagram
- Create a UML diagram documenting:
  - Classes
  - Relationships between classes.

### Product Backlog
- User stories should be organized into workflow sections such as:
  - Work in Progress
  - Review
  - Completed.

### UI Mockups and Storyboards
- Update UI mockups and storyboard sequences **if the interface changes significantly**.

### Sprint Planning and Review
- Maintain meeting minutes for every meeting.
- Record each team member's contributions regularly.

### Tool Usage
- **GitHub should be the primary collaboration tool**.
- Avoid last-minute development (“fire drills”), which can cause merge conflicts in the main branch.
- Instead:
  - Work consistently throughout the sprint.
  - Commit and merge changes regularly.




