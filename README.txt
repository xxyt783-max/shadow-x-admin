SHADOW X — ROOT ONLY Admin Panel starter

1. Copy firebase-config.js.example to firebase-config.js.
2. Paste the Web App config from Firebase Project settings > General > Your apps.
3. Enable Email/Password in Firebase Authentication.
4. Publish firestore.rules in Firestore > Rules.
5. The account you created in Authentication is NOT automatically an admin.
   It needs the custom claim admin=true, granted only from a trusted private Firebase Admin SDK environment.
   Never grant admin from browser code and never upload service-account credentials to Hosting.
6. Deploy these files using Firebase Hosting.

Important: This is a starter dashboard. It creates random keys and stores SHA-256 hashes.
A separate trusted backend endpoint is still required for the Android app to validate a presented key.
Do not treat a client-only check as secure license enforcement. Use only for an app you are authorized to manage.
