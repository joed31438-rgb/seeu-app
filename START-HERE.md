# SeeU for Android and iPhone

Your whole website is inside `web/`. These projects wrap it as real apps.

## 1. Before building (both phones)
1. In `seeu.config.json`, put your website address, e.g. {"siteUrl": "https://your-site.vercel.app"}
2. Upload the new `web/` folder to Vercel (same as you normally deploy). The apps need its updated `api/` files.
3. Firebase console > Project settings > Add app:
   - Android, package `com.seeu.app`: download `google-services.json` into `android/app/`
   - iOS, bundle ID `com.seeu.app`: download `GoogleService-Info.plist` into `ios/App/App/`
   The apps will not run properly without these files.
4. Authentication > Sign-in method: turn on Google, Apple and Phone.

## 2. Android
Easy way (no Android Studio): put this folder in a PRIVATE GitHub repository (including the `.github` folder),
open Actions > "Build Android app" > Run workflow, then download SeeU-apk and install it on your phone.

Or on a computer with Node 22 and Android Studio: `npm install` then `npm run android`, and press Run.

For Google sign-in and phone codes, add the app's SHA-1 and SHA-256 fingerprints in Firebase
(Android Studio: Gradle > signingReport), then download `google-services.json` again.
Note: each GitHub build signs with a new test key, so Google sign-in there needs a fixed key; use Android Studio.

For Play Store: Android Studio > Build > Generate Signed App Bundle. Keep the key file safe and private.
Add the Play "app signing" SHA fingerprints to Firebase too.

## 3. iPhone (needs a Mac with Xcode, and an Apple Developer account, about US$99 a year)
1. `npm install`, `npm run build`
2. In Xcode (`npm run ios`), drag `GoogleService-Info.plist` into the App folder (tick target "App").
3. Run `python3 scripts/ios-google.py`
4. Signing & Capabilities: choose your team.
5. Firebase > Project settings > Cloud Messaging: upload your APNs key (from the Apple Developer site).
6. Press Run on a real iPhone. For the App Store: Product > Archive (change aps-environment to `production` if Xcode does not).

## Updating the app later
Replace the contents of `web/` with the new site (keep the changed api files), then `npm run build`.

## Test these on real phones
- Sign up, log in, Google, Apple (iPhone), phone code
- Chats, voice notes, photo/video upload, calls, Go Live
- Notifications with the app closed
- Save video/photo (opens the phone's share menu)

## Known differences from the website
- Speech-to-text (live translation captions from your voice) does not work inside phone app web views yet.
- A call notification shows as a normal alert. It does not ring full screen like WhatsApp; that needs extra native work.
