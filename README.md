# ResilientFileDownloader

Native Kotlin/Views Android application prepared as the **initial, intentionally buggy input** for a reliability debugging demonstration. Normal downloads, active cancellation, retries and valid HTTP 206 resume work. Two reliability defects are deliberately retained: cancellation during a scheduled retry, and unvalidated response append during resume. No final fixes are implemented.

## Open and run

Open this directory in Android Studio. The Gradle project is named `ResilientFileDownloader`; the existing directory remains `FileDownloader`. Use an Android Studio version supporting AGP 9.1.1, JDK 17 or newer, Android SDK 36, and an API 26+ emulator. The wrapper uses Gradle 9.3.1; AGP supplies built-in Kotlin (resolved stdlib 2.2.10). SDK location is machine-local in `local.properties` or `ANDROID_HOME`.

From the project root:

```sh
./gradlew :app:assembleDebug
```

Start the prepared Python 3 stdlib server in another terminal:

```sh
cd test-server
python3 server.py
```

Run the `app` configuration in Android Studio. Alternatively:

```sh
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.example.downloader/.ui.DownloadActivity
```

Default URL: `http://10.0.2.2:8080/sample.bin`. This host alias is for the Android emulator. On a physical device use the computer's reachable LAN address, or `adb reverse tcp:8080 tcp:8080` and URL `http://127.0.0.1:8080/sample.bin`. Allow the server through the host firewall if using LAN access.

Debug builds permit local cleartext HTTP. Release builds explicitly reject cleartext; HTTPS uses OkHttp's standard TLS/hostname verification. The release APK is unsigned. Network and filesystem work run on IO dispatchers. There are no storage permissions or external APIs.

## UI and file verification

Enter an HTTP(S) URL and a simple file name. Download starts fresh, deleting previous files for that name. Downloads are stored in internal `files/downloads/`, initially as `<name>.part`; completed streams are renamed to `<name>`. Cancel waits for the active transfer to stop. Reset is available while idle/terminal and clears this app-owned downloads directory and UI logs. Retry counts are retries after the initial attempt (maximum 3), with 3/6/12-second delays.

Verify File computes the actual SHA-256 and size independently after completion. Expected metadata describes the bundled synthetic sample, not arbitrary URLs; another file will normally show a mismatch. Displayed transfer size is based on the HTTP response; expected size remains the independently bundled reference. Logs retain the last 120 events and include timestamp, session and attempt.

The application stays within a ViewModel-owned lifecycle. It can survive Activity recreation, but intentionally has no service, notification, process-death recovery, or guarantee of background execution. Closing the ViewModel disposes both coroutine scopes and cancels the active call.

## Manual scenarios

Before **each** interrupted scenario, reset the server's per-endpoint counters from the host:

```sh
curl http://127.0.0.1:8080/reset
```

App Reset only resets local state/files; `/reset` resets server counters. Wait for an active transfer to finish or cancel it before resetting server counters. Each endpoint's first request counts globally for this server process, so use one demonstration client at a time.

| Scenario | URL path | Actions and observed starting behavior |
|---|---|---|
| Normal | `/sample.bin` | Download, then Verify File: 10 MiB, Match |
| Valid resume | `/interrupt-once` | First connection ends at 2 MiB; automatic Range retry returns 206; 10 MiB, Match |
| Cancel retry | `/interrupt-once` | Press Cancel during `WAITING_FOR_RETRY` (3-second window). Observe `CANCELLED`, then an unsolicited retry and completion |
| Ignored Range | `/ignore-range` | First connection ends at 2 MiB; retry returns full HTTP 200. UI reports `COMPLETED`; Verify File shows 12 MiB and Mismatch |

The server streams at approximately 1 MiB/s, advertises the complete length before interrupting, and supplies a stable checksum-derived ETag. `/metadata` returns size/checksum. Optional flags: `--host`, `--port`, `--speed-mib`, and `--no-range`. Default port is 8080. Stop with Ctrl-C. Each scenario is reproducible without changing Wi-Fi.

The original 10 MiB fixture is included as `test-server/sample.bin`. Regenerate it and both metadata copies with:

```sh
python3 test-server/generate_test_file.py
```

Expected size: **10,485,760 bytes**. SHA-256:

```text
12066275b332bdc39e6b9da7ccb486af4b9f8bcd8f2cd36ebb846bed480ca20d
```

## Automated tests

Baseline (should pass in this starting project):

```sh
./gradlew :app:testDebugUnitTest
```

Desired-behavior edge regressions (intentionally nonzero exit in this starting project):

```sh
./gradlew :app:testDebugUnitTest -Pregression
```

