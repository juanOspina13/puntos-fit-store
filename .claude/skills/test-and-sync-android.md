Run the Angular unit tests for this project, and if they all pass, bump the patch version across all config files, then sync the Android build with Ionic Capacitor.

## Steps

1. Run the unit tests in single-run (non-watch) mode:
   ```
   ng test --watch=false
   ```
   Use the Bash tool with a generous timeout (300000ms) since the test suite can take a while.

2. Check the exit code:
   - If exit code is **0** (all tests passed): proceed to step 3.
   - If exit code is **non-zero** (tests failed): stop here, report which tests failed, and do NOT bump the version or run the sync command.

3. Bump the patch version (last digit) across all config files:

   a. Read the current version from `package.json` (field `"version"`), e.g. `"1.5.13"`.
   b. Split by `.` → `[major, minor, patch]`. Increment `patch` by 1 → new version string, e.g. `"1.5.14"`.
   c. Compute the new `versionCode` by concatenating the digits without dots: `major + minor + patch` as a plain integer string, e.g. `1514`.
   d. Update each file using the Edit tool:
      - **`package.json`** — change `"version": "<old>"` → `"version": "<new>"`.
      - **`package-lock.json`** — change the root-level `"version": "<old>"` → `"version": "<new>"` (first occurrence only).
      - **`android/app/build.gradle`** — change `versionCode <old>` → `versionCode <new>` and `versionName "<old>"` → `versionName "<new>"`.
      - **`android/app/release/output-metadata.json`** — change `"versionCode": <old>` → `"versionCode": <new>` and `"versionName": "<old>"` → `"versionName": "<new>"`.
      - **`ios/App/App/Info.plist`** — change the `<string>` value immediately after `<key>CFBundleShortVersionString</key>` from `<old>` → `<new>`.

4. Run the Capacitor Android sync:
   ```
   ionic cap sync android --release --prod
   ```
   Use the Bash tool with a timeout of 300000ms.

5. Report the final outcome: tests passed + new version bumped to `<new>` + sync result (success or error output).
