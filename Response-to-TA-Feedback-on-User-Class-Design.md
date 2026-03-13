### Response to TA Feedback on User Class Design

We evaluated the suggestion to introduce a superclass `User` with subclasses such as `Entrant`, `Organizer`, and `Admin`. However, in our application, these roles are not mutually exclusive. A single user can act as an entrant (joining events), an organizer (creating events), and, depending on system permissions, an administrator.

Because the same person can perform multiple roles simultaneously, dividing them into subclasses would introduce unnecessary complexity and tighter coupling between classes that would frequently need to interact. Instead, we represent a single `User` entity with role capabilities, allowing the system to enable different behaviors based on context rather than class inheritance.

This design keeps responsibilities centered around the concept of a user while avoiding duplicate class hierarchies and complex role transitions.