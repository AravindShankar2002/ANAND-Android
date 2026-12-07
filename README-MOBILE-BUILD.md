# Build ANAND APK using only an Android phone

This starter project can be built in GitHub Actions without installing Android Studio locally.

## Steps
1. In your phone browser, sign in to GitHub and create a **private** repository named `ANAND-Android`.
2. Upload the *contents* of this project folder (the `app` folder, root Gradle files, README files, and `.github` folder) to the repository root. Do not upload the outer `ANAND` folder as an extra nested directory.
3. Open the repository's **Actions** tab and enable Actions if GitHub asks.
4. Select **Build ANAND Android APK** and tap **Run workflow**. A push to `main` also triggers a build.
5. When the workflow finishes successfully, open that run, scroll to **Artifacts**, and download `ANAND-debug-apk`.
6. Extract the downloaded artifact ZIP on your phone. Tap `app-debug.apk` to install. Android may ask you to allow installs from that browser or file manager.

## Notes
- This produces a **debug APK** for personal testing, not a Play Store release.
- The source project is a starter MVP. The build workflow has not been executed or verified from this environment.
- Keep the repository private. Do not commit API keys, passwords, health exports, or other sensitive information.
- Smartwatch integration, cloud sync, and the AI coaching connection are not implemented in this starter version.
