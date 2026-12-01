# Carmel Marks Manager

A mobile-first, shared online school marks manager starter application for Mount Carmel High School, Dharur, Jagtial.

## Included
- 10th A, 10th B and 10th C class structure
- Seven subjects: Telugu, Hindi, English, Mathematics, Biology, Physics, Social Studies
- Configurable examination name and maximum marks per subject (20 by default)
- Student register with bulk name entry
- Teacher sign-in and administrator approval
- Shared Firestore storage
- Marks entry with maximum-mark validation
- Totals, percentages and competition ranking (ties share rank)
- Class result sheet and individual progress card
- PDF, Word (.docx), Excel (.xlsx) export and browser printing
- PWA manifest and service worker starter

## Important
This is a source project, not a published Google Play application. It must be configured with a Firebase project, tested with real school accounts, hosted over HTTPS, and packaged for Android (for example as a Trusted Web Activity) before Play Store submission.

## Setup
Follow `FIREBASE_SETUP.md` carefully. Keep account passwords private. Firebase web configuration is intended for client apps, but Firestore Security Rules are essential and must be deployed. Do not publish with permissive test rules.
