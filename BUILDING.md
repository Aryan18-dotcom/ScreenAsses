# Building Open Headunit

## Recommended: GitHub Actions (no local Java/Android Studio setup)

1. Create an empty GitHub repository for your fork.
2. Extract this ZIP and push the **contents** of `open-headunit-main` to the repository root.
3. Open **Actions** and allow workflows if GitHub asks.
4. Push to `main`, open a pull request, or manually run **Build Debug APK**.
5. Open the successful workflow run, scroll to **Artifacts**, and download `open-headunit-driver-dashboard-debug`.
6. Extract the artifact and install the APK on the Android head unit. Android may ask you to allow installation from the browser/file manager.

The workflow provisions JDK 17 and Android SDK 36 on GitHub-hosted runners. You do not need to install Java or Android Studio on your Windows PC for this path.

## Local build (optional)

Requires JDK 17, Android SDK 36, Android NDK `29.0.14206865`, CMake `3.22.1`, and the Android SDK build tools `36.0.0`.

```bash
./gradlew :app:assembleGithubDebug
```

Windows PowerShell:

```powershell
.\gradlew.bat :app:assembleGithubDebug
```

Output: `app/build/outputs/apk/github/debug/`.

## Important

- The GitHub flavor is the open-source build. The Play Store flavor has a different minimum SDK and distribution-specific dependencies.
- Debug APKs are signed with the standard Android debug key. They are suitable for testing, not for a public production release/update channel.
- For a public release, configure your own signing key in GitHub Actions Secrets and follow Android's signing/security practices. Never commit keystores or passwords.
- Keep the AGPL-3.0 license, upstream copyright notice, and corresponding source with distributed modified builds.
