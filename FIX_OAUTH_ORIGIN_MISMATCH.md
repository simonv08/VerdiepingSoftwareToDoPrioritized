# Fix Google sign-in

Web sign-in uses Firebase Authentication's Google popup flow. This avoids starting Google's direct JavaScript OAuth flow from the app's origin, which can fail with `Error 400: origin_mismatch`.

## Firebase setup

1. Open [Firebase Console](https://console.firebase.google.com/) and select project `todo-6ba77`.
2. Go to **Authentication → Sign-in method** and enable **Google**.
3. Go to **Authentication → Settings → Authorized domains**.
4. Add `localhost` for local development and the hostname where the app is deployed. For Firebase Hosting, add `todo-6ba77.web.app` and `todo-6ba77.firebaseapp.com`.

Enter hostnames only: don't include `https://`, a path, or a port. If the app uses a custom domain, add that hostname too.

## If sign-in still fails

- Confirm the browser's current hostname is in Firebase Authentication's authorized domains.
- Confirm Google is enabled as a sign-in provider in the same Firebase project used by the app.
- If the Calendar integration is enabled, it still uses a separate direct Google OAuth flow. Register that page's exact origin (scheme, hostname, and port) under **Google Cloud Console → APIs & Services → Credentials → OAuth 2.0 Client IDs → Authorized JavaScript origins**.

Changes to Google or Firebase authentication settings can take a few minutes to apply.
