# Building

Run the commands below from `buildscripts/` with JDK 17 as in [CI](../.github/workflows/build.yml). The `:lib` module produces the AAR. The `:app` module is a test player. Both need native libraries built separately from Gradle.

This process is supported on Linux and macOS. Windows (or WSL) will **not** work.

## Download dependencies

`download.sh` will take care of installing the Android SDK, NDK and downloading the sources.

If you're running on Debian/Ubuntu or RHEL/Fedora it will also install the necessary dependencies for you.

```sh
./download.sh
```

If you already have the Android SDK installed you can symlink `sdk/android-sdk-linux` (Linux) to your SDK root
before running the script and the necessary SDK packages will still be installed.

A matching NDK version (inside the SDK) will be picked up automatically or downloaded and installed otherwise.

## Build

For a phone with `arm64-v8a`, build libmpv and its dependencies for ARM64, then package the JNI bindings, library and test app:

```sh
./buildall.sh --arch arm64 mpv
./buildall.sh -n
```

The first step creates `prefix/arm64/lib/libmpv.so`. Repeat it with `armv7l`, `x86` or `x86_64` for any other architectures you need **before** the second step. The [packaging script](scripts/mpv-android.sh) collects every prefix that contains `libmpv.so`. It skips missing architectures and fails if none are available. Running `./buildall.sh` alone builds dependencies for `armv7l` by default. `--clean` cleans the selected targets before compiling.

The release library is `../lib/build/outputs/aar/lib-release.aar` unless you set `DONT_BUILD_RELEASE`. The sample produces split APKs. Choose the APK for an ABI whose native libraries you built. For example, after the ARM64 build:

```sh
adb shell getprop ro.product.cpu.abi
adb install -r ../app/build/outputs/apk/debug/app-arm64-v8a-debug.apk
```

# Developing

## Getting logs

```sh
adb logcat # get all logs, useful when drivers/vendor libs output to logcat
adb logcat -s mpv # get only mpv logs
```

## Rebuilding a single component

If you've made changes to a single component (e.g. ffmpeg or mpv) and want a new build you can of course just run ./buildall.sh but it's also possible to just build a single component like this:

```sh
./buildall.sh --arch arm64 -n ffmpeg
# optional: add --clean to build from a clean state
```

Note that you might need to rebuild for other architectures (`--arch`) too depending on your device.

Rebuild downstream components for the same ABI, package again, and install the matching APK as above. For example, after rebuilding FFmpeg:

```sh
./buildall.sh --arch arm64 --clean -n mpv
./buildall.sh -n
```

## Using Android Studio

You can use Android Studio to develop the Java part of the codebase. Before using it, make sure to build the project at least once by following the steps in the **Build** section.

You should point Android Studio to existing SDK installation at `mpv-android/buildscripts/sdk/android-sdk-linux`.
Then click "Open an existing Android Studio project" and select `mpv-android`.

Note that if you build from Android Studio only the Java/Kotlin part will be built.
If you make any changes to libraries (ffmpeg, mpv, ...) or mpv-android native code (`lib/src/main/jni/*`), rebuild any changed dependencies and their consumers first. To refresh the JNI bindings and packages from existing prefixes, run:

```sh
./buildall.sh -n
```

then build the project from Android Studio.
