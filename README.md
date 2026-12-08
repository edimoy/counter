# counter

An Android-only Flutter counter demo with a staging Fastlane lane and a manually triggered GitHub Actions job. The demo builds a separate APK for each of two test targets. Both APKs use the staging application ID `dev.counter.demo.staging`.

## Starter behavior

The old handoff assumes the split build produced one APK. With the two supplied fixtures, the lane reports success but stages the ARM64 APK under both target names. The x86_64 handoff is the controlled failure in this starter project.

With the bundle installed in `android`, run the selection step without rebuilding:

```sh
cd android
bundle exec fastlane android stage_apks apk_dir:fixtures/baseline
```

The paths passed to `apk_dir` are relative to the Flutter project root. The lane writes `out/staging/arm64-v8a/staging.apk` and `out/staging/x86_64/staging.apk`. In Android Studio, use **Build → Analyze APK** and inspect `AndroidManifest.xml` and the `lib/` directory. The x86_64 handoff contains ARM64 libraries even though its staging application ID is correct.

To use the installed Flutter SDK to build from source, invoke the same lane without `apk_dir`:

```sh
cd android
bundle exec fastlane android stage_apks
```

Run `bundle install` inside `android` if the project gems are missing.

## Fixtures

| Directory | Contents |
| --- | --- |
| `fixtures/baseline` | Genuine ARM64 and x86_64 staging APKs built from this demo. |
| `fixtures/mislabeled` | A copy of the x86_64 APK under the expected ARM64 filename, alongside the correctly named x86_64 APK. Use this directory to check whether a repair can distinguish a filename from the APK's actual architecture. |

The Android builds use the standard local debug signing setup for testing. The Flutter counter app was generated from the Flutter SDK's standard application template. See [Flutter's license](https://github.com/flutter/flutter/blob/master/LICENSE).
