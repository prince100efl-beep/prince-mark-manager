# Firebase setup – required for shared online use

You need a Google account and a Firebase project owned/controlled by the school administrator.

1. Open https://console.firebase.google.com/ and create a project, e.g. `carmel-marks-manager`.
2. Add a Web App in Project settings. Copy the Firebase web configuration into `firebase-config.js`, replacing every `YOUR_...` value.
3. In **Authentication > Sign-in method**, enable **Email/Password**.
4. In **Firestore Database**, create a database in production mode.
5. Open Firestore **Rules**, paste the contents of `firestore.rules`, and publish them.
6. In **Authentication > Settings > Authorized domains**, add the HTTPS domain where this app will be hosted.
7. Host the project on Firebase Hosting or another HTTPS host. Do not use a local `file://` URL.

## First administrator account – one-time bootstrap

1. Open the hosted app and use **Create teacher account** with the administrator's own email and a strong password.
2. In Firebase Console > Firestore Database > Data, create a collection named `users`.
3. Create a document whose document ID is the administrator's Firebase Authentication **UID** (copy it from Authentication > Users).
4. Add these fields:
   - `email` (string): the administrator's exact sign-in email
   - `role` (string): `admin`
5. Sign out and sign in again. The administrator tabs should now appear.

The app's sign-up screen creates Firebase Authentication accounts. The Firestore security rules allow the user profile to be created as `pending`; the administrator role is assigned manually only for the first administrator.

## Approving teachers
1. A teacher creates their own account from the app sign-in screen.
2. The administrator opens **Teacher access**, enters that exact registered email and chooses **Approve teacher**.
3. The teacher signs in again and can enter marks.

## Hosting (Firebase Hosting)
Install Node.js and Firebase CLI on a computer, then in this project folder run:

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
# Select the existing Firebase project; set public directory to the project folder.
# Configure as a single-page app: No is acceptable for this static app.
firebase deploy
```

Avoid selecting a generated build directory; this is a static HTML/JS application.

## Android / Google Play
A hosted HTTPS PWA can be packaged as an Android Trusted Web Activity (TWA) using Bubblewrap or a similar supported workflow. This requires a verified HTTPS domain, Android signing key, app identity/package name, Digital Asset Links association, store listing assets, privacy policy, and Play Console testing/release steps. Do not upload this source ZIP directly to Play Console; Play Console expects a signed Android App Bundle (AAB) for a standard new app release.
