# mpv-android-lib

[![Build Status](https://github.com/100pangci/mpv-android/actions/workflows/build.yml/badge.svg?branch=library)](https://github.com/100pangci/mpv-android/actions/workflows/build.yml)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.100pangci/mpv-android-lib.svg)](https://central.sonatype.com/artifact/io.github.100pangci/mpv-android-lib)

A library version of [mpv-android](https://github.com/mpv-android/mpv-android), providing [libmpv](https://github.com/mpv-player/mpv) for Android applications.
Initially made for [mpvKt](https://github.com/abdallahmehiz/mpvKt) by [@abdallahmehiz](https://github.com/abdallahmehiz/);
this fork is maintained by [mpvKt](https://github.com/100pangci/mpvKt) and aligned with the
upstream [mpv-android](https://github.com/mpv-android/mpv-android) master buildscripts.

## Features

* **Multiple MPV instances**
* **`mpv_node` support**
* **DASH support**

## Installation

The [library](lib/build.gradle.kts) requires Android API 23 or later. The [sample app](app/build.gradle.kts) requires API 24. Enable `mavenCentral()` in your dependency repositories and replace `<version>` with the published version you want to use in `build.gradle`:

```groovy
dependencies {
    implementation "io.github.100pangci:mpv-android-lib:<version>"
}
```

## Getting Started

### Using BaseMPVView

`BaseMPVView` is a plain `SurfaceView` shell that attaches/detaches the
video surface. Create the `MPV` instance yourself and hand it to the view:

```kotlin
import `is`.xyz.mpv.BaseMPVView
import `is`.xyz.mpv.MPV

// In your Activity, before adding the view to the window:
val playerView = BaseMPVView(this, null)
val player = MPV(this)
playerView.mpv = player
setContentView(playerView)
```

[`BaseMPVView`](lib/src/main/java/is/xyz/mpv/BaseMPVView.kt) checks for an initialized player in `surfaceCreated`. Assign `mpv` before the surface is created. The view detaches the surface when it is destroyed. The owner is responsible for calling `player.close()` when finished with the player.

### Using MPV() Directly

The [`MPV` constructor](lib/src/main/java/is/xyz/mpv/MPV.kt) initializes libmpv and starts paused. By default it uses `context.filesDir/mpv` for configuration and `context.cacheDir/mpv` for caches. Put `mpv.conf` and `input.conf` in the configuration directory before construction.

```kotlin
val mpv = MPV(context, configDir = context.filesDir.path, cacheDir = context.cacheDir.path)

// Attach to a view surface
mpv.attachSurface(surface)

// Load and play a file
mpv.command("loadfile", "/path/to/video.mp4")

// Access props
val paused: Boolean? = mpv.prop["pause"]
mpv.prop["pause"] = false

// access and set nodes
val node: MPVNode? = mpv.getPropertyNode("track-list")
mpv.setPropertyNode("chapter-list", myCustomChaptersList)

// observe as kotlin flows
val pauseState: StateFlow<Boolean?> = mpv.propFlow["pause"]

// Later, after playback has ended and the surface is no longer needed:
mpv.detachSurface()
mpv.close()
```

### Multiple Instances

Each `MPV` instance is independent:

```kotlin
val player1 = MPV(context)
val player2 = MPV(context)

// Each player can play different content simultaneously.
// When done, close each instance separately.
player1.close()
player2.close()
```

## Building from source

Take a look at the [README](buildscripts/README.md) inside the `buildscripts` directory.

Some other documentation can be found at this [link](http://mpv-android.github.io/mpv-android/).
