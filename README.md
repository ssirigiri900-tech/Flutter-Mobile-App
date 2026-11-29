# NOVA AI — Flutter starter

A mobile-first social app starter with Feed, Explore, Create, Reels and Profile screens.

## Current status
This is a runnable **UI/demo starter**, not a production social network yet. Demo posts and actions are local/in-memory. Login, real uploads, persistent database, messaging, notifications, creator payouts, moderation and AI generation require a backend and provider configuration.

## Build
Requires Flutter stable and Android SDK.

```bash
flutter create --platforms=android .
flutter pub get
flutter analyze
flutter build apk --release
```

APK: `build/app/outputs/flutter-apk/app-release.apk`

## GitHub Actions
Upload this project to your repository on the `main` branch. Open **Actions → Build Flutter APK → Run workflow**. Download the `NOVA-AI-APK` artifact from the completed run.

## Code On The Go
Use COTG to edit the Dart/YAML files. COTG may not support Flutter SDK builds natively; use GitHub Actions for the APK build. Do not upload signing keys or private API keys to a public repository.

## Next production steps
1. Choose backend (Firebase or your own API).
2. Add authentication and user roles (normal/creator/admin).
3. Add database models and secure server-side authorization.
4. Add image/video storage, feed pagination and moderation.
5. Connect AI features through server-side endpoints; keep provider secrets off-device.
6. Add payment provider integration only after legal, tax and platform-policy review.
