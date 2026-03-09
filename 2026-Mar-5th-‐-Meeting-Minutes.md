# Meeting Minutes — March 5, 2026

## Attendance
- [x] Abhinav Bhattarai
- [x] Ahmed Jama
- [x] Alan Yu
- [x] Bryant Liu
- [x] Guang Hua Liang
- [x] Osman Akman

---

## Topics Discussed
- QR code scanning feature placement within the application
- Libraries available for implementing QR code functionality
- UML diagram requirements for the project architecture
- Proper file formats for diagram submissions
- Possible approaches for storing event images

---

## Decisions
- The **QR code scan button should be accessible from the main navigation/menu** to make event entry easier for users.
- The team will evaluate **ZXing libraries** for QR code implementation.
- Each fragment should have a **corresponding UML diagram** to document its structure and relationships.
- UML diagrams must be submitted in a **non-lossy format such as PNG or SVG** to preserve clarity and readability.

---

## Technical Notes
Helpful QR code libraries identified:

- `zxing.BarcodeFormat`
- `zxing.ResultPoint`

These libraries may assist with scanning and decoding QR codes within the Android application.

---

## Options for Image Storage
The team discussed several methods for storing event images:

1. **Third-party image hosting service**
   - Use a free image hosting API
   - Store the returned **image URL in Firebase**

2. **Firebase Storage**
   - Upload images directly to Firebase Storage
   - Store the file reference in Firestore

3. **Base64 encoded images**
   - Compress image using `Bitmap.compress()`
   - Convert to **Base64**
   - Store in Firestore as a blob

Each option will be evaluated based on **cost, performance, and ease of integration**.

