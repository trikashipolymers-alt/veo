# ZM Experiment – Android video editor

Kotlin + Jetpack Compose + Media3 (ExoPlayer, Transformer, effects) + a custom OpenGL ES 2.0 render pipeline.
Package `com.zmexperiment.editor`, minSdk 26 (Android 8.0), target/compile SDK 34.

> **Status: source code complete for the scope listed in FEATURES.md, but NOT yet compiled or run on a phone.**
> It was written in an environment with no Android SDK and no network access to Google's Maven repository.
> Expect to fix a few compile errors on the first build. See FEATURES.md for what works, what is unverified
> and what is not implemented.

## Option A – build the APK on GitHub (no PC needed)
1. Create a free GitHub account and a new repository.
2. Upload the contents of this folder (the ZIP, extracted) to the repository (web upload works: *Add file → Upload files*).
   Make sure the `.github/workflows/build.yml` file and the `gradle/` folder are included.
3. Open the **Actions** tab → *Build ZM Experiment APK* → **Run workflow** (it also runs on every push).
4. When it finishes (about 5–10 minutes), open the run and download the **ZM-Experiment-APKs** artifact.
   It contains `app-debug.apk` and `app-release.apk`.
5. If the build fails, open the failed step, copy the error text and send it to me; I will fix the code.

## Option B – build on a PC with Android Studio
1. Install Android Studio (Koala or newer) – it brings JDK 17 and the Android SDK.
2. *File → Open* and choose this folder; wait for Gradle sync.
3. *Build → Build Bundle(s) / APK(s) → Build APK(s)*, or on the command line:
   ```
   ./gradlew assembleDebug      # app/build/outputs/apk/debug/app-debug.apk
   ./gradlew assembleRelease    # app/build/outputs/apk/release/app-release.apk
   ./gradlew testDebugUnitTest  # unit tests (timeline and keyframe maths)
   ```

## Installing on a phone
1. Copy the APK to the phone (or download it there).
2. Open it; Android asks to allow "Install unknown apps" for the app you opened it from – allow once.
3. The debug build installs as *ZM Experiment* with id `...editor.debug`, so it can sit next to the release build.

## Signing the release APK
Without a keystore the release APK is signed with the debug key (installable for testing, **not** for Play Store).
For a real release create a keystore and put these in `keystore.properties` (or CI secrets):
```
ZM_KEYSTORE_FILE=/path/to/zm.jks
ZM_KEYSTORE_PASSWORD=...
ZM_KEY_ALIAS=...
ZM_KEY_PASSWORD=...
```

## Architecture
| Area | Files |
|---|---|
| Project model, keyframes, catalogs | `model/` |
| Save/auto-save (JSON, atomic write), settings, presets | `data/ProjectRepository.kt` |
| GL pipeline: base → effects/VFX → transition → overlays | `engine/gl/` (`Shaders.kt`, `ZmRenderer.kt`) |
| Same renderer as a Media3 `GlEffect` for preview and export | `engine/gl/ZmGlEffect.kt` |
| Preview (ExoPlayer + live effects + audio tracks) | `engine/PreviewEngine.kt` |
| Export (Transformer, one continuous sequence, verification) | `engine/ExportEngine.kt`, `ExportService.kt` |
| UI | `ui/` |

### How seamless merging is designed
All clips go into **one** `EditedMediaItemSequence`. Every clip is rendered by the GL stage into the same canvas size
and re-encoded as one stream with continuous timestamps; audio is decoded, resampled by Media3 to one format and
concatenated, with generated silence for clips without audio. Speed-changed clips are pre-rendered first so the main
sequence only contains normal-speed media. After each export the app checks the file on the phone: every video
frame timestamp (gaps), audio packet timestamps, and decoded frames either side of each clip boundary (black frames),
and shows the result in the export dialog. **This has not been run on a device yet.**

### Licences
Media3 / AndroidX / Compose / kotlinx: Apache-2.0. No FFmpeg, no GPL code. No watermark or logo is ever drawn on exports.
