# Getting started

Use Git LFS, JDK 21, Android SDK 36, and an Android 16 / API 36 device or emulator.
Normal mode also needs a reachable, OpenAI-compatible model service implementing
the documented [streaming contract](https://github.com/cruv3/caddie/blob/main/docs/model-backend.md).

## Build and install

```powershell
git clone https://github.com/cruv3/caddie.git
cd caddie
git lfs install
git lfs pull
./gradlew.bat :app:assembleNormalDebug
adb install -r app/build/outputs/apk/normal/debug/app-normal-debug.apk
```

On macOS or Linux, use `./gradlew`. When several devices are attached, pass
`-s <serial>` to ADB. Installation with `-r` updates the app while preserving
its data; it does not undo actions already performed in other apps.

## Configure Caddie

1. Open runtime settings and enter the server URL, model ID, and optional bearer
   token. Save the connection and test it.
2. Enable Caddie's Accessibility service, permission to display over other apps,
   and microphone permission. All three are required by the setup screen in
   both distributions, including when a task is submitted as text.
3. Check Android readiness and the separate model-connection indicator. The
   latter establishes endpoint reachability, not model quality or task success.
4. Start a reversible task such as “Open Display settings” through
   **Start a task**. Watch the overlay and verify the resulting screen yourself.

For the complete instructions, use the versioned
[setup guide](https://github.com/cruv3/caddie/blob/main/docs/getting-started.md) and
[first-run guide](https://github.com/cruv3/caddie/blob/main/docs/normal-mode.md).

## Verify a development build

```powershell
./gradlew.bat :app:testNormalDebugUnitTest :app:lintNormalDebug :app:assembleNormalDebug
```

JVM tests and Lint do not replace device verification of Accessibility, overlay,
voice capture, and physical touch intervention.
