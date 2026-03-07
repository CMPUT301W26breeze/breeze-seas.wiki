# March 5th, 2026
### Attendance
- [x] Abhinav
- [x] Ahmed
- [x] Alan
- [x] Bryant
- [x] Guang
- [x] Osman
### Takeaways
- QR Code scan button should be on the main menu.
- Helpful libraries in implementing QR Code:
    - zxing.BarcodeFormat
    - zxing.ResultPoint
- Need UML diagrams for each fragment
- Make sure UML diagrams is submitted in a non-lossy format (like png or svg) (not jpeg)
- Options to store images in the database:
    1. Use a third-party image hosting service/website (find free APIs) (store image url in firebase)
    2. Pay for firebase storage
    3. Compress image data, convert into base64, and store in firebase:
        - Uses bitmap.compress()
        - May need to use firebase blob

