As you would have already known, an addon is distributed as an APK. The AndroidManifest.xml in the APK will tell BlockLauncher to load this addon, and the code you wrote that actually changes MCPE behaviour is contained in the native libraries. In other words, the Android NDK is required to compile the addon.

# Linux
The steps below uses the Android NDK, Ant and the Android SDK command-line tools.

1. Using the `$ANDROID_NDK/ndk-build` script, compile the code in `jni` into a `.so` file.
2. Package the project into an APK and install it into your device. To directly deploy the APK into your device, enable USB debugging in Developer Settings (see developer.android.com for details) and connect the device through a USB cable.
  * Ant: If you use the template from @zhuowei's template generator, which attaches a `build.xml`, you can use the `ant debug install` command to package and install it.
  * Android Studio: If you use Android Studio, run the `app` target directly. You may want to add the `ndk-build` script as a run-before for the target.
  * Gradle: If you use the Gradle project structure but don't use Android Studio, you can run `gradlew assembleDebug` (or `gradlew assembleJnidebug` if available, which also includes step one).
3. You can use the [`logcat`](https://developer.android.com/studio/command-line/logcat.html) to monitor `__android_log_print` output. For Android Studio users, an "Android Monitor" tab (Alt-6) would be displayed. For example:

```bash
adb logcat "$LOG_TAG":V *:S
```

# Windows
Same as [[Linux|10:-Running-the-addon#linux]], except that the batch file `$ANDROID_NDK/ndk-build.cmd` should be used instead.

# Android
AIDE is recommended for development on the device itself.