# Meeting Minutes — March 12, 2026

## Attendance
- [x] Abhinav Bhattarai
- [x] Ahmed Jama
- [x] Alan Yu
- [x] Bryant Liu
- [x] Guang Hua Liang
- [x] Osman Akman

---

## Topics Discussed
- Feedback from the TA regarding usability and testing improvements
- Scrolling behavior issues on the Sign-Up page
- Testing strategies for verifying app behavior
- Correct behavior for organizer-created events in the UI

---

## Decisions
- The **Sign-Up page must properly scroll when the keyboard is visible**, ensuring users can access and fill in all fields including the phone number.
- The team should implement **intent testing and data flow testing** to verify that activities and fragments correctly pass and receive data.
- The **Organize tab should only display events created by the current user** (identified by the device/phone user).
- Events created by a user **should not appear in the Explore tab for that same user**, preventing organizers from seeing their own events in the public browsing list.

---

## Action Items
| Task | Responsible |
|-----|-------------|
| Fix Sign-Up page scrolling issue when keyboard appears | Team |
| Implement intent tests for activity and fragment data passing | Team |
| Ensure Organize tab filters events by the current user | Team |
| Prevent organizers from seeing their own events in Explore | Team |