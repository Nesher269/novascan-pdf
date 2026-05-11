# Privacy Policy — NovaScan PDF

**Effective date:** 2026-05-11

NovaScan PDF is designed with privacy at its core. This policy explains what data we collect and how it's used. The short answer is **none**.

## Data we collect

**None.** NovaScan PDF does not collect, transmit, store, or analyze any personal data or document content.

- We do **not** track usage.
- We do **not** use analytics SDKs.
- We do **not** make network requests.
- We do **not** create or require user accounts.
- We do **not** access your contacts, calendar, location, camera, microphone, or any other system resource beyond the PDF files you explicitly drop into the app.

## How your PDFs are handled

All PDF processing — merging, rotation detection, blank-page detection, midpoint detection — happens **entirely on your Mac**, using Apple's PDFKit and Vision frameworks. Your scanned documents never leave your device.

Output PDFs are written next to the source PDF you provided, with a `_combined.pdf` suffix. NovaScan PDF does not retain references to your files after processing.

## In-App Purchase

The "Unlock Pro" in-app purchase is processed by Apple via StoreKit. Apple's privacy policy applies to that transaction. NovaScan PDF receives only a binary "purchased / not purchased" entitlement from Apple — no payment details, no personal information.

## App Sandbox

NovaScan PDF runs inside macOS App Sandbox with the `user-selected.read-write` entitlement. This means the app can only access PDF files you explicitly drop or open through the file picker — it has no other filesystem access.

## Changes to this policy

If this policy changes, the new version will be published in this repository and the effective date updated. Users will not be retroactively affected.

## Contact

Questions about this privacy policy: **lioramsallem [at] hotmail [dot] com**

---

© 2026 Lior Amsallem. All rights reserved.
