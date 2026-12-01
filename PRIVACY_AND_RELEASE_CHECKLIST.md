# Privacy, security and release checklist

Before using real student records:
- Confirm school management approval and who is authorised to see student marks.
- Use individual teacher accounts; never share one password among staff.
- Use strong passwords and secure administrator email.
- Deploy and test the supplied Firestore rules. Never use public read/write rules.
- Decide the school's retention, correction and deletion policy for student records.
- Publish a privacy policy describing student data collected, purpose, storage, access, retention, contact details and deletion requests.
- Use HTTPS only.
- Test with dummy students and dummy marks before entering actual student information.
- Test ties, absent/unentered marks, decimal marks, incomplete reports, exports and print layout.
- Verify whether the school needs parent/guardian access; it is not included in this version.
- For Play Store release, prepare app icon, screenshots, store description, support email, privacy policy URL, content rating, target API compliance, signed AAB and required testing.
- Review current Google Play and Indian student-data/privacy requirements before release.

## Current limitations / next development items
- The initial version stores student profiles and exam/mark data in Firebase Firestore.
- Teachers can enter marks for all classes/subjects after approval; per-subject teacher assignment is not yet implemented.
- No audit log or formal mark-lock/approval workflow yet.
- No automatic backup/export schedule.
- No parent login, attendance, grades, remarks, or term aggregation yet.
- Confirm the school's preferred report-card branding and ranking policy before production rollout.