`-Pregression` selects only `*RegressionTest` classes; no ignored assertions or inverted success conditions hide the defects. Six requested edge assertions and the additional malformed-range case fail. The additional immediate-new-download isolation regression already passes because explicitly starting a session invalidates older sessions. Keep it as a guard during the future fixes.

Baseline HTML: `app/build/reports/tests/testDebugUnitTest/index.html`.
Regression HTML: `app/build/reports/tests/regressionDebugUnitTest/index.html`.
JUnit XML: corresponding directories under `app/build/test-results/`.
In Android Studio run the Gradle tasks above; the default task deliberately excludes the red regressions.

The tests use MockWebServer only, small original deterministic payloads, and a virtual retry dispatcher with real socket IO. Baseline coverage includes normal content, intermediate progress, interrupted 206 resume, active cancel/no further writes, fresh restart, 503 retry, the four-total-attempt limit, 404, invalid input, reset, retry classification and SHA-256. Socket timeouts, connection resets, premature EOF, cancellation, certificate validation failures and disk errors are also classified by policy tests.

Python server checks:

```sh
cd test-server
python3 -m unittest -v
```

Build/lint both app variants:

```sh
./gradlew :app:assembleDebug :app:assembleRelease :app:lintDebug
```

Optional real-device UI evidence runner (one connected emulator, free port 8080, built debug APK):

```sh
python3 tools/device_smoke.py --adb "$ANDROID_HOME/platform-tools/adb" --serial emulator-5554
```

It starts/stops its own Python server, installs the APK, performs all four manual scenarios using UIAutomator/ADB, verifies on-device files, and writes logs/metrics to `docs/evidence/`. It expects the initial buggy behavior and should be revised after the future fixes. Assertions in the JUnit regression suite instead require correct behavior.

## Architecture and investigation map

```text
app/src/main/java/com/example/downloader/
  ui/DownloadActivity.kt       ViewBinding, lifecycle-aware StateFlow rendering
  ui/DownloadViewModel.kt      UI coordination and independent file verification
  download/DownloadState.kt    Observable status/progress
  download/FileDownloader.kt   Requests, buffered files, attempt lifecycle
  download/RetryPolicy.kt      Eligibility and exponential delay
  utils/ChecksumUtils.kt       Streaming SHA-256
  utils/DownloadLogger.kt      Timestamped Logcat and recent UI events
```

Dependencies: AndroidX Core 1.17.0, Activity 1.12.0, Lifecycle 2.10.0; coroutines 1.10.2; OkHttp/MockWebServer 4.12.0; JUnit 4.13.2. These pinned stable versions build together; they are not claims of latest versions. XML ViewBinding replaces the original generated Compose starter. The primary future investigation/edit surface is `FileDownloader.kt` and `RetryPolicy.kt` plus the regression tests.

Use these Logcat tags:

```sh
adb logcat -v time FileDownloader:D RetryPolicy:D DownloadHTTP:D DownloadFile:D DownloadState:D ChecksumUtils:D '*:S'
```

Inspect the request Range, returned status/Content-Range, append offset, retry timing, and state sequence. Source comments/log messages do not label the root causes. The source performs real IO; no outcomes are hardcoded to fabricate failures.

## Demonstration sequence

1. State the goal: investigate two observed reliability failures in a working small downloader.
2. Show architecture, run the normal baseline and independent verification.
3. Cancel during retry, capture requests/state transitions after cancellation, and inspect job ownership and cancellation propagation.
4. Compare flags, retry-job tracking and a structured download lifecycle. Implement the chosen solution during the later demonstration, then run cancellation regressions and baseline.
5. Reproduce ignored Range, compare Content-Length/Content-Range/200/206 and actual file/checksum.
6. Compare always restarting with validated conditional resume and file identity checks. Implement the chosen handling during the later demonstration.
7. Run both suites, including new-session isolation and malformed range; compare results with `docs/VALIDATION.md` and raw evidence. The final safe implementation is intentionally absent here.

## License and sources

Original project source, tests, scripts and self-generated sample: Apache-2.0 (`LICENSE`, `NOTICE`). Dependency licenses remain their own; retained upstream licenses/notices and resolved versions are in `THIRD_PARTY_NOTICES.md`, also bundled as an APK asset. JUnit uses EPL-1.0 and Hamcrest BSD; production dependencies are Apache-2.0, with OkHttp's public-suffix-data notice retained. Existing Gradle wrapper copyright headers are retained.

Refresh the resolved inventory/notices after dependency changes:

```sh
./gradlew :app:writeDependencyInventory
python3 tools/prepare_notices.py
```

Android implementation references: [ViewBinding](https://developer.android.com/topic/libraries/view-binding), [StateFlow and lifecycle-aware Views collection](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow). Original downloader/server code was written for this project.
