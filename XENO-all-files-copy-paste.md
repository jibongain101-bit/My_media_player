# XENO Media Player - সব ফাইল (কপি-পেস্ট)
GitHub-এ repo খুলে **Add file → Create new file** চাপুন। নামের ঘরে নিচের path হুবহু কপি করে বসান (স্ল্যাশ দিলে ফোল্ডার নিজে তৈরি হয়), তারপর নিচের কোডটা পেস্ট করে **Commit** করুন। মোট 34 টা ফাইল।
## ফাইলের তালিকা
```
.github/workflows/build.yml
.gitignore
README.md
build.gradle.kts
gradle.properties
settings.gradle.kts
app/build.gradle.kts
app/proguard-rules.pro
app/src/main/AndroidManifest.xml
app/src/main/java/com/jibon/xeno/MainActivity.kt
app/src/main/java/com/jibon/xeno/VideoPlayerActivity.kt
app/src/main/java/com/jibon/xeno/XenoApp.kt
app/src/main/java/com/jibon/xeno/data/MainViewModel.kt
app/src/main/java/com/jibon/xeno/data/MediaRepository.kt
app/src/main/java/com/jibon/xeno/data/Models.kt
app/src/main/java/com/jibon/xeno/data/PlaylistStore.kt
app/src/main/java/com/jibon/xeno/data/Prefs.kt
app/src/main/java/com/jibon/xeno/playback/EqEngine.kt
app/src/main/java/com/jibon/xeno/playback/MusicController.kt
app/src/main/java/com/jibon/xeno/playback/PlaybackService.kt
app/src/main/java/com/jibon/xeno/ui/Components.kt
app/src/main/java/com/jibon/xeno/ui/EqScreen.kt
app/src/main/java/com/jibon/xeno/ui/HomeScreen.kt
app/src/main/java/com/jibon/xeno/ui/LibraryScreens.kt
app/src/main/java/com/jibon/xeno/ui/Neu.kt
app/src/main/java/com/jibon/xeno/ui/PlayerScreen.kt
app/src/main/java/com/jibon/xeno/ui/PlaylistScreens.kt
app/src/main/java/com/jibon/xeno/ui/Root.kt
app/src/main/java/com/jibon/xeno/ui/SearchScreen.kt
app/src/main/java/com/jibon/xeno/ui/SettingsScreen.kt
app/src/main/java/com/jibon/xeno/ui/Thumb.kt
app/src/main/res/drawable/ic_launcher_foreground.xml
app/src/main/res/mipmap-anydpi/ic_launcher.xml
app/src/main/res/values/themes.xml
```

---

## 1. `.github/workflows/build.yml`

```yaml
name: Build XENO APK
on:
  push:
    branches: [main, master]
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.9
      - name: Build release APK
        run: gradle assembleRelease --no-daemon --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: XENO-Media-Player-APK
          path: app/build/outputs/apk/release/*.apk
```

---

## 2. `.gitignore`

```
*.iml
.gradle/
build/
local.properties
.idea/
captures/
```

---

## 3. `README.md`

```
# XENO Media Player — Made by Jibon

Kotlin + Jetpack Compose + Media3 video & music player with a neumorphic ivory/terracotta design.

## Build the APK from your phone (GitHub)
1. Create a new GitHub repo and upload everything in this folder (keep the `.github` folder).
2. Open the **Actions** tab → **Build XENO APK** → wait for the green tick (first run takes ~6–10 min).
3. Open the finished run → **Artifacts** → download `XENO-Media-Player-APK` → unzip → install `app-release.apk`.

If the build fails, open the failed step and copy the red error lines — they point at the exact file/line to fix.
```

---

## 4. `build.gradle.kts`

```kotlin
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "2.0.20" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.20" apply false
}
```

---

## 5. `gradle.properties`

```
org.gradle.jvmargs=-Xmx3g -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
```

---

## 6. `settings.gradle.kts`

```kotlin
pluginManagement {
    repositories { google(); mavenCentral(); gradlePluginPortal() }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "XenoMediaPlayer"
include(":app")
```

---

## 7. `app/build.gradle.kts`

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
}

android {
    namespace = "com.jibon.xeno"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.jibon.xeno"
        minSdk = 29
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
            // Signed with the debug key so the release APK installs directly on a phone.
            signingConfig = signingConfigs.getByName("debug")
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
    buildFeatures { compose = true }
    lint {
        checkReleaseBuilds = false
        abortOnError = false
    }
    packaging { resources.excludes += "/META-INF/{AL2.0,LGPL2.1}" }
}

dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.09.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.foundation:foundation")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    implementation("androidx.activity:activity-compose:1.9.2")
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.5")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.5")
    implementation("androidx.navigation:navigation-compose:2.8.0")
    implementation("androidx.media3:media3-exoplayer:1.4.1")
    implementation("androidx.media3:media3-session:1.4.1")
    implementation("androidx.media3:media3-ui:1.4.1")
    implementation("io.coil-kt:coil-compose:2.7.0")
}
```

---

## 8. `app/proguard-rules.pro`

```
# Media3 and Coil ship their own consumer rules.
```

---

## 9. `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
    <uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />

    <application
        android:name=".XenoApp"
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="XENO Media Player"
        android:supportsRtl="true"
        android:theme="@style/Theme.Xeno">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTask"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity
            android:name=".VideoPlayerActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout|keyboardHidden|keyboard|navigation|uiMode"
            android:theme="@style/Theme.Xeno.Video">
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <data android:scheme="content" />
                <data android:scheme="file" />
                <data android:mimeType="video/*" />
            </intent-filter>
        </activity>

        <service
            android:name=".playback.PlaybackService"
            android:exported="true"
            android:foregroundServiceType="mediaPlayback">
            <intent-filter>
                <action android:name="androidx.media3.session.MediaSessionService" />
            </intent-filter>
        </service>
    </application>
</manifest>
```

---

## 10. `app/src/main/java/com/jibon/xeno/MainActivity.kt`

```kotlin
package com.jibon.xeno

import android.graphics.Color
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.SystemBarStyle
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.activity.viewModels
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.ui.Gate
import com.jibon.xeno.ui.XenoTheme

class MainActivity : ComponentActivity() {
    private val vm: MainViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge(
            statusBarStyle = SystemBarStyle.light(Color.TRANSPARENT, Color.TRANSPARENT),
            navigationBarStyle = SystemBarStyle.light(Color.TRANSPARENT, Color.TRANSPARENT),
        )
        setContent { XenoTheme { Gate(vm) } }
        // Connect to the music service only after the first frame so cold start stays fast.
        window.decorView.post { xeno.music.connect() }
    }

    override fun onDestroy() {
        if (isFinishing) xeno.music.release()
        super.onDestroy()
    }
}
```

---

## 11. `app/src/main/java/com/jibon/xeno/VideoPlayerActivity.kt`

```kotlin
@file:OptIn(UnstableApi::class)

package com.jibon.xeno

import android.content.Intent
import android.content.pm.ActivityInfo
import android.media.AudioManager
import android.os.Bundle
import android.provider.OpenableColumns
import android.view.WindowManager
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.animation.AnimatedVisibility
import androidx.compose.animation.fadeIn
import androidx.compose.animation.fadeOut
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.gestures.detectTapGestures
import androidx.compose.foundation.gestures.detectVerticalDragGestures
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.ArrowBack
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.material3.Slider
import androidx.compose.material3.SliderDefaults
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.compose.ui.viewinterop.AndroidView
import androidx.core.view.WindowCompat
import androidx.core.view.WindowInsetsCompat
import androidx.core.view.WindowInsetsControllerCompat
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.MediaMetadata
import androidx.media3.common.PlaybackException
import androidx.media3.common.Player
import androidx.media3.common.VideoSize
import androidx.media3.common.util.UnstableApi
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.ui.AspectRatioFrameLayout
import androidx.media3.ui.PlayerView
import com.jibon.xeno.data.PlayItem
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.data.VideoQueue
import com.jibon.xeno.ui.Neu
import com.jibon.xeno.ui.XenoTheme
import com.jibon.xeno.ui.fmtTime
import kotlinx.coroutines.delay
import kotlin.math.roundToInt

class VideoPlayerActivity : ComponentActivity() {
    private lateinit var player: ExoPlayer
    private var queue: List<PlayItem> = emptyList()
    private val durations = HashMap<Int, Long>()
    private var title by mutableStateOf("")
    private var playingState by mutableStateOf(true)
    private var userRotated = false
    private var landscape = true
    private var bright = -1f

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val data = intent?.data
        queue = if (data != null && intent.action == Intent.ACTION_VIEW) {
            listOf(PlayItem(-1L, "u${data.hashCode()}", data, displayName(data)))
        } else VideoQueue.items
        if (queue.isEmpty()) { finish(); return }
        val start = if (data != null) 0 else VideoQueue.start.coerceIn(0, queue.lastIndex)
        val st = Prefs.settings.value

        WindowCompat.setDecorFitsSystemWindows(window, false)
        WindowInsetsControllerCompat(window, window.decorView).apply {
            hide(WindowInsetsCompat.Type.systemBars())
            systemBarsBehavior = WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE
        }
        window.attributes = window.attributes.apply {
            layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES
        }
        if (st.keepAwake) window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
        requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE

        player = ExoPlayer.Builder(this)
            .setAudioAttributes(
                AudioAttributes.Builder().setUsage(C.USAGE_MEDIA).setContentType(C.AUDIO_CONTENT_TYPE_MOVIE).build(), true,
            )
            .setSeekBackIncrementMs(10_000).setSeekForwardIncrementMs(10_000)
            .build()
        player.setMediaItems(
            queue.map {
                MediaItem.Builder().setUri(it.uri).setMediaId(it.key)
                    .setMediaMetadata(MediaMetadata.Builder().setTitle(it.title).build()).build()
            },
            start, if (st.resume) savedPos(start) else 0L,
        )
        player.setPlaybackSpeed(st.speed)
        title = queue[start].title
        player.addListener(object : Player.Listener {
            override fun onIsPlayingChanged(isPlaying: Boolean) { playingState = isPlaying }
            override fun onMediaItemTransition(mediaItem: MediaItem?, reason: Int) {
                title = queue.getOrNull(player.currentMediaItemIndex)?.title.orEmpty()
            }
            override fun onPlaybackStateChanged(state: Int) {
                if (state == Player.STATE_READY) durations[player.currentMediaItemIndex] = player.duration
            }
            override fun onVideoSizeChanged(videoSize: VideoSize) {
                if (userRotated || videoSize.width == 0) return
                landscape = videoSize.width >= videoSize.height
                requestedOrientation = if (landscape) ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE
                else ActivityInfo.SCREEN_ORIENTATION_SENSOR_PORTRAIT
            }
            override fun onPositionDiscontinuity(old: Player.PositionInfo, new: Player.PositionInfo, reason: Int) {
                if (old.mediaItemIndex == new.mediaItemIndex) return
                val key = queue.getOrNull(old.mediaItemIndex)?.key ?: return
                if (reason == Player.DISCONTINUITY_REASON_AUTO_TRANSITION) Prefs.clearPos(key)
                else Prefs.setPos(key, old.positionMs, durations[old.mediaItemIndex] ?: 0L)
                if (Prefs.settings.value.resume && new.positionMs < 1000) {
                    val saved = savedPos(new.mediaItemIndex)
                    if (saved > 0) player.seekTo(new.mediaItemIndex, saved)
                }
            }
            override fun onPlayerError(error: PlaybackException) {
                android.widget.Toast.makeText(this@VideoPlayerActivity, "Can't play this video", android.widget.Toast.LENGTH_SHORT).show()
            }
        })
        player.prepare()
        player.playWhenReady = true

        setContent { XenoTheme { Screen() } }
    }

    private fun savedPos(index: Int): Long {
        val key = queue.getOrNull(index)?.key ?: return 0L
        val p = Prefs.pos(key)
        val d = Prefs.dur(key)
        return if (p > 5000 && (d == 0L || p < d - 5000)) p else 0L
    }

    private fun displayName(uri: android.net.Uri): String = try {
        contentResolver.query(uri, arrayOf(OpenableColumns.DISPLAY_NAME), null, null, null)?.use {
            if (it.moveToFirst()) it.getString(0)?.substringBeforeLast('.') else null
        } ?: uri.lastPathSegment.orEmpty()
    } catch (_: Exception) { uri.lastPathSegment.orEmpty() }

    private fun saveCurrent() {
        if (!::player.isInitialized) return
        val i = player.currentMediaItemIndex
        val item = queue.getOrNull(i) ?: return
        val d = player.duration
        if (d <= 0) return
        val p = player.currentPosition
        if (p >= d - 5000) Prefs.clearPos(item.key) else if (p > 5000) Prefs.setPos(item.key, p, d)
        if (item.mediaId > 0) Prefs.lastVideoId = item.mediaId
    }

    override fun onStop() {
        if (::player.isInitialized) { player.pause(); saveCurrent() }
        super.onStop()
    }

    override fun onDestroy() {
        if (::player.isInitialized) player.release()
        super.onDestroy()
    }

    private fun seekBy(ms: Long) {
        val d = player.duration.takeIf { it > 0 } ?: Long.MAX_VALUE
        player.seekTo((player.currentPosition + ms).coerceIn(0L, d))
    }

    private val SPEEDS = listOf(0.5f, 0.75f, 1f, 1.25f, 1.5f, 2f)
    private val RESIZES = listOf(
        AspectRatioFrameLayout.RESIZE_MODE_FIT, AspectRatioFrameLayout.RESIZE_MODE_ZOOM, AspectRatioFrameLayout.RESIZE_MODE_FILL,
    )

    @Composable
    private fun Screen() {
        val am = remember { getSystemService(AudioManager::class.java) }
        val maxVol = remember { am.getStreamMaxVolume(AudioManager.STREAM_MUSIC) }
        var volF by remember { mutableFloatStateOf(am.getStreamVolume(AudioManager.STREAM_MUSIC).toFloat()) }
        var show by remember { mutableStateOf(true) }
        var locked by remember { mutableStateOf(false) }
        var touch by remember { mutableIntStateOf(0) }
        var pos by remember { mutableLongStateOf(0L) }
        var dur by remember { mutableLongStateOf(0L) }
        var seeking by remember { mutableStateOf(false) }
        var seekValue by remember { mutableFloatStateOf(0f) }
        var speed by remember { mutableFloatStateOf(player.playbackParameters.speed) }
        var fit by remember { mutableIntStateOf(0) }
        var hud by remember { mutableStateOf("") }
        var leftSide by remember { mutableStateOf(true) }

        LaunchedEffect(show, playingState) {
            while (show) {
                if (!seeking) { pos = player.currentPosition; dur = player.duration.coerceAtLeast(0) }
                delay(300)
            }
        }
        LaunchedEffect(show, playingState, touch, seeking) {
            if (show && playingState && !seeking) { delay(3500); show = false }
        }
        LaunchedEffect(hud) { if (hud.isNotEmpty()) { delay(800); hud = "" } }

        Box(Modifier.fillMaxSize().background(Color.Black)) {
            AndroidView(
                factory = { ctx ->
                    PlayerView(ctx).apply {
                        useController = false
                        this.player = this@VideoPlayerActivity.player
                    }
                },
                update = { it.resizeMode = RESIZES[fit] },
                modifier = Modifier.fillMaxSize(),
            )
            Box(
                Modifier.fillMaxSize()
                    .pointerInput(locked) {
                        detectTapGestures(
                            onTap = { show = !show; touch++ },
                            onDoubleTap = { o ->
                                if (!locked) {
                                    if (o.x < size.width / 2) { seekBy(-10_000); hud = "−10s" } else { seekBy(10_000); hud = "+10s" }
                                }
                            },
                        )
                    }
                    .pointerInput(locked) {
                        if (!locked) detectVerticalDragGestures(
                            onDragStart = { leftSide = it.x < size.width / 2 },
                        ) { _, dy ->
                            val delta = -dy / size.height
                            if (leftSide) {
                                bright = ((if (bright < 0) 0.5f else bright) + delta).coerceIn(0.02f, 1f)
                                window.attributes = window.attributes.apply { screenBrightness = bright }
                                hud = "Brightness ${(bright * 100).roundToInt()}%"
                            } else {
                                volF = (volF + delta * maxVol * 1.3f).coerceIn(0f, maxVol.toFloat())
                                am.setStreamVolume(AudioManager.STREAM_MUSIC, volF.roundToInt(), 0)
                                hud = "Volume ${(volF / maxVol * 100).roundToInt()}%"
                            }
                        }
                    },
            )

            AnimatedVisibility(show && !locked, enter = fadeIn(), exit = fadeOut()) {
                Box(Modifier.fillMaxSize().background(Brush.verticalGradient(listOf(Color(0xA0000000), Color.Transparent, Color(0xB0000000))))) {
                    Row(
                        Modifier.align(Alignment.TopCenter).fillMaxWidth().statusBarsPadding().padding(horizontal = 16.dp, vertical = 8.dp),
                        verticalAlignment = Alignment.CenterVertically,
                    ) {
                        CBtn(Icons.AutoMirrored.Rounded.ArrowBack, "Back") { finish() }
                        Spacer(Modifier.width(12.dp))
                        Text(title, color = Color.White, fontSize = 16.sp, fontWeight = FontWeight.SemiBold, maxLines = 1, modifier = Modifier.weight(1f))
                        CBtn(Icons.Rounded.Lock, "Lock controls") { locked = true; show = true }
                    }
                    Row(
                        Modifier.align(Alignment.Center), horizontalArrangement = Arrangement.spacedBy(22.dp),
                        verticalAlignment = Alignment.CenterVertically,
                    ) {
                        CBtn(Icons.Rounded.SkipPrevious, "Previous", 48.dp) { touch++; player.seekToPreviousMediaItem() }
                        CBtn(Icons.Rounded.Replay10, "Back 10 seconds", 48.dp) { touch++; seekBy(-10_000) }
                        CBtn(if (playingState) Icons.Rounded.Pause else Icons.Rounded.PlayArrow, "Play or pause", 72.dp) {
                            touch++; if (player.isPlaying) player.pause() else player.play()
                        }
                        CBtn(Icons.Rounded.Forward10, "Forward 10 seconds", 48.dp) { touch++; seekBy(10_000) }
                        CBtn(Icons.Rounded.SkipNext, "Next", 48.dp) { touch++; player.seekToNextMediaItem() }
                    }
                    Column(Modifier.align(Alignment.BottomCenter).fillMaxWidth().navigationBarsPadding().padding(horizontal = 20.dp, vertical = 8.dp)) {
                        Row(verticalAlignment = Alignment.CenterVertically) {
                            Text(fmtTime(if (seeking) (seekValue * dur).toLong() else pos), color = Color.White, fontSize = 12.sp)
                            Slider(
                                value = if (seeking) seekValue else if (dur > 0) (pos.toFloat() / dur).coerceIn(0f, 1f) else 0f,
                                onValueChange = { seeking = true; seekValue = it },
                                onValueChangeFinished = { player.seekTo((seekValue * dur).toLong()); pos = (seekValue * dur).toLong(); seeking = false },
                                modifier = Modifier.weight(1f).padding(horizontal = 8.dp),
                                colors = SliderDefaults.colors(
                                    thumbColor = Neu.accent, activeTrackColor = Neu.accent, inactiveTrackColor = Color(0x55FFFFFF),
                                ),
                            )
                            Text(fmtTime(dur), color = Color.White, fontSize = 12.sp)
                        }
                        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(14.dp, Alignment.CenterHorizontally)) {
                            Chip("${speed}x") {
                                touch++
                                speed = SPEEDS[(SPEEDS.indexOf(speed).coerceAtLeast(0) + 1) % SPEEDS.size]
                                player.setPlaybackSpeed(speed)
                            }
                            Chip(listOf("Fit", "Zoom", "Stretch")[fit]) { touch++; fit = (fit + 1) % RESIZES.size }
                            Chip(if (landscape) "Landscape" else "Portrait") {
                                touch++
                                userRotated = true; landscape = !landscape
                                requestedOrientation = if (landscape) ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE
                                else ActivityInfo.SCREEN_ORIENTATION_SENSOR_PORTRAIT
                            }
                        }
                    }
                }
            }
            if (locked && show) {
                Box(Modifier.align(Alignment.CenterEnd).padding(24.dp)) {
                    CBtn(Icons.Rounded.LockOpen, "Unlock controls") { locked = false; touch++ }
                }
            }
            if (hud.isNotEmpty()) {
                Box(
                    Modifier.align(Alignment.Center).background(Color(0x99000000), RoundedCornerShape(14.dp))
                        .padding(horizontal = 18.dp, vertical = 10.dp),
                ) { Text(hud, color = Color.White, fontSize = 16.sp, fontWeight = FontWeight.SemiBold) }
            }
        }
    }

    @Composable
    private fun CBtn(icon: ImageVector, desc: String, size: androidx.compose.ui.unit.Dp = 42.dp, onClick: () -> Unit) {
        Box(
            Modifier.size(size).clip(CircleShape).background(Color(0x55000000)).clickable(onClick = onClick),
            contentAlignment = Alignment.Center,
        ) { Icon(icon, desc, tint = Color.White, modifier = Modifier.size(size * 0.5f)) }
    }

    @Composable
    private fun Chip(label: String, onClick: () -> Unit) {
        Box(
            Modifier.clip(RoundedCornerShape(20.dp)).background(Color(0x55000000)).clickable(onClick = onClick)
                .padding(horizontal = 16.dp, vertical = 8.dp),
        ) { Text(label, color = Color.White, fontSize = 13.sp, fontWeight = FontWeight.SemiBold) }
    }
}
```

---

## 12. `app/src/main/java/com/jibon/xeno/XenoApp.kt`

```kotlin
package com.jibon.xeno

import android.app.Application
import android.content.Context
import android.content.Intent
import coil.ImageLoader
import coil.ImageLoaderFactory
import coil.memory.MemoryCache
import com.jibon.xeno.data.PlayItem
import com.jibon.xeno.data.PlaylistStore
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.data.VideoItem
import com.jibon.xeno.data.VideoQueue
import com.jibon.xeno.data.toPlayItem
import com.jibon.xeno.playback.MusicController
import com.jibon.xeno.ui.Thumb
import com.jibon.xeno.ui.ThumbFetcher

class XenoApp : Application(), ImageLoaderFactory {
    lateinit var music: MusicController
        private set

    override fun onCreate() {
        super.onCreate()
        Prefs.init(this)
        PlaylistStore.load()
        music = MusicController(this)
    }

    override fun newImageLoader(): ImageLoader = ImageLoader.Builder(this)
        .components { add(ThumbFetcher.Factory(this@XenoApp), Thumb::class.java) }
        .memoryCache { MemoryCache.Builder(this@XenoApp).maxSizePercent(0.15).build() }
        .allowRgb565(true)
        .crossfade(false)
        .build()
}

val Context.xeno: XenoApp get() = applicationContext as XenoApp

fun Context.openVideos(list: List<VideoItem>, index: Int) {
    VideoQueue.items = list.map { it.toPlayItem() }
    VideoQueue.start = index
    startActivity(Intent(this, VideoPlayerActivity::class.java))
}
```

---

## 13. `app/src/main/java/com/jibon/xeno/data/MainViewModel.kt`

```kotlin
package com.jibon.xeno.data

import android.app.Application
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableLongStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.FlowPreview
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.debounce
import kotlinx.coroutines.flow.flowOn
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext

class MainViewModel(app: Application) : AndroidViewModel(app) {
    val videos = MutableStateFlow<List<VideoItem>>(emptyList())
    val audios = MutableStateFlow<List<AudioItem>>(emptyList())
    val folders = MutableStateFlow<List<FolderInfo>>(emptyList())
    val scanning = MutableStateFlow(false)
    val loaded = MutableStateFlow(false)
    val tick = MutableStateFlow(0)

    var selectedFolder by mutableStateOf<String?>(null)
    var selectedPlaylist by mutableLongStateOf(-1L)
    var addTarget by mutableStateOf<Long?>(null)

    val query = MutableStateFlow("")
    private var lastScan = 0L

    @OptIn(FlowPreview::class)
    val results: StateFlow<SearchResults> =
        combine(query.debounce(200), videos, audios) { q, v, a ->
            val s = q.trim().lowercase()
            if (s.isEmpty()) SearchResults()
            else SearchResults(
                v.filter { it.title.lowercase().contains(s) || it.folder.lowercase().contains(s) }.take(100),
                a.filter {
                    it.title.lowercase().contains(s) || it.artist.lowercase().contains(s) ||
                        it.album.lowercase().contains(s)
                }.take(100),
            )
        }.flowOn(Dispatchers.Default)
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), SearchResults())

    fun bumpTick() = tick.update { it + 1 }

    fun scan(force: Boolean = false) {
        if (scanning.value) return
        if (!force && System.currentTimeMillis() - lastScan < 30_000) return
        scanning.value = true
        viewModelScope.launch {
            val cr = getApplication<Application>().contentResolver
            val minMs = Prefs.settings.value.minAudioSec * 1000L
            val r = withContext(Dispatchers.IO) {
                try {
                    val v = MediaRepository.videos(cr)
                    val a = MediaRepository.audios(cr, minMs)
                    Triple(v, a, MediaRepository.folders(v, a))
                } catch (e: Exception) {
                    Triple(emptyList(), emptyList(), emptyList())
                }
            }
            videos.value = r.first
            audios.value = r.second
            folders.value = r.third
            lastScan = System.currentTimeMillis()
            loaded.value = true
            scanning.value = false
        }
    }
}
```

---

## 14. `app/src/main/java/com/jibon/xeno/data/MediaRepository.kt`

```kotlin
package com.jibon.xeno.data

import android.content.ContentResolver
import android.provider.MediaStore
import android.provider.MediaStore.Audio.Media as AM
import android.provider.MediaStore.Video.Media as VM

/** Real MediaStore scanning. Always call from a background dispatcher. */
object MediaRepository {

    fun videos(cr: ContentResolver): List<VideoItem> {
        val out = ArrayList<VideoItem>(512)
        val proj = arrayOf(VM._ID, VM.DISPLAY_NAME, VM.DURATION, VM.SIZE, VM.RELATIVE_PATH, VM.DATE_ADDED)
        cr.query(VM.EXTERNAL_CONTENT_URI, proj, "${VM.DURATION} > 0", null, "${VM.DATE_ADDED} DESC")?.use { c ->
            val iId = c.getColumnIndexOrThrow(VM._ID)
            val iName = c.getColumnIndexOrThrow(VM.DISPLAY_NAME)
            val iDur = c.getColumnIndexOrThrow(VM.DURATION)
            val iSize = c.getColumnIndexOrThrow(VM.SIZE)
            val iPath = c.getColumnIndexOrThrow(VM.RELATIVE_PATH)
            val iDate = c.getColumnIndexOrThrow(VM.DATE_ADDED)
            while (c.moveToNext()) {
                val name = c.getString(iName) ?: "Video"
                out.add(
                    VideoItem(
                        id = c.getLong(iId),
                        title = name.substringBeforeLast('.'),
                        durationMs = c.getLong(iDur),
                        sizeBytes = c.getLong(iSize),
                        folder = c.getString(iPath) ?: "",
                        dateAdded = c.getLong(iDate),
                    )
                )
            }
        }
        return out
    }

    fun audios(cr: ContentResolver, minMs: Long): List<AudioItem> {
        val out = ArrayList<AudioItem>(1024)
        val proj = arrayOf(
            AM._ID, AM.TITLE, AM.ARTIST, AM.ALBUM, AM.ALBUM_ID, AM.DURATION, AM.RELATIVE_PATH, AM.DATE_ADDED,
        )
        val sel = "${AM.IS_MUSIC} != 0 AND ${AM.DURATION} >= ?"
        cr.query(AM.EXTERNAL_CONTENT_URI, proj, sel, arrayOf(minMs.toString()), null)?.use { c ->
            val iId = c.getColumnIndexOrThrow(AM._ID)
            val iTitle = c.getColumnIndexOrThrow(AM.TITLE)
            val iArtist = c.getColumnIndexOrThrow(AM.ARTIST)
            val iAlbum = c.getColumnIndexOrThrow(AM.ALBUM)
            val iAlbumId = c.getColumnIndexOrThrow(AM.ALBUM_ID)
            val iDur = c.getColumnIndexOrThrow(AM.DURATION)
            val iPath = c.getColumnIndexOrThrow(AM.RELATIVE_PATH)
            val iDate = c.getColumnIndexOrThrow(AM.DATE_ADDED)
            while (c.moveToNext()) {
                val artist = c.getString(iArtist)
                val album = c.getString(iAlbum)
                out.add(
                    AudioItem(
                        id = c.getLong(iId),
                        title = c.getString(iTitle) ?: "Unknown",
                        artist = if (artist == null || artist == MediaStore.UNKNOWN_STRING) "Unknown artist" else artist,
                        album = if (album == null || album == MediaStore.UNKNOWN_STRING) "Unknown album" else album,
                        albumId = c.getLong(iAlbumId),
                        durationMs = c.getLong(iDur),
                        folder = c.getString(iPath) ?: "",
                        dateAdded = c.getLong(iDate),
                    )
                )
            }
        }
        out.sortBy { it.title.lowercase() }
        return out
    }

    fun folders(v: List<VideoItem>, a: List<AudioItem>): List<FolderInfo> {
        val vg = v.groupBy { it.folder }
        val ag = a.groupBy { it.folder }
        return (vg.keys + ag.keys)
            .map { FolderInfo(it, vg[it].orEmpty(), ag[it].orEmpty()) }
            .sortedBy { folderName(it.path).lowercase() }
    }
}
```

---

## 15. `app/src/main/java/com/jibon/xeno/data/Models.kt`

```kotlin
package com.jibon.xeno.data

import android.content.ContentUris
import android.net.Uri
import android.provider.MediaStore
import androidx.compose.runtime.Immutable

private val ALBUM_ART_BASE: Uri = Uri.parse("content://media/external/audio/albumart")

@Immutable
data class VideoItem(
    val id: Long,
    val title: String,
    val durationMs: Long,
    val sizeBytes: Long,
    val folder: String,
    val dateAdded: Long,
) {
    val uri: Uri = ContentUris.withAppendedId(MediaStore.Video.Media.EXTERNAL_CONTENT_URI, id)
}

@Immutable
data class AudioItem(
    val id: Long,
    val title: String,
    val artist: String,
    val album: String,
    val albumId: Long,
    val durationMs: Long,
    val folder: String,
    val dateAdded: Long,
) {
    val uri: Uri = ContentUris.withAppendedId(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, id)
    val artUri: Uri = ContentUris.withAppendedId(ALBUM_ART_BASE, albumId)
}

@Immutable
data class FolderInfo(val path: String, val videos: List<VideoItem>, val audios: List<AudioItem>)

@Immutable
data class Playlist(val id: Long, val name: String, val ids: List<Long>)

@Immutable
data class SearchResults(val videos: List<VideoItem> = emptyList(), val audios: List<AudioItem> = emptyList())

/** One entry of the fullscreen video queue (MediaStore video or an external Uri). */
data class PlayItem(val mediaId: Long, val key: String, val uri: Uri, val title: String)

object VideoQueue {
    var items: List<PlayItem> = emptyList()
    var start: Int = 0
}

fun VideoItem.toPlayItem() = PlayItem(id, "v$id", uri, title)

fun folderName(path: String): String =
    path.trimEnd('/').substringAfterLast('/').ifEmpty { "Internal storage" }
```

---

## 16. `app/src/main/java/com/jibon/xeno/data/PlaylistStore.kt`

```kotlin
package com.jibon.xeno.data

import kotlinx.coroutines.flow.MutableStateFlow
import org.json.JSONArray
import org.json.JSONObject

object PlaylistStore {
    const val FAV = 0L
    val state = MutableStateFlow<List<Playlist>>(emptyList())

    fun load() {
        val list = ArrayList<Playlist>()
        try {
            val arr = JSONArray(Prefs.str("playlists", "[]"))
            for (i in 0 until arr.length()) {
                val o = arr.getJSONObject(i)
                val ids = o.getJSONArray("ids")
                list.add(Playlist(o.getLong("id"), o.getString("name"), List(ids.length()) { ids.getLong(it) }))
            }
        } catch (_: Exception) { }
        if (list.none { it.id == FAV }) list.add(0, Playlist(FAV, "Favorites", emptyList()))
        state.value = list
    }

    private fun commit(list: List<Playlist>) {
        state.value = list
        val arr = JSONArray()
        list.forEach { p ->
            arr.put(JSONObject().put("id", p.id).put("name", p.name).put("ids", JSONArray(p.ids)))
        }
        Prefs.putStr("playlists", arr.toString())
    }

    fun create(name: String): Long {
        val id = (state.value.maxOfOrNull { it.id } ?: 0L) + 1
        commit(state.value + Playlist(id, name.trim().ifEmpty { "Playlist $id" }, emptyList()))
        return id
    }

    fun delete(id: Long) { if (id != FAV) commit(state.value.filter { it.id != id }) }

    fun add(id: Long, audioId: Long) = commit(state.value.map {
        if (it.id == id && audioId !in it.ids) it.copy(ids = it.ids + audioId) else it
    })

    fun remove(id: Long, audioId: Long) = commit(state.value.map {
        if (it.id == id) it.copy(ids = it.ids - audioId) else it
    })

    fun toggleFav(audioId: Long) {
        val fav = state.value.firstOrNull { it.id == FAV } ?: return
        if (audioId in fav.ids) remove(FAV, audioId) else add(FAV, audioId)
    }
}
```

---

## 17. `app/src/main/java/com/jibon/xeno/data/Prefs.kt`

```kotlin
package com.jibon.xeno.data

import android.app.Application
import android.content.Context
import android.content.SharedPreferences
import kotlinx.coroutines.flow.MutableStateFlow

data class AppSettings(
    val resume: Boolean = true,
    val minAudioSec: Int = 30,
    val speed: Float = 1f,
    val keepAwake: Boolean = true,
    val pauseOnUnplug: Boolean = true,
    val discSpin: Boolean = true,
)

object Prefs {
    lateinit var sp: SharedPreferences
        private set
    val settings = MutableStateFlow(AppSettings())

    fun init(app: Application) {
        sp = app.getSharedPreferences("xeno", Context.MODE_PRIVATE)
        settings.value = AppSettings(
            resume = sp.getBoolean("s_resume", true),
            minAudioSec = sp.getInt("s_minsec", 30),
            speed = sp.getFloat("s_speed", 1f),
            keepAwake = sp.getBoolean("s_awake", true),
            pauseOnUnplug = sp.getBoolean("s_unplug", true),
            discSpin = sp.getBoolean("s_spin", true),
        )
    }

    fun update(f: (AppSettings) -> AppSettings) {
        val s = f(settings.value)
        settings.value = s
        sp.edit()
            .putBoolean("s_resume", s.resume).putInt("s_minsec", s.minAudioSec)
            .putFloat("s_speed", s.speed).putBoolean("s_awake", s.keepAwake)
            .putBoolean("s_unplug", s.pauseOnUnplug).putBoolean("s_spin", s.discSpin)
            .apply()
    }

    fun pos(key: String): Long = sp.getLong("p_$key", 0L)
    fun dur(key: String): Long = sp.getLong("d_$key", 0L)
    fun setPos(key: String, pos: Long, dur: Long) {
        sp.edit().putLong("p_$key", pos).putLong("d_$key", dur).apply()
    }
    fun clearPos(key: String) { sp.edit().remove("p_$key").remove("d_$key").apply() }
    fun progress(id: Long): Float {
        val d = dur("v$id")
        return if (d > 0) (pos("v$id") / d.toFloat()).coerceIn(0f, 1f) else 0f
    }
    fun clearHistory() {
        val e = sp.edit()
        sp.all.keys.filter { it.startsWith("p_") || it.startsWith("d_") }.forEach { e.remove(it) }
        e.remove("last_video").apply()
    }

    var lastVideoId: Long
        get() = sp.getLong("last_video", -1L)
        set(v) { sp.edit().putLong("last_video", v).apply() }

    fun str(key: String, def: String = ""): String = sp.getString(key, def) ?: def
    fun putStr(key: String, v: String) { sp.edit().putString(key, v).apply() }
    fun bool(key: String, def: Boolean): Boolean = sp.getBoolean(key, def)
    fun putBool(key: String, v: Boolean) { sp.edit().putBoolean(key, v).apply() }
}
```

---

## 18. `app/src/main/java/com/jibon/xeno/playback/EqEngine.kt`

```kotlin
package com.jibon.xeno.playback

import android.media.audiofx.Equalizer
import com.jibon.xeno.data.Prefs
import kotlinx.coroutines.flow.MutableStateFlow

/** Real system Equalizer attached to the ExoPlayer audio session. */
object EqEngine {
    data class UiState(
        val available: Boolean = false,
        val enabled: Boolean = true,
        val min: Int = -1500,
        val max: Int = 1500,
        val freqs: List<Int> = emptyList(),
        val levels: List<Int> = emptyList(),
        val presets: List<String> = emptyList(),
        val preset: Int = -1,
    )

    val state = MutableStateFlow(UiState())
    private var eq: Equalizer? = null

    fun attach(sessionId: Int) {
        if (sessionId == 0 || sessionId == -1) return
        release()
        try {
            val e = Equalizer(0, sessionId)
            val bands = e.getNumberOfBands().toInt()
            val range = e.getBandLevelRange()
            val saved = Prefs.str("eq_levels").split(",").mapNotNull { it.toIntOrNull() }
            val enabled = Prefs.bool("eq_enabled", true)
            if (saved.size == bands) {
                saved.forEachIndexed { i, l -> e.setBandLevel(i.toShort(), l.coerceIn(range[0].toInt(), range[1].toInt()).toShort()) }
            }
            e.setEnabled(enabled)
            eq = e
            state.value = UiState(
                available = true, enabled = enabled,
                min = range[0].toInt(), max = range[1].toInt(),
                freqs = List(bands) { e.getCenterFreq(it.toShort()) / 1000 },
                levels = List(bands) { e.getBandLevel(it.toShort()).toInt() },
                presets = List(e.getNumberOfPresets().toInt()) { e.getPresetName(it.toShort()) },
                preset = Prefs.sp.getInt("eq_preset", -1),
            )
        } catch (_: Exception) {
            state.value = UiState()
        }
    }

    fun release() {
        try { eq?.release() } catch (_: Exception) { }
        eq = null
        state.value = UiState()
    }

    fun setEnabled(on: Boolean) {
        eq?.setEnabled(on)
        state.value = state.value.copy(enabled = on)
        Prefs.putBool("eq_enabled", on)
    }

    fun setBand(i: Int, level: Int) {
        val e = eq ?: return
        val l = level.coerceIn(state.value.min, state.value.max)
        e.setBandLevel(i.toShort(), l.toShort())
        state.value = state.value.copy(levels = state.value.levels.toMutableList().also { it[i] = l }, preset = -1)
    }

    fun usePreset(p: Int) {
        val e = eq ?: return
        e.usePreset(p.toShort())
        state.value = state.value.copy(
            levels = List(state.value.freqs.size) { e.getBandLevel(it.toShort()).toInt() }, preset = p,
        )
        save()
    }

    fun reset() {
        val e = eq ?: return
        state.value.freqs.indices.forEach { e.setBandLevel(it.toShort(), 0) }
        state.value = state.value.copy(levels = List(state.value.freqs.size) { 0 }, preset = -1)
        save()
    }

    fun save() {
        Prefs.putStr("eq_levels", state.value.levels.joinToString(","))
        Prefs.sp.edit().putInt("eq_preset", state.value.preset).apply()
    }
}
```

---

## 19. `app/src/main/java/com/jibon/xeno/playback/MusicController.kt`

```kotlin
@file:OptIn(UnstableApi::class)

package com.jibon.xeno.playback

import android.app.Application
import android.content.ComponentName
import android.net.Uri
import androidx.core.content.ContextCompat
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.MediaMetadata
import androidx.media3.common.Player
import androidx.media3.common.util.UnstableApi
import androidx.media3.session.MediaController
import androidx.media3.session.SessionToken
import com.google.common.util.concurrent.ListenableFuture
import com.jibon.xeno.data.AudioItem
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext

data class NowPlaying(
    val hasItem: Boolean = false,
    val id: Long = -1,
    val title: String = "",
    val artist: String = "",
    val isPlaying: Boolean = false,
    val shuffle: Boolean = false,
    val repeat: Int = Player.REPEAT_MODE_OFF,
    val durationMs: Long = 0,
    val sleepEndsAt: Long = 0,
)

/** Talks to [PlaybackService] through a MediaController. UI never touches the ExoPlayer directly. */
class MusicController(private val app: Application) {
    private var future: ListenableFuture<MediaController>? = null
    private var c: MediaController? = null
    private val pending = ArrayList<(MediaController) -> Unit>()
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)
    private var sleepJob: Job? = null
    val state = MutableStateFlow(NowPlaying())

    private val listener = object : Player.Listener {
        override fun onEvents(player: Player, events: Player.Events) { publish(player) }
    }

    fun connect() {
        if (future != null) return
        val token = SessionToken(app, ComponentName(app, PlaybackService::class.java))
        val f = MediaController.Builder(app, token).buildAsync()
        future = f
        f.addListener({
            try {
                val mc = f.get()
                c = mc
                mc.addListener(listener)
                publish(mc)
                pending.forEach { it(mc) }
                pending.clear()
            } catch (_: Exception) {
                future = null
            }
        }, ContextCompat.getMainExecutor(app))
    }

    fun release() {
        c?.removeListener(listener)
        future?.let { MediaController.releaseFuture(it) }
        future = null
        c = null
        pending.clear()
    }

    private fun withController(block: (MediaController) -> Unit) {
        val mc = c
        if (mc != null) block(mc) else { pending.add(block); connect() }
    }

    private fun publish(p: Player) {
        val item = p.currentMediaItem
        state.update {
            it.copy(
                hasItem = item != null,
                id = item?.mediaId?.toLongOrNull() ?: -1,
                title = item?.mediaMetadata?.title?.toString().orEmpty(),
                artist = item?.mediaMetadata?.artist?.toString().orEmpty(),
                isPlaying = p.isPlaying,
                shuffle = p.shuffleModeEnabled,
                repeat = p.repeatMode,
                durationMs = p.duration.coerceAtLeast(0),
            )
        }
    }

    private fun AudioItem.toMediaItem(): MediaItem = MediaItem.Builder()
        .setMediaId(id.toString())
        .setUri(uri)
        .setRequestMetadata(MediaItem.RequestMetadata.Builder().setMediaUri(uri).build())
        .setMediaMetadata(
            MediaMetadata.Builder().setTitle(title).setArtist(artist).setAlbumTitle(album).setArtworkUri(artUri).build()
        ).build()

    fun playAudio(items: List<AudioItem>, start: Int, shuffle: Boolean? = null) {
        if (items.isEmpty()) return
        scope.launch {
            val mi = withContext(Dispatchers.Default) { items.map { it.toMediaItem() } }
            withController {
                if (shuffle != null) it.shuffleModeEnabled = shuffle
                it.setMediaItems(mi, start.coerceIn(0, mi.lastIndex), C.TIME_UNSET)
                it.prepare()
                it.play()
            }
        }
    }

    fun toggle() { c?.let { if (it.isPlaying) it.pause() else it.play() } }
    fun next() { c?.seekToNext() }
    fun prev() { c?.seekToPrevious() }
    fun seek(ms: Long) { c?.seekTo(ms) }
    fun position(): Long = c?.currentPosition ?: 0L
    fun toggleShuffle() { c?.let { it.shuffleModeEnabled = !it.shuffleModeEnabled } }
    fun cycleRepeat() {
        c?.let {
            it.repeatMode = when (it.repeatMode) {
                Player.REPEAT_MODE_OFF -> Player.REPEAT_MODE_ALL
                Player.REPEAT_MODE_ALL -> Player.REPEAT_MODE_ONE
                else -> Player.REPEAT_MODE_OFF
            }
        }
    }

    fun pause() { c?.pause() }

    fun setSleep(minutes: Int) {
        sleepJob?.cancel()
        if (minutes <= 0) { state.update { it.copy(sleepEndsAt = 0) }; return }
        val end = System.currentTimeMillis() + minutes * 60_000L
        state.update { it.copy(sleepEndsAt = end) }
        sleepJob = scope.launch {
            delay(minutes * 60_000L)
            c?.pause()
            state.update { it.copy(sleepEndsAt = 0) }
        }
    }
}
```

---

## 20. `app/src/main/java/com/jibon/xeno/playback/PlaybackService.kt`

```kotlin
@file:OptIn(UnstableApi::class)

package com.jibon.xeno.playback

import android.app.PendingIntent
import android.content.Intent
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.Player
import androidx.media3.common.util.UnstableApi
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.session.MediaSession
import androidx.media3.session.MediaSessionService
import com.google.common.util.concurrent.Futures
import com.google.common.util.concurrent.ListenableFuture
import com.jibon.xeno.MainActivity
import com.jibon.xeno.data.Prefs
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.launch

/** Background music playback with a system media notification, lock-screen controls and headset support. */
class PlaybackService : MediaSessionService() {
    private var session: MediaSession? = null
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)

    override fun onCreate() {
        super.onCreate()
        val player = ExoPlayer.Builder(this)
            .setAudioAttributes(
                AudioAttributes.Builder().setUsage(C.USAGE_MEDIA).setContentType(C.AUDIO_CONTENT_TYPE_MUSIC).build(),
                true,
            )
            .setHandleAudioBecomingNoisy(Prefs.settings.value.pauseOnUnplug)
            .build()

        player.addListener(object : Player.Listener {
            override fun onAudioSessionIdChanged(audioSessionId: Int) { EqEngine.attach(audioSessionId) }
        })
        EqEngine.attach(player.audioSessionId)

        val open = PendingIntent.getActivity(
            this, 0, Intent(this, MainActivity::class.java),
            PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT,
        )
        session = MediaSession.Builder(this, player)
            .setSessionActivity(open)
            .setCallback(object : MediaSession.Callback {
                override fun onAddMediaItems(
                    mediaSession: MediaSession,
                    controller: MediaSession.ControllerInfo,
                    mediaItems: MutableList<MediaItem>,
                ): ListenableFuture<MutableList<MediaItem>> {
                    val resolved = mediaItems.map { item ->
                        val uri = item.requestMetadata.mediaUri ?: item.localConfiguration?.uri
                        if (uri != null) item.buildUpon().setUri(uri).build() else item
                    }.toMutableList()
                    return Futures.immediateFuture(resolved)
                }
            })
            .build()

        scope.launch {
            Prefs.settings.map { it.pauseOnUnplug }.distinctUntilChanged().collect {
                player.setHandleAudioBecomingNoisy(it)
            }
        }
    }

    override fun onGetSession(controllerInfo: MediaSession.ControllerInfo): MediaSession? = session

    override fun onTaskRemoved(rootIntent: Intent?) {
        val p = session?.player
        if (p == null || !p.playWhenReady || p.mediaItemCount == 0) stopSelf()
    }

    override fun onDestroy() {
        scope.cancel()
        EqEngine.release()
        session?.run {
            player.release()
            release()
        }
        session = null
        super.onDestroy()
    }
}
```

---

## 21. `app/src/main/java/com/jibon/xeno/ui/Components.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.ArrowBack
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import com.jibon.xeno.data.AudioItem
import com.jibon.xeno.data.VideoItem
import com.jibon.xeno.data.folderName

fun fmtTime(ms: Long): String {
    val s = (ms / 1000).coerceAtLeast(0)
    val h = s / 3600
    val m = (s % 3600) / 60
    val sec = s % 60
    return if (h > 0) "%d:%02d:%02d".format(h, m, sec) else "%d:%02d".format(m, sec)
}

fun fmtSize(b: Long): String = when {
    b >= 1L shl 30 -> "%.1f GB".format(b / (1L shl 30).toDouble())
    b >= 1L shl 20 -> "%d MB".format(b shr 20)
    else -> "%d KB".format(b shr 10)
}

@Composable
fun ScreenHeader(
    title: String, subtitle: String? = null, onBack: (() -> Unit)? = null,
    actions: @Composable RowScope.() -> Unit = {},
) {
    Row(
        Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 14.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        if (onBack != null) {
            NeuIconButton(Icons.AutoMirrored.Rounded.ArrowBack, "Back", onBack)
            Spacer(Modifier.width(14.dp))
        }
        Column(Modifier.weight(1f)) {
            T(title, 26, FontWeight.Bold)
            if (subtitle != null) T(subtitle, 13, color = Neu.sub)
        }
        Row(horizontalArrangement = Arrangement.spacedBy(12.dp), content = actions)
    }
}

@Composable
fun SectionTitle(text: String) {
    T(text, 17, FontWeight.SemiBold, modifier = Modifier.padding(start = 20.dp, end = 20.dp, top = 18.dp, bottom = 4.dp))
}

@Composable
fun EmptyState(icon: ImageVector, text: String, modifier: Modifier = Modifier) {
    Column(
        modifier.fillMaxSize().padding(40.dp),
        verticalArrangement = Arrangement.Center, horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Box(Modifier.size(84.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
            Icon(icon, null, tint = Neu.sub, modifier = Modifier.size(34.dp))
        }
        Spacer(Modifier.height(18.dp))
        T(text, 15, color = Neu.sub, lines = 4, align = TextAlign.Center)
    }
}

@Composable
fun VideoRow(v: VideoItem, progress: Float, onClick: () -> Unit) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, onClick) {
        Row(Modifier.padding(10.dp), verticalAlignment = Alignment.CenterVertically) {
            Box {
                Thumbnail(v.uri, Modifier.size(112.dp, 66.dp), 256, Icons.Rounded.PlayCircle)
                Box(
                    Modifier.align(Alignment.BottomEnd).padding(4.dp)
                        .background(Color(0xB323262B), RoundedCornerShape(6.dp))
                        .padding(horizontal = 5.dp, vertical = 1.dp),
                ) { T(fmtTime(v.durationMs), 10, color = Color.White) }
            }
            Spacer(Modifier.width(12.dp))
            Column(Modifier.weight(1f)) {
                T(v.title, 15, FontWeight.SemiBold, lines = 2)
                Spacer(Modifier.height(3.dp))
                T("${fmtSize(v.sizeBytes)} • ${folderName(v.folder)}", 12, color = Neu.sub)
                if (progress in 0.02f..0.97f) {
                    Spacer(Modifier.height(6.dp))
                    Box(Modifier.fillMaxWidth().height(4.dp).neuInset(CIRCLE)) {
                        Box(Modifier.fillMaxWidth(progress).fillMaxHeight().background(Neu.accent, RoundedCornerShape(2.dp)))
                    }
                }
            }
        }
    }
}

@Composable
fun AudioRow(
    a: AudioItem, active: Boolean, onClick: () -> Unit,
    trailing: ImageVector = Icons.Rounded.MoreVert, trailingDesc: String = "Add to playlist", onTrailing: () -> Unit,
) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, onClick) {
        Row(Modifier.padding(10.dp), verticalAlignment = Alignment.CenterVertically) {
            Thumbnail(a.uri, Modifier.size(52.dp), 192)
            Spacer(Modifier.width(12.dp))
            Column(Modifier.weight(1f)) {
                T(a.title, 15, FontWeight.SemiBold, color = if (active) Neu.accent else Neu.ink)
                T("${a.artist} • ${fmtTime(a.durationMs)}", 12, color = Neu.sub)
            }
            NeuIconButton(trailing, trailingDesc, onTrailing, size = 38.dp)
        }
    }
}

@Composable
fun VideoCard(v: VideoItem, onClick: () -> Unit) {
    NeuCard(Modifier.width(170.dp), 18.dp, 4.dp, onClick) {
        Column(Modifier.padding(8.dp)) {
            Thumbnail(v.uri, Modifier.fillMaxWidth().height(88.dp), 256, Icons.Rounded.PlayCircle)
            Spacer(Modifier.height(6.dp))
            T(v.title, 13, FontWeight.SemiBold, lines = 2)
            T(fmtTime(v.durationMs), 11, color = Neu.sub)
        }
    }
}

@Composable
fun AudioCard(a: AudioItem, onClick: () -> Unit) {
    NeuCard(Modifier.width(130.dp), 18.dp, 4.dp, onClick) {
        Column(Modifier.padding(8.dp)) {
            Thumbnail(a.uri, Modifier.fillMaxWidth().aspectRatio(1f), 256)
            Spacer(Modifier.height(6.dp))
            T(a.title, 13, FontWeight.SemiBold)
            T(a.artist, 11, color = Neu.sub)
        }
    }
}
```

---

## 22. `app/src/main/java/com/jibon/xeno/ui/EqScreen.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.Equalizer
import androidx.compose.material.icons.rounded.RestartAlt
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.playback.EqEngine

@Composable
fun EqScreen(back: () -> Unit) {
    val s by EqEngine.state.collectAsStateWithLifecycle()
    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Equalizer", if (s.available) "System equalizer for music playback" else null, back) {
            if (s.available) {
                NeuIconButton(Icons.Rounded.RestartAlt, "Reset", { EqEngine.reset() })
                NeuSwitch(s.enabled) { EqEngine.setEnabled(it) }
            }
        }
        if (!s.available) {
            EmptyState(Icons.Rounded.Equalizer, "The equalizer starts together with the music engine. Play a song, then come back here.")
            return@Column
        }
        if (s.presets.isNotEmpty()) {
            LazyRow(contentPadding = PaddingValues(horizontal = 20.dp, vertical = 12.dp), horizontalArrangement = Arrangement.spacedBy(12.dp)) {
                itemsIndexed(s.presets) { i, name ->
                    val sel = s.preset == i
                    NeuCard(Modifier, 22.dp, 3.dp, { EqEngine.usePreset(i) }) {
                        Box(Modifier.then(if (sel) Modifier.neuInset(22.dp) else Modifier).padding(horizontal = 18.dp, vertical = 10.dp)) {
                            T(name, 14, if (sel) FontWeight.Bold else FontWeight.Medium, if (sel) Neu.accent else Neu.ink)
                        }
                    }
                }
            }
        }
        NeuCard(Modifier.fillMaxWidth().weight(1f).padding(horizontal = 20.dp, vertical = 12.dp), 28.dp, 6.dp) {
            Row(Modifier.fillMaxSize().padding(horizontal = 8.dp, vertical = 16.dp), horizontalArrangement = Arrangement.SpaceEvenly) {
                s.freqs.forEachIndexed { i, hz ->
                    Column(Modifier.weight(1f).fillMaxHeight(), horizontalAlignment = Alignment.CenterHorizontally) {
                        T("${s.levels[i] / 100}", 12, FontWeight.SemiBold, if (s.enabled) Neu.accent else Neu.sub)
                        NeuSlider(
                            value = (s.levels[i] - s.min).toFloat() / (s.max - s.min).coerceAtLeast(1),
                            onChange = { EqEngine.setBand(i, s.min + (it * (s.max - s.min)).toInt()) },
                            modifier = Modifier.weight(1f).width(44.dp).padding(vertical = 8.dp),
                            vertical = true, onFinish = { EqEngine.save() },
                        )
                        T(if (hz >= 1000) "${hz / 1000}k" else "$hz", 12, color = Neu.sub)
                    }
                }
            }
        }
        Spacer(Modifier.height(8.dp))
    }
}
```

---

## 23. `app/src/main/java/com/jibon/xeno/ui/HomeScreen.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.PlaylistStore
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.data.VideoItem
import com.jibon.xeno.openVideos
import com.jibon.xeno.xeno
import java.util.Calendar

@Composable
fun HomeScreen(vm: MainViewModel, nav: (String) -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val videos by vm.videos.collectAsStateWithLifecycle()
    val audios by vm.audios.collectAsStateWithLifecycle()
    val scanning by vm.scanning.collectAsStateWithLifecycle()
    val loaded by vm.loaded.collectAsStateWithLifecycle()
    val tick by vm.tick.collectAsStateWithLifecycle()

    val cont: VideoItem? = remember(videos, tick) {
        videos.firstOrNull { it.id == Prefs.lastVideoId }?.takeIf { Prefs.progress(it.id) in 0.02f..0.97f }
    }
    val recentVideos = remember(videos) { videos.take(12) }
    val recentAudio = remember(audios) { audios.sortedByDescending { it.dateAdded }.take(12) }
    val greeting = remember {
        when (Calendar.getInstance().get(Calendar.HOUR_OF_DAY)) {
            in 5..11 -> "Good morning"; in 12..16 -> "Good afternoon"; in 17..21 -> "Good evening"; else -> "Good night"
        }
    }

    LazyColumn(contentPadding = PaddingValues(bottom = 24.dp)) {
        item {
            ScreenHeader(greeting, "XENO Media Player") {
                NeuIconButton(Icons.Rounded.Search, "Search", { nav("search") })
                NeuIconButton(Icons.Rounded.Settings, "Settings", { nav("settings") })
            }
            if (scanning) {
                LinearProgressIndicator(
                    Modifier.fillMaxWidth().padding(horizontal = 20.dp).height(3.dp),
                    color = Neu.accent, trackColor = Neu.insetTop,
                )
            }
        }
        if (loaded && videos.isEmpty() && audios.isEmpty()) {
            item { Box(Modifier.fillParentMaxHeight(0.7f)) { EmptyState(Icons.Rounded.VideoLibrary, "No videos or music found on this device yet.") } }
            return@LazyColumn
        }
        item {
            Row(Modifier.padding(horizontal = 20.dp, vertical = 8.dp), horizontalArrangement = Arrangement.spacedBy(16.dp)) {
                StatCard(Modifier.weight(1f), Icons.Rounded.VideoLibrary, videos.size, "Videos") { nav("videos") }
                StatCard(Modifier.weight(1f), Icons.Rounded.LibraryMusic, audios.size, "Songs") { nav("music") }
            }
        }
        if (cont != null) {
            item {
                SectionTitle("Continue watching")
                NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 8.dp), 22.dp, 5.dp, {
                    ctx.openVideos(listOf(cont), 0)
                }) {
                    Row(Modifier.padding(12.dp), verticalAlignment = Alignment.CenterVertically) {
                        Thumbnail(cont.uri, Modifier.size(120.dp, 70.dp), 256, Icons.Rounded.PlayCircle)
                        Spacer(Modifier.width(14.dp))
                        Column(Modifier.weight(1f)) {
                            T(cont.title, 15, FontWeight.SemiBold, lines = 2)
                            Spacer(Modifier.height(8.dp))
                            LinearProgressIndicator(
                                { Prefs.progress(cont.id) }, Modifier.fillMaxWidth().height(4.dp),
                                color = Neu.accent, trackColor = Neu.insetTop,
                            )
                        }
                        Spacer(Modifier.width(10.dp))
                        Icon(Icons.Rounded.PlayArrow, "Resume", tint = Neu.accent, modifier = Modifier.size(30.dp))
                    }
                }
            }
        }
        item {
            Row(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 14.dp), horizontalArrangement = Arrangement.SpaceBetween) {
                Quick(Icons.Rounded.Shuffle, "Shuffle") {
                    if (audios.isNotEmpty()) { music.playAudio(audios, audios.indices.random(), shuffle = true); nav("player") }
                }
                Quick(Icons.Rounded.Equalizer, "Equalizer") { nav("eq") }
                Quick(Icons.Rounded.Favorite, "Favorites") { vm.selectedPlaylist = PlaylistStore.FAV; nav("playlist") }
                Quick(Icons.Rounded.Refresh, "Rescan") { vm.scan(true) }
            }
        }
        if (recentVideos.isNotEmpty()) {
            item {
                SectionTitle("Recent videos")
                LazyRow(contentPadding = PaddingValues(horizontal = 20.dp, vertical = 10.dp), horizontalArrangement = Arrangement.spacedBy(16.dp)) {
                    items(recentVideos.size, key = { recentVideos[it].id }) { i ->
                        VideoCard(recentVideos[i]) { ctx.openVideos(recentVideos, i) }
                    }
                }
            }
        }
        if (recentAudio.isNotEmpty()) {
            item {
                SectionTitle("Recently added music")
                LazyRow(contentPadding = PaddingValues(horizontal = 20.dp, vertical = 10.dp), horizontalArrangement = Arrangement.spacedBy(16.dp)) {
                    items(recentAudio.size, key = { recentAudio[it].id }) { i ->
                        AudioCard(recentAudio[i]) { music.playAudio(recentAudio, i); nav("player") }
                    }
                }
            }
        }
    }
}

@Composable
private fun StatCard(modifier: Modifier, icon: ImageVector, count: Int, label: String, onClick: () -> Unit) {
    NeuCard(modifier, 22.dp, 5.dp, onClick) {
        Row(Modifier.padding(16.dp), verticalAlignment = Alignment.CenterVertically) {
            Box(Modifier.size(44.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
                Icon(icon, null, tint = Neu.accent, modifier = Modifier.size(22.dp))
            }
            Spacer(Modifier.width(12.dp))
            Column {
                T("$count", 22, FontWeight.Bold)
                T(label, 12, color = Neu.sub)
            }
        }
    }
}

@Composable
private fun Quick(icon: ImageVector, label: String, onClick: () -> Unit) {
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        NeuIconButton(icon, label, onClick, size = 56.dp)
        Spacer(Modifier.height(6.dp))
        T(label, 11, color = Neu.sub)
    }
}
```

---

## 24. `app/src/main/java/com/jibon/xeno/ui/LibraryScreens.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.activity.compose.BackHandler
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.runtime.*
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.AudioItem
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.data.VideoItem
import com.jibon.xeno.data.folderName
import com.jibon.xeno.openVideos
import com.jibon.xeno.xeno

private val SORTS = listOf("Newest", "Name", "Size", "Duration")

@Composable
fun VideosScreen(vm: MainViewModel) {
    val ctx = LocalContext.current
    val videos by vm.videos.collectAsStateWithLifecycle()
    val tick by vm.tick.collectAsStateWithLifecycle()
    var sort by rememberSaveable { mutableIntStateOf(0) }
    val sorted = remember(videos, sort) {
        when (sort) {
            0 -> videos
            1 -> videos.sortedBy { it.title.lowercase() }
            2 -> videos.sortedByDescending { it.sizeBytes }
            else -> videos.sortedByDescending { it.durationMs }
        }
    }
    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Videos", "${videos.size} videos • ${SORTS[sort]}") {
            NeuIconButton(Icons.Rounded.Sort, "Change sort order", { sort = (sort + 1) % SORTS.size })
        }
        if (sorted.isEmpty()) EmptyState(Icons.Rounded.VideoLibrary, "No videos found.")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            itemsIndexed(sorted, key = { _, v -> v.id }, contentType = { _, _ -> 0 }) { i, v ->
                VideoRow(v, remember(v.id, tick) { Prefs.progress(v.id) }) { ctx.openVideos(sorted, i) }
            }
        }
    }
}

@Composable
fun MusicScreen(vm: MainViewModel) {
    val music = LocalContext.current.xeno.music
    val audios by vm.audios.collectAsStateWithLifecycle()
    val np by music.state.collectAsStateWithLifecycle()
    var mode by rememberSaveable { mutableIntStateOf(0) }
    var group by rememberSaveable { mutableStateOf<String?>(null) }
    BackHandler(group != null) { group = null }

    val groups = remember(audios, mode) {
        if (mode == 0) emptyList()
        else audios.groupBy { if (mode == 1) it.album else it.artist }.entries.sortedBy { it.key.lowercase() }
            .map { Triple(it.key, it.value.size, it.value.first()) }
    }
    val songs = remember(audios, mode, group) {
        val g = group
        if (g == null) audios else audios.filter { (if (mode == 1) it.album else it.artist) == g }
    }

    Column(Modifier.fillMaxSize()) {
        ScreenHeader(group ?: "Music", "${if (group == null && mode != 0) groups.size else songs.size} ${if (group == null && mode == 1) "albums" else if (group == null && mode == 2) "artists" else "songs"}") {
            if (group != null) NeuIconButton(Icons.Rounded.Close, "Close", { group = null })
            NeuIconButton(Icons.Rounded.Shuffle, "Shuffle play", {
                if (songs.isNotEmpty()) music.playAudio(songs, songs.indices.random(), shuffle = true)
            })
        }
        if (group == null) {
            Row(
                Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 4.dp).neuInset(CIRCLE).padding(4.dp),
            ) {
                listOf("Songs", "Albums", "Artists").forEachIndexed { i, label ->
                    val sel = mode == i
                    Box(
                        Modifier.weight(1f).then(if (sel) Modifier.neuRaised(CIRCLE, 3.dp) else Modifier)
                            .tap { mode = i }.padding(vertical = 10.dp),
                        contentAlignment = Alignment.Center,
                    ) { T(label, 14, if (sel) FontWeight.Bold else FontWeight.Medium, if (sel) Neu.accent else Neu.sub) }
                }
            }
        }
        if (audios.isEmpty()) EmptyState(Icons.Rounded.LibraryMusic, "No music found.")
        else if (group == null && mode != 0) LazyColumn(contentPadding = PaddingValues(top = 8.dp, bottom = 20.dp)) {
            items(groups, key = { it.first }, contentType = { 1 }) { (name, count, first) ->
                NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, { group = name }) {
                    Row(Modifier.padding(10.dp), verticalAlignment = Alignment.CenterVertically) {
                        Thumbnail(first.uri, Modifier.size(52.dp), 192, if (mode == 2) Icons.Rounded.Person else Icons.Rounded.Album)
                        Spacer(Modifier.width(12.dp))
                        Column(Modifier.weight(1f)) {
                            T(name, 15, FontWeight.SemiBold)
                            T("$count songs", 12, color = Neu.sub)
                        }
                        Icon(Icons.Rounded.ChevronRight, null, tint = Neu.sub)
                    }
                }
            }
        } else LazyColumn(contentPadding = PaddingValues(top = 8.dp, bottom = 20.dp)) {
            itemsIndexed(songs, key = { _, a -> a.id }, contentType = { _, _ -> 2 }) { i, a ->
                AudioRow(a, np.id == a.id, { music.playAudio(songs, i) }, onTrailing = { vm.addTarget = a.id })
            }
        }
    }
}

@Composable
fun FoldersScreen(vm: MainViewModel, nav: (String) -> Unit) {
    val folders by vm.folders.collectAsStateWithLifecycle()
    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Folders", "${folders.size} folders")
        if (folders.isEmpty()) EmptyState(Icons.Rounded.Folder, "No media folders found.")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            items(folders, key = { it.path }) { f ->
                NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, {
                    vm.selectedFolder = f.path; nav("folder")
                }) {
                    Row(Modifier.padding(14.dp), verticalAlignment = Alignment.CenterVertically) {
                        Box(Modifier.size(48.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
                            Icon(Icons.Rounded.Folder, null, tint = Neu.accent)
                        }
                        Spacer(Modifier.width(14.dp))
                        Column(Modifier.weight(1f)) {
                            T(folderName(f.path), 16, FontWeight.SemiBold)
                            T("${f.videos.size} videos • ${f.audios.size} songs", 12, color = Neu.sub)
                            T(f.path.ifEmpty { "/" }, 11, color = Neu.sub)
                        }
                    }
                }
            }
        }
    }
}

@Composable
fun FolderDetailScreen(vm: MainViewModel, back: () -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val folders by vm.folders.collectAsStateWithLifecycle()
    val np by music.state.collectAsStateWithLifecycle()
    val tick by vm.tick.collectAsStateWithLifecycle()
    val f = folders.firstOrNull { it.path == vm.selectedFolder }
    Column(Modifier.fillMaxSize()) {
        ScreenHeader(folderName(f?.path ?: ""), "${f?.videos?.size ?: 0} videos • ${f?.audios?.size ?: 0} songs", back)
        if (f == null) EmptyState(Icons.Rounded.Folder, "This folder is empty.")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            itemsIndexed(f.videos, key = { _, v -> "v${v.id}" }) { i, v ->
                VideoRow(v, remember(v.id, tick) { Prefs.progress(v.id) }) { ctx.openVideos(f.videos, i) }
            }
            itemsIndexed(f.audios, key = { _, a -> "a${a.id}" }) { i, a ->
                AudioRow(a, np.id == a.id, { music.playAudio(f.audios, i) }, onTrailing = { vm.addTarget = a.id })
            }
        }
    }
}
```

---

## 25. `app/src/main/java/com/jibon/xeno/ui/Neu.kt`

```kotlin
package com.jibon.xeno.ui

import android.graphics.Paint as NPaint
import androidx.compose.animation.core.animateDpAsState
import androidx.compose.animation.core.tween
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.clickable
import androidx.compose.foundation.gestures.awaitEachGesture
import androidx.compose.foundation.gestures.awaitFirstDown
import androidx.compose.foundation.gestures.drag
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.interaction.collectIsPressedAsState
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.draw.drawBehind
import androidx.compose.ui.draw.drawWithCache
import androidx.compose.ui.geometry.CornerRadius
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.drawscope.DrawScope
import androidx.compose.ui.graphics.drawscope.drawIntoCanvas
import androidx.compose.ui.graphics.nativeCanvas
import androidx.compose.ui.graphics.toArgb
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.platform.LocalDensity
import androidx.compose.ui.semantics.Role
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.IntOffset
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

/** Design tokens: warm ivory surfaces, soft light/dark shadow pair, terracotta accent. */
object Neu {
    val bg = Color(0xFFE9E4DC)
    val surface = Color(0xFFEFEBE4)
    val shadowDark = Color(0xD9BDB4A5)
    val shadowLight = Color(0xFFFFFFFF)
    val accent = Color(0xFFC8613F)
    val ink = Color(0xFF23262B)
    val sub = Color(0xFF7F786E)
    val insetTop = Color(0xFFDAD3C8)
    val insetBottom = Color(0xFFF4F0EA)
}

val CIRCLE = 999.dp

@Composable
fun XenoTheme(content: @Composable () -> Unit) {
    MaterialTheme(
        colorScheme = lightColorScheme(
            primary = Neu.accent, onPrimary = Color.White, secondary = Neu.accent,
            surface = Neu.surface, background = Neu.bg, onSurface = Neu.ink, surfaceVariant = Neu.surface,
        ),
        content = content,
    )
}

/** Raised soft-UI surface: one dark shadow bottom-right + one light shadow top-left. Cached per size, no blur layers. */
fun Modifier.neuRaised(radius: Dp = 20.dp, depth: Dp = 5.dp, fill: Color = Neu.surface): Modifier =
    drawWithCache {
        val r = radius.toPx()
        val d = depth.toPx()
        val dark = NPaint(NPaint.ANTI_ALIAS_FLAG).apply {
            color = fill.toArgb(); setShadowLayer(d * 1.8f, d, d, Neu.shadowDark.toArgb())
        }
        val light = NPaint(NPaint.ANTI_ALIAS_FLAG).apply {
            color = fill.toArgb(); setShadowLayer(d * 1.8f, -d, -d, Neu.shadowLight.toArgb())
        }
        onDrawBehind {
            drawIntoCanvas { c ->
                c.nativeCanvas.drawRoundRect(0f, 0f, size.width, size.height, r, r, dark)
                c.nativeCanvas.drawRoundRect(0f, 0f, size.width, size.height, r, r, light)
            }
        }
    }

/** Pressed-in surface (gradient based, very cheap). */
fun Modifier.neuInset(radius: Dp = 16.dp): Modifier = drawBehind {
    val r = radius.toPx()
    drawRoundRect(
        Brush.linearGradient(listOf(Neu.insetTop, Neu.insetBottom), Offset.Zero, Offset(size.width, size.height)),
        cornerRadius = CornerRadius(r, r),
    )
}

class NeuPaints(depth: Float, fill: Color = Neu.surface) {
    private val dark = NPaint(NPaint.ANTI_ALIAS_FLAG).apply {
        color = fill.toArgb(); setShadowLayer(depth * 1.8f, depth, depth, Neu.shadowDark.toArgb())
    }
    private val light = NPaint(NPaint.ANTI_ALIAS_FLAG).apply {
        color = fill.toArgb(); setShadowLayer(depth * 1.8f, -depth, -depth, Neu.shadowLight.toArgb())
    }
    fun DrawScope.circle(c: Offset, r: Float) {
        drawIntoCanvas {
            it.nativeCanvas.drawCircle(c.x, c.y, r, dark)
            it.nativeCanvas.drawCircle(c.x, c.y, r, light)
        }
    }
}

@Composable
fun Modifier.tap(role: Role = Role.Button, onClick: () -> Unit): Modifier =
    clickable(interactionSource = remember { MutableInteractionSource() }, indication = null, role = role, onClick = onClick)

@Composable
fun T(
    text: String, size: Int = 15, weight: FontWeight = FontWeight.Medium, color: Color = Neu.ink,
    modifier: Modifier = Modifier, lines: Int = 1, align: TextAlign? = null,
) = Text(
    text, modifier, color = color, fontSize = size.sp, fontWeight = weight,
    maxLines = lines, overflow = TextOverflow.Ellipsis, textAlign = align,
)

@Composable
fun NeuCard(
    modifier: Modifier = Modifier, radius: Dp = 20.dp, depth: Dp = 5.dp, onClick: (() -> Unit)? = null,
    content: @Composable BoxScope.() -> Unit,
) {
    Box(
        modifier.neuRaised(radius, depth).clip(RoundedCornerShape(radius))
            .then(if (onClick != null) Modifier.clickable(onClick = onClick) else Modifier),
        content = content,
    )
}

@Composable
fun NeuIconButton(
    icon: ImageVector, desc: String, onClick: () -> Unit, modifier: Modifier = Modifier,
    size: Dp = 46.dp, tint: Color = Neu.ink, selected: Boolean = false, filled: Color? = null,
) {
    val src = remember { MutableInteractionSource() }
    val pressed by src.collectIsPressedAsState()
    val base = modifier.size(size)
    val m = when {
        filled != null -> base.neuRaised(CIRCLE, if (pressed) 2.dp else 5.dp, filled)
        pressed || selected -> base.neuInset(CIRCLE)
        else -> base.neuRaised(CIRCLE, 4.dp)
    }
    Box(
        m.clip(CircleShape).clickable(interactionSource = src, indication = null, role = Role.Button, onClick = onClick),
        contentAlignment = Alignment.Center,
    ) {
        Icon(icon, desc, tint = if (selected) Neu.accent else tint, modifier = Modifier.size(size * 0.46f))
    }
}

@Composable
fun NeuSwitch(checked: Boolean, onChange: (Boolean) -> Unit) {
    val x by animateDpAsState(if (checked) 24.dp else 0.dp, tween(140), label = "sw")
    Box(
        Modifier.size(56.dp, 32.dp).neuInset(CIRCLE).tap(Role.Switch) { onChange(!checked) }.padding(3.dp),
    ) {
        Box(
            Modifier.offset { IntOffset(x.roundToPx(), 0) }.size(26.dp)
                .neuRaised(CIRCLE, 3.dp, if (checked) Neu.accent else Neu.surface),
        )
    }
}

/** Inset track + accent fill + raised thumb. Works horizontally or vertically. */
@Composable
fun NeuSlider(
    value: Float, onChange: (Float) -> Unit, modifier: Modifier = Modifier,
    vertical: Boolean = false, onFinish: () -> Unit = {},
) {
    val change by rememberUpdatedState(onChange)
    val finish by rememberUpdatedState(onFinish)
    val dens = LocalDensity.current.density
    val paints = remember(dens) { NeuPaints(3f * dens) }
    Canvas(
        modifier.pointerInput(vertical) {
            awaitEachGesture {
                val tr = 12.dp.toPx()
                fun f(o: Offset): Float =
                    if (vertical) 1f - ((o.y - tr) / (size.height - 2 * tr)).coerceIn(0f, 1f)
                    else ((o.x - tr) / (size.width - 2 * tr)).coerceIn(0f, 1f)
                val down = awaitFirstDown()
                change(f(down.position)); down.consume()
                drag(down.id) { ch -> change(f(ch.position)); ch.consume() }
                finish()
            }
        },
    ) {
        val v = value.coerceIn(0f, 1f)
        val thick = 8.dp.toPx()
        val tr = 12.dp.toPx()
        val track = Brush.linearGradient(listOf(Neu.insetTop, Neu.insetBottom), Offset.Zero, Offset(size.width, size.height))
        if (vertical) {
            val x = size.width / 2
            val top = tr
            val bot = size.height - tr
            val y = bot - (bot - top) * v
            drawRoundRect(track, Offset(x - thick / 2, top), Size(thick, bot - top), CornerRadius(thick / 2))
            drawRoundRect(Neu.accent, Offset(x - thick / 2, y), Size(thick, bot - y), CornerRadius(thick / 2))
            with(paints) { circle(Offset(x, y), tr) }
            drawCircle(Neu.accent, 4.dp.toPx(), Offset(x, y))
        } else {
            val y = size.height / 2
            val l = tr
            val r = size.width - tr
            val x = l + (r - l) * v
            drawRoundRect(track, Offset(l, y - thick / 2), Size(r - l, thick), CornerRadius(thick / 2))
            drawRoundRect(Neu.accent, Offset(l, y - thick / 2), Size(x - l, thick), CornerRadius(thick / 2))
            with(paints) { circle(Offset(x, y), tr) }
            drawCircle(Neu.accent, 4.dp.toPx(), Offset(x, y))
        }
    }
}
```

---

## 26. `app/src/main/java/com/jibon/xeno/ui/PlayerScreen.kt`

```kotlin
package com.jibon.xeno.ui

import android.content.ContentUris
import android.media.AudioManager
import android.provider.MediaStore
import androidx.compose.animation.core.Animatable
import androidx.compose.animation.core.LinearEasing
import androidx.compose.animation.core.tween
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.gestures.awaitEachGesture
import androidx.compose.foundation.gestures.awaitFirstDown
import androidx.compose.foundation.gestures.drag
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.ArrowBack
import androidx.compose.material.icons.automirrored.rounded.PlaylistAdd
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.graphicsLayer
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.platform.LocalDensity
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.media3.common.Player
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.PlaylistStore
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.playback.NowPlaying
import com.jibon.xeno.xeno
import kotlinx.coroutines.delay
import kotlin.math.atan2
import kotlin.math.cos
import kotlin.math.hypot
import kotlin.math.roundToInt
import kotlin.math.sin

@Composable
fun PlayerScreen(vm: MainViewModel, nav: (String) -> Unit, back: () -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val np by music.state.collectAsStateWithLifecycle()
    val st by Prefs.settings.collectAsStateWithLifecycle()
    val lists by PlaylistStore.state.collectAsStateWithLifecycle()
    val fav = lists.firstOrNull { it.id == PlaylistStore.FAV }?.ids?.contains(np.id) == true

    var pos by remember { mutableLongStateOf(0L) }
    var dragging by remember { mutableStateOf(false) }
    var dragFrac by remember { mutableFloatStateOf(0f) }
    var sleepDialog by remember { mutableStateOf(false) }
    val am = remember { ctx.getSystemService(AudioManager::class.java) }
    val maxVol = remember { am.getStreamMaxVolume(AudioManager.STREAM_MUSIC).coerceAtLeast(1) }
    var vol by remember { mutableFloatStateOf(am.getStreamVolume(AudioManager.STREAM_MUSIC).toFloat() / maxVol) }

    LaunchedEffect(np.hasItem) { if (!np.hasItem) back() }
    LaunchedEffect(np.id, np.isPlaying) {
        pos = music.position()
        if (np.isPlaying) while (true) {
            delay(400)
            if (!dragging) pos = music.position()
        }
    }

    Column(Modifier.fillMaxSize().padding(horizontal = 24.dp)) {
        Row(Modifier.fillMaxWidth().padding(vertical = 12.dp), verticalAlignment = Alignment.CenterVertically) {
            NeuIconButton(Icons.AutoMirrored.Rounded.ArrowBack, "Back", back)
            T("Now Playing", 16, FontWeight.SemiBold, modifier = Modifier.weight(1f), align = androidx.compose.ui.text.style.TextAlign.Center)
            NeuIconButton(Icons.Rounded.Equalizer, "Equalizer", { nav("eq") })
        }
        T(np.artist, 15, color = Neu.sub)
        T(np.title, 28, FontWeight.Bold, lines = 2)

        Disc(
            np, st.discSpin, vol,
            onVol = { v ->
                vol = v
                am.setStreamVolume(AudioManager.STREAM_MUSIC, (v * maxVol).roundToInt(), 0)
            },
            modifier = Modifier.weight(1f).fillMaxWidth().padding(vertical = 8.dp),
        )

        val dur = np.durationMs
        val frac = if (dur > 0) (if (dragging) dragFrac else pos.toFloat() / dur).coerceIn(0f, 1f) else 0f
        NeuSlider(
            frac, { dragging = true; dragFrac = it }, Modifier.fillMaxWidth().height(32.dp),
            onFinish = { music.seek((dragFrac * dur).toLong()); pos = (dragFrac * dur).toLong(); dragging = false },
        )
        Row(Modifier.fillMaxWidth().padding(horizontal = 6.dp), horizontalArrangement = Arrangement.SpaceBetween) {
            T(fmtTime(if (dragging) (dragFrac * dur).toLong() else pos), 12, color = Neu.sub)
            T(fmtTime(dur), 12, color = Neu.sub)
        }
        Spacer(Modifier.height(14.dp))
        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween, verticalAlignment = Alignment.CenterVertically) {
            NeuIconButton(Icons.Rounded.Shuffle, "Shuffle", { music.toggleShuffle() }, selected = np.shuffle)
            NeuIconButton(Icons.Rounded.SkipPrevious, "Previous", { music.prev() }, size = 54.dp)
            NeuIconButton(
                if (np.isPlaying) Icons.Rounded.Pause else Icons.Rounded.PlayArrow, "Play or pause", { music.toggle() },
                size = 76.dp, tint = Color.White, filled = Neu.ink,
            )
            NeuIconButton(Icons.Rounded.SkipNext, "Next", { music.next() }, size = 54.dp)
            NeuIconButton(
                if (np.repeat == Player.REPEAT_MODE_ONE) Icons.Rounded.RepeatOne else Icons.Rounded.Repeat,
                "Repeat", { music.cycleRepeat() }, selected = np.repeat != Player.REPEAT_MODE_OFF,
            )
        }
        Spacer(Modifier.height(22.dp))
        Row(Modifier.fillMaxWidth().padding(bottom = 18.dp), horizontalArrangement = Arrangement.SpaceEvenly) {
            NeuIconButton(
                if (fav) Icons.Rounded.Favorite else Icons.Rounded.FavoriteBorder, "Favorite",
                { PlaylistStore.toggleFav(np.id) }, size = 44.dp, tint = if (fav) Neu.accent else Neu.ink,
            )
            NeuIconButton(Icons.AutoMirrored.Rounded.PlaylistAdd, "Add to playlist", { vm.addTarget = np.id }, size = 44.dp)
            NeuIconButton(Icons.Rounded.Bedtime, "Sleep timer", { sleepDialog = true }, size = 44.dp, selected = np.sleepEndsAt > 0)
        }
    }

    if (sleepDialog) {
        AlertDialog(
            onDismissRequest = { sleepDialog = false },
            title = { T("Sleep timer", 20, FontWeight.Bold) },
            text = {
                Column {
                    listOf(0 to "Off", 15 to "15 minutes", 30 to "30 minutes", 45 to "45 minutes", 60 to "1 hour").forEach { (m, label) ->
                        Box(Modifier.fillMaxWidth().tap { music.setSleep(m); sleepDialog = false }.padding(vertical = 12.dp)) {
                            T(label, 16)
                        }
                    }
                }
            },
            confirmButton = {},
            dismissButton = { TextButton({ sleepDialog = false }) { Text("Close", color = Neu.sub) } },
            containerColor = Neu.surface,
        )
    }
}

/** Vinyl-style disc. The outer ring is the real music volume control (drag it). */
@Composable
private fun Disc(np: NowPlaying, spin: Boolean, vol: Float, onVol: (Float) -> Unit, modifier: Modifier) {
    val rot = remember { Animatable(0f) }
    LaunchedEffect(spin, np.isPlaying) {
        if (spin && np.isPlaying) while (true) {
            rot.animateTo(rot.value + 360f, tween(14000, easing = LinearEasing))
            rot.snapTo(rot.value % 360f)
        }
    }
    val dens = LocalDensity.current.density
    val paints = remember(dens) { NeuPaints(7f * dens) }
    val artUri = remember(np.id) { ContentUris.withAppendedId(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, np.id) }
    val albumUri = remember(artUri) { artUri }
    val setVol by rememberUpdatedState(onVol)

    BoxWithConstraints(modifier, contentAlignment = Alignment.Center) {
        val s = minOf(maxWidth, maxHeight)
        Box(
            Modifier.size(s).pointerInput(Unit) {
                awaitEachGesture {
                    val down = awaitFirstDown()
                    val cx = size.width / 2f
                    val cy = size.height / 2f
                    if (hypot(down.position.x - cx, down.position.y - cy) < size.width * 0.40f) return@awaitEachGesture
                    fun setFrom(o: Offset) {
                        val dx = o.x - cx
                        val dy = o.y - cy
                        val deg = if (dx <= 1f) (if (dy < 0) -90f else 90f)
                        else Math.toDegrees(atan2(dy, dx).toDouble()).toFloat().coerceIn(-90f, 90f)
                        setVol((1f - (deg + 90f) / 180f).coerceIn(0f, 1f))
                    }
                    setFrom(down.position); down.consume()
                    drag(down.id) { setFrom(it.position); it.consume() }
                }
            },
            contentAlignment = Alignment.Center,
        ) {
            Canvas(Modifier.fillMaxSize()) {
                val c = center
                val ringR = size.minDimension / 2 - 12.dp.toPx()
                val sw = 4.dp.toPx()
                val tl = Offset(c.x - ringR, c.y - ringR)
                val sz = Size(ringR * 2, ringR * 2)
                drawArc(Neu.insetTop, -90f, 180f, false, tl, sz, style = Stroke(sw, cap = StrokeCap.Round))
                val kAng = 90f - 180f * vol
                drawArc(Neu.accent, kAng, 90f - kAng, false, tl, sz, style = Stroke(sw, cap = StrokeCap.Round))
                val rad = Math.toRadians(kAng.toDouble())
                val k = Offset(c.x + ringR * cos(rad).toFloat(), c.y + ringR * sin(rad).toFloat())
                drawCircle(Neu.ink, 9.dp.toPx(), k)
                drawCircle(Neu.accent, 5.dp.toPx(), k)
                with(paints) { circle(c, size.minDimension * 0.38f) }
            }
            T("+", 18, FontWeight.Bold, Neu.sub, Modifier.align(Alignment.TopCenter).padding(top = 0.dp))
            T("−", 18, FontWeight.Bold, Neu.sub, Modifier.align(Alignment.BottomCenter))
            Box(Modifier.fillMaxSize(0.76f).graphicsLayer { rotationZ = rot.value }, contentAlignment = Alignment.Center) {
                Canvas(Modifier.fillMaxSize()) {
                    val r = size.minDimension / 2
                    for (i in 1..5) drawCircle(Color(0x14000000), r * (1f - i * 0.07f), style = Stroke(1.dp.toPx()))
                }
                Thumbnail(albumUri, Modifier.fillMaxSize(0.46f).clip(CircleShape), 384, radius = 999.dp)
            }
        }
    }
}
```

---

## 27. `app/src/main/java/com/jibon/xeno/ui/PlaylistScreens.kt`

```kotlin
package com.jibon.xeno.ui

import android.widget.Toast
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.QueueMusic
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.PlaylistStore
import com.jibon.xeno.xeno

@Composable
fun PlaylistsScreen(vm: MainViewModel, nav: (String) -> Unit) {
    val lists by PlaylistStore.state.collectAsStateWithLifecycle()
    var creating by remember { mutableStateOf(false) }
    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Playlists", "${lists.size} playlists") {
            NeuIconButton(Icons.Rounded.Add, "New playlist", { creating = true })
        }
        LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            items(lists, key = { it.id }) { p ->
                NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, {
                    vm.selectedPlaylist = p.id; nav("playlist")
                }) {
                    Row(Modifier.padding(14.dp), verticalAlignment = Alignment.CenterVertically) {
                        Box(Modifier.size(48.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
                            Icon(
                                if (p.id == PlaylistStore.FAV) Icons.Rounded.Favorite else Icons.AutoMirrored.Rounded.QueueMusic,
                                null, tint = Neu.accent,
                            )
                        }
                        Spacer(Modifier.width(14.dp))
                        Column(Modifier.weight(1f)) {
                            T(p.name, 16, FontWeight.SemiBold)
                            T("${p.ids.size} songs", 12, color = Neu.sub)
                        }
                        Icon(Icons.Rounded.ChevronRight, null, tint = Neu.sub)
                    }
                }
            }
        }
    }
    if (creating) NewPlaylistDialog({ creating = false }) { PlaylistStore.create(it); creating = false }
}

@Composable
fun PlaylistDetailScreen(vm: MainViewModel, back: () -> Unit) {
    val music = LocalContext.current.xeno.music
    val lists by PlaylistStore.state.collectAsStateWithLifecycle()
    val audios by vm.audios.collectAsStateWithLifecycle()
    val np by music.state.collectAsStateWithLifecycle()
    val pl = lists.firstOrNull { it.id == vm.selectedPlaylist }
    val songs = remember(pl, audios) {
        val map = audios.associateBy { it.id }
        pl?.ids?.mapNotNull { map[it] }.orEmpty()
    }
    var confirmDelete by remember { mutableStateOf(false) }

    Column(Modifier.fillMaxSize()) {
        ScreenHeader(pl?.name ?: "Playlist", "${songs.size} songs", back) {
            NeuIconButton(Icons.Rounded.PlayArrow, "Play all", { music.playAudio(songs, 0) })
            if (pl != null && pl.id != PlaylistStore.FAV) {
                NeuIconButton(Icons.Rounded.Delete, "Delete playlist", { confirmDelete = true })
            }
        }
        if (songs.isEmpty()) EmptyState(Icons.AutoMirrored.Rounded.QueueMusic, "No songs here yet. Use the ⋮ button on any song to add it.")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            itemsIndexed(songs, key = { _, a -> a.id }) { i, a ->
                AudioRow(a, np.id == a.id, { music.playAudio(songs, i) }, Icons.Rounded.Close, "Remove from playlist") {
                    PlaylistStore.remove(vm.selectedPlaylist, a.id)
                }
            }
        }
    }
    if (confirmDelete && pl != null) {
        AlertDialog(
            onDismissRequest = { confirmDelete = false },
            title = { T("Delete \"${pl.name}\"?", 18, FontWeight.Bold) },
            confirmButton = { TextButton({ PlaylistStore.delete(pl.id); confirmDelete = false; back() }) { Text("Delete", color = Neu.accent) } },
            dismissButton = { TextButton({ confirmDelete = false }) { Text("Cancel", color = Neu.sub) } },
            containerColor = Neu.surface,
        )
    }
}

@Composable
fun NewPlaylistDialog(onDismiss: () -> Unit, onCreate: (String) -> Unit) {
    var name by remember { mutableStateOf("") }
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { T("New playlist", 20, FontWeight.Bold) },
        text = {
            Box(Modifier.fillMaxWidth().neuInset(16.dp)) {
                TextField(
                    name, { name = it }, singleLine = true, placeholder = { Text("Playlist name") },
                    colors = TextFieldDefaults.colors(
                        focusedContainerColor = Color.Transparent, unfocusedContainerColor = Color.Transparent,
                        focusedIndicatorColor = Color.Transparent, unfocusedIndicatorColor = Color.Transparent,
                        cursorColor = Neu.accent,
                    ),
                )
            }
        },
        confirmButton = { TextButton({ onCreate(name) }, enabled = name.isNotBlank()) { Text("Create", color = Neu.accent) } },
        dismissButton = { TextButton(onDismiss) { Text("Cancel", color = Neu.sub) } },
        containerColor = Neu.surface,
    )
}

@Composable
fun AddToPlaylistDialog(vm: MainViewModel) {
    val target = vm.addTarget ?: return
    val ctx = LocalContext.current
    val lists by PlaylistStore.state.collectAsStateWithLifecycle()
    var creating by remember { mutableStateOf(false) }
    if (creating) {
        NewPlaylistDialog({ creating = false }) { name ->
            PlaylistStore.add(PlaylistStore.create(name), target)
            Toast.makeText(ctx, "Added to $name", Toast.LENGTH_SHORT).show()
            creating = false; vm.addTarget = null
        }
        return
    }
    AlertDialog(
        onDismissRequest = { vm.addTarget = null },
        title = { T("Add to playlist", 20, FontWeight.Bold) },
        text = {
            LazyColumn(Modifier.heightIn(max = 300.dp)) {
                items(lists, key = { it.id }) { p ->
                    Row(
                        Modifier.fillMaxWidth().tap {
                            PlaylistStore.add(p.id, target)
                            Toast.makeText(ctx, "Added to ${p.name}", Toast.LENGTH_SHORT).show()
                            vm.addTarget = null
                        }.padding(vertical = 12.dp),
                        verticalAlignment = Alignment.CenterVertically,
                    ) {
                        Icon(if (p.id == PlaylistStore.FAV) Icons.Rounded.Favorite else Icons.AutoMirrored.Rounded.QueueMusic, null, tint = Neu.accent)
                        Spacer(Modifier.width(12.dp))
                        T(p.name, 16)
                    }
                }
            }
        },
        confirmButton = { TextButton({ creating = true }) { Text("New playlist", color = Neu.accent) } },
        dismissButton = { TextButton({ vm.addTarget = null }) { Text("Cancel", color = Neu.sub) } },
        containerColor = Neu.surface,
    )
}
```

---

## 28. `app/src/main/java/com/jibon/xeno/ui/Root.kt`

```kotlin
package com.jibon.xeno.ui

import android.Manifest
import android.content.Intent
import android.content.pm.PackageManager
import android.net.Uri
import android.os.Build
import android.provider.Settings
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.animation.core.tween
import androidx.compose.animation.fadeIn
import androidx.compose.animation.fadeOut
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.rounded.QueueMusic
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.core.content.ContextCompat
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.compose.LifecycleEventEffect
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.currentBackStackEntryAsState
import androidx.navigation.compose.rememberNavController
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.playback.MusicController
import com.jibon.xeno.playback.NowPlaying
import com.jibon.xeno.xeno

private class Tab(val route: String, val label: String, val icon: ImageVector)

private val TABS = listOf(
    Tab("home", "Home", Icons.Rounded.Home),
    Tab("videos", "Videos", Icons.Rounded.VideoLibrary),
    Tab("music", "Music", Icons.Rounded.LibraryMusic),
    Tab("folders", "Folders", Icons.Rounded.Folder),
    Tab("playlists", "Playlists", Icons.AutoMirrored.Rounded.QueueMusic),
)

@Composable
fun Gate(vm: MainViewModel) {
    val ctx = LocalContext.current
    val perms = remember {
        if (Build.VERSION.SDK_INT >= 33)
            arrayOf(Manifest.permission.READ_MEDIA_VIDEO, Manifest.permission.READ_MEDIA_AUDIO, Manifest.permission.POST_NOTIFICATIONS)
        else arrayOf(Manifest.permission.READ_EXTERNAL_STORAGE)
    }
    fun granted(p: String) = ContextCompat.checkSelfPermission(ctx, p) == PackageManager.PERMISSION_GRANTED
    fun has(): Boolean =
        if (Build.VERSION.SDK_INT >= 33) granted(Manifest.permission.READ_MEDIA_VIDEO) && granted(Manifest.permission.READ_MEDIA_AUDIO)
        else granted(Manifest.permission.READ_EXTERNAL_STORAGE)

    var ok by remember { mutableStateOf(has()) }
    val launcher = rememberLauncherForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { ok = has() }
    LaunchedEffect(Unit) { if (!ok) launcher.launch(perms) }
    LaunchedEffect(ok) { if (ok) vm.scan() }
    LifecycleEventEffect(Lifecycle.Event.ON_RESUME) {
        ok = has()
        if (ok) { vm.scan(); vm.bumpTick() }
    }

    if (ok) XenoRoot(vm) else {
        Column(
            Modifier.fillMaxSize().background(Neu.bg).padding(32.dp),
            verticalArrangement = Arrangement.Center, horizontalAlignment = Alignment.CenterHorizontally,
        ) {
            Box(Modifier.size(110.dp).neuRaised(CIRCLE, 8.dp), contentAlignment = Alignment.Center) {
                Icon(Icons.Rounded.PlayArrow, null, tint = Neu.accent, modifier = Modifier.size(52.dp))
            }
            Spacer(Modifier.height(28.dp))
            T("XENO Media Player", 26, FontWeight.Bold)
            Spacer(Modifier.height(10.dp))
            T("Allow access to your videos and music so XENO can build your library.", 15, color = Neu.sub, lines = 3, align = TextAlign.Center)
            Spacer(Modifier.height(28.dp))
            NeuCard(Modifier.fillMaxWidth(), 28.dp, 6.dp, onClick = { launcher.launch(perms) }) {
                Box(Modifier.fillMaxWidth().padding(vertical = 16.dp), contentAlignment = Alignment.Center) {
                    T("Allow access", 16, FontWeight.SemiBold, color = Neu.accent)
                }
            }
            TextButton({
                ctx.startActivity(Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS, Uri.parse("package:${ctx.packageName}")))
            }) { Text("Open app settings", color = Neu.sub) }
        }
    }
}

@Composable
fun XenoRoot(vm: MainViewModel) {
    val nav = rememberNavController()
    val music = LocalContext.current.xeno.music
    val np by music.state.collectAsStateWithLifecycle()
    val entry by nav.currentBackStackEntryAsState()
    val route = entry?.destination?.route
    val isTab = TABS.any { it.route == route }
    fun go(r: String) { nav.navigate(r) { launchSingleTop = true } }
    val goFn: (String) -> Unit = { go(it) }
    val backFn: () -> Unit = { nav.popBackStack() }

    Column(Modifier.fillMaxSize().background(Neu.bg).statusBarsPadding()) {
        NavHost(
            nav, "home", Modifier.weight(1f),
            enterTransition = { fadeIn(tween(120)) }, exitTransition = { fadeOut(tween(90)) },
            popEnterTransition = { fadeIn(tween(120)) }, popExitTransition = { fadeOut(tween(90)) },
        ) {
            composable("home") { HomeScreen(vm, goFn) }
            composable("videos") { VideosScreen(vm) }
            composable("music") { MusicScreen(vm) }
            composable("folders") { FoldersScreen(vm, goFn) }
            composable("folder") { FolderDetailScreen(vm, backFn) }
            composable("playlists") { PlaylistsScreen(vm, goFn) }
            composable("playlist") { PlaylistDetailScreen(vm, backFn) }
            composable("player") { PlayerScreen(vm, goFn, backFn) }
            composable("eq") { EqScreen(backFn) }
            composable("settings") { SettingsScreen(vm, backFn) }
            composable("search") { SearchScreen(vm, backFn) }
        }
        if (np.hasItem && route != "player") MiniPlayer(np, music) { go("player") }
        if (isTab) BottomBar(route) { t ->
            nav.navigate(t.route) { popUpTo("home") { saveState = true }; launchSingleTop = true; restoreState = true }
        } else Spacer(Modifier.navigationBarsPadding())
    }
    AddToPlaylistDialog(vm)
}

@Composable
private fun BottomBar(route: String?, onSelect: (Tab) -> Unit) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 14.dp, vertical = 10.dp).navigationBarsPadding(), 26.dp, 5.dp) {
        Row(Modifier.fillMaxWidth().padding(vertical = 8.dp), horizontalArrangement = Arrangement.SpaceEvenly) {
            TABS.forEach { t ->
                val sel = t.route == route
                Column(Modifier.tap(Role_Tab) { onSelect(t) }, horizontalAlignment = Alignment.CenterHorizontally) {
                    Box(Modifier.size(42.dp).then(if (sel) Modifier.neuInset(CIRCLE) else Modifier), contentAlignment = Alignment.Center) {
                        Icon(t.icon, t.label, tint = if (sel) Neu.accent else Neu.sub, modifier = Modifier.size(22.dp))
                    }
                    T(t.label, 10, if (sel) FontWeight.Bold else FontWeight.Medium, if (sel) Neu.accent else Neu.sub)
                }
            }
        }
    }
}

private val Role_Tab = androidx.compose.ui.semantics.Role.Tab

@Composable
private fun MiniPlayer(np: NowPlaying, music: MusicController, onOpen: () -> Unit) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 14.dp, vertical = 6.dp), 22.dp, 4.dp, onOpen) {
        Row(Modifier.padding(10.dp), verticalAlignment = Alignment.CenterVertically) {
            val uri = remember(np.id) { android.content.ContentUris.withAppendedId(android.provider.MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, np.id) }
            Thumbnail(uri, Modifier.size(44.dp), 128, radius = 22.dp)
            Spacer(Modifier.width(12.dp))
            Column(Modifier.weight(1f)) {
                T(np.title, 14, FontWeight.SemiBold)
                T(np.artist, 12, color = Neu.sub)
            }
            NeuIconButton(if (np.isPlaying) Icons.Rounded.Pause else Icons.Rounded.PlayArrow, "Play or pause", { music.toggle() }, size = 40.dp)
            Spacer(Modifier.width(10.dp))
            NeuIconButton(Icons.Rounded.SkipNext, "Next", { music.next() }, size = 40.dp)
        }
    }
}
```

---

## 29. `app/src/main/java/com/jibon/xeno/ui/SearchScreen.kt`

```kotlin
package com.jibon.xeno.ui

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.Search
import androidx.compose.material3.Icon
import androidx.compose.material3.Text
import androidx.compose.material3.TextField
import androidx.compose.material3.TextFieldDefaults
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.focus.FocusRequester
import androidx.compose.ui.focus.focusRequester
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Prefs
import com.jibon.xeno.openVideos
import com.jibon.xeno.xeno

@Composable
fun SearchScreen(vm: MainViewModel, back: () -> Unit) {
    val ctx = LocalContext.current
    val music = ctx.xeno.music
    val q by vm.query.collectAsStateWithLifecycle()
    val res by vm.results.collectAsStateWithLifecycle()
    val np by music.state.collectAsStateWithLifecycle()
    val focus = remember { FocusRequester() }
    LaunchedEffect(Unit) { focus.requestFocus() }
    DisposableEffect(Unit) { onDispose { vm.query.value = "" } }

    Column(Modifier.fillMaxSize()) {
        ScreenHeader("Search", onBack = back)
        Row(
            Modifier.fillMaxWidth().padding(horizontal = 20.dp).neuInset(CIRCLE),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Icon(Icons.Rounded.Search, null, tint = Neu.sub, modifier = Modifier.padding(start = 16.dp))
            TextField(
                q, { vm.query.value = it }, Modifier.weight(1f).focusRequester(focus), singleLine = true,
                placeholder = { Text("Videos, songs, artists, albums") },
                colors = TextFieldDefaults.colors(
                    focusedContainerColor = Color.Transparent, unfocusedContainerColor = Color.Transparent,
                    focusedIndicatorColor = Color.Transparent, unfocusedIndicatorColor = Color.Transparent,
                    cursorColor = Neu.accent,
                ),
            )
        }
        if (q.isBlank()) EmptyState(Icons.Rounded.Search, "Type to search your whole library.")
        else if (res.videos.isEmpty() && res.audios.isEmpty()) EmptyState(Icons.Rounded.Search, "No results for \"$q\".")
        else LazyColumn(contentPadding = PaddingValues(bottom = 20.dp)) {
            if (res.videos.isNotEmpty()) item { SectionTitle("Videos") }
            items(res.videos.size, key = { "v${res.videos[it].id}" }) { i ->
                val v = res.videos[i]
                VideoRow(v, Prefs.progress(v.id)) { ctx.openVideos(res.videos, i) }
            }
            if (res.audios.isNotEmpty()) item { SectionTitle("Music") }
            items(res.audios.size, key = { "a${res.audios[it].id}" }) { i ->
                val a = res.audios[i]
                AudioRow(a, np.id == a.id, { music.playAudio(res.audios, i) }, onTrailing = { vm.addTarget = a.id })
            }
        }
    }
}
```

---

## 30. `app/src/main/java/com/jibon/xeno/ui/SettingsScreen.kt`

```kotlin
package com.jibon.xeno.ui

import android.widget.Toast
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.*
import androidx.compose.material3.Icon
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import coil.imageLoader
import com.jibon.xeno.data.MainViewModel
import com.jibon.xeno.data.Prefs

private val SPEEDS = listOf(0.75f, 1f, 1.25f, 1.5f, 2f)
private val MIN_SEC = listOf(0, 30, 60)

@Composable
fun SettingsScreen(vm: MainViewModel, back: () -> Unit) {
    val ctx = LocalContext.current
    val s by Prefs.settings.collectAsStateWithLifecycle()
    val version = remember { runCatching { ctx.packageManager.getPackageInfo(ctx.packageName, 0).versionName }.getOrNull() ?: "1.0.0" }

    LazyColumn(contentPadding = PaddingValues(bottom = 24.dp)) {
        item { ScreenHeader("Settings", onBack = back) }
        item { SectionTitle("Playback") }
        item { SwitchRow(Icons.Rounded.History, "Resume videos", "Continue from where you stopped", s.resume) { v -> Prefs.update { it.copy(resume = v) } } }
        item {
            ValueRow(Icons.Rounded.Speed, "Default video speed", "Tap to change", "${s.speed}x") {
                Prefs.update { it.copy(speed = SPEEDS[(SPEEDS.indexOf(it.speed).coerceAtLeast(0) + 1) % SPEEDS.size]) }
            }
        }
        item { SwitchRow(Icons.Rounded.LightMode, "Keep screen on", "While a video is playing", s.keepAwake) { v -> Prefs.update { it.copy(keepAwake = v) } } }
        item { SwitchRow(Icons.Rounded.Headphones, "Pause when headphones disconnect", "Music playback", s.pauseOnUnplug) { v -> Prefs.update { it.copy(pauseOnUnplug = v) } } }
        item { SwitchRow(Icons.Rounded.Album, "Rotate album disc", "Turn off to save battery", s.discSpin) { v -> Prefs.update { it.copy(discSpin = v) } } }
        item { SectionTitle("Library") }
        item {
            ValueRow(Icons.Rounded.Timer, "Ignore short audio", "Hides clips shorter than this", if (s.minAudioSec == 0) "Off" else "${s.minAudioSec}s") {
                Prefs.update { it.copy(minAudioSec = MIN_SEC[(MIN_SEC.indexOf(it.minAudioSec).coerceAtLeast(0) + 1) % MIN_SEC.size]) }
                vm.scan(true)
            }
        }
        item { ActionRow(Icons.Rounded.Refresh, "Rescan library", "Read videos and music from storage again") { vm.scan(true); Toast.makeText(ctx, "Scanning…", Toast.LENGTH_SHORT).show() } }
        item {
            ActionRow(Icons.Rounded.DeleteSweep, "Clear thumbnail cache", "Frees memory; thumbnails reload when needed") {
                ctx.imageLoader.memoryCache?.clear(); Toast.makeText(ctx, "Cache cleared", Toast.LENGTH_SHORT).show()
            }
        }
        item {
            ActionRow(Icons.Rounded.RestartAlt, "Clear watch history", "Forget resume positions") {
                Prefs.clearHistory(); vm.bumpTick(); Toast.makeText(ctx, "History cleared", Toast.LENGTH_SHORT).show()
            }
        }
        item { SectionTitle("About") }
        item {
            NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 8.dp), 24.dp, 5.dp) {
                Column(Modifier.fillMaxWidth().padding(24.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                    Box(Modifier.size(72.dp).neuRaised(CIRCLE, 6.dp), contentAlignment = Alignment.Center) {
                        Icon(Icons.Rounded.PlayArrow, null, tint = Neu.accent, modifier = Modifier.size(36.dp))
                    }
                    Spacer(Modifier.height(14.dp))
                    T("XENO Media Player", 20, FontWeight.Bold)
                    T("Version $version", 13, color = Neu.sub)
                    Spacer(Modifier.height(10.dp))
                    T("A fast, offline video and music player.", 14, color = Neu.sub, lines = 2, align = TextAlign.Center)
                    Spacer(Modifier.height(14.dp))
                    T("Made by Jibon", 15, FontWeight.SemiBold, Neu.accent)
                }
            }
        }
    }
}

@Composable
private fun RowShell(icon: ImageVector, title: String, sub: String, onClick: (() -> Unit)?, trailing: @Composable () -> Unit) {
    NeuCard(Modifier.fillMaxWidth().padding(horizontal = 20.dp, vertical = 6.dp), 18.dp, 4.dp, onClick) {
        Row(Modifier.padding(14.dp), verticalAlignment = Alignment.CenterVertically) {
            Box(Modifier.size(42.dp).neuInset(CIRCLE), contentAlignment = Alignment.Center) {
                Icon(icon, null, tint = Neu.accent, modifier = Modifier.size(20.dp))
            }
            Spacer(Modifier.width(14.dp))
            Column(Modifier.weight(1f)) {
                T(title, 15, FontWeight.SemiBold, lines = 2)
                T(sub, 12, color = Neu.sub, lines = 2)
            }
            Spacer(Modifier.width(8.dp))
            trailing()
        }
    }
}

@Composable
private fun SwitchRow(icon: ImageVector, title: String, sub: String, checked: Boolean, onChange: (Boolean) -> Unit) =
    RowShell(icon, title, sub, null) { NeuSwitch(checked, onChange) }

@Composable
private fun ValueRow(icon: ImageVector, title: String, sub: String, value: String, onClick: () -> Unit) =
    RowShell(icon, title, sub, onClick) { T(value, 15, FontWeight.Bold, Neu.accent) }

@Composable
private fun ActionRow(icon: ImageVector, title: String, sub: String, onClick: () -> Unit) =
    RowShell(icon, title, sub, onClick) { Icon(Icons.Rounded.ChevronRight, null, tint = Neu.sub) }
```

---

## 31. `app/src/main/java/com/jibon/xeno/ui/Thumb.kt`

```kotlin
package com.jibon.xeno.ui

import android.content.Context
import android.graphics.drawable.BitmapDrawable
import android.net.Uri
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.MusicNote
import androidx.compose.material3.Icon
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp
import coil.ImageLoader
import coil.compose.AsyncImage
import coil.decode.DataSource
import coil.fetch.DrawableResult
import coil.fetch.FetchResult
import coil.fetch.Fetcher
import coil.request.ImageRequest
import coil.request.Options
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext

/** Request model: thumbnails come from the system MediaStore thumbnail cache (fast, off the main thread). */
data class Thumb(val uri: Uri, val px: Int)

class ThumbFetcher(private val ctx: Context, private val d: Thumb) : Fetcher {
    override suspend fun fetch(): FetchResult? = withContext(Dispatchers.IO) {
        try {
            val bmp = ctx.contentResolver.loadThumbnail(d.uri, android.util.Size(d.px, d.px), null)
            DrawableResult(BitmapDrawable(ctx.resources, bmp), false, DataSource.DISK) as FetchResult
        } catch (e: Exception) {
            null
        }
    }

    class Factory(private val ctx: Context) : Fetcher.Factory<Thumb> {
        override fun create(data: Thumb, options: Options, imageLoader: ImageLoader): Fetcher = ThumbFetcher(ctx, data)
    }
}

@Composable
fun Thumbnail(
    uri: Uri, modifier: Modifier, px: Int = 256,
    icon: ImageVector = Icons.Rounded.MusicNote, radius: Dp = 14.dp,
) {
    val ctx = LocalContext.current
    val req = remember(uri, px) {
        ImageRequest.Builder(ctx).data(Thumb(uri, px)).memoryCacheKey("$uri#$px").size(px).build()
    }
    Box(modifier.neuInset(radius).clip(RoundedCornerShape(radius)), contentAlignment = Alignment.Center) {
        Icon(icon, null, tint = Neu.sub.copy(alpha = 0.45f), modifier = Modifier.size(22.dp))
        AsyncImage(req, null, Modifier.fillMaxSize(), contentScale = ContentScale.Crop)
    }
}
```

---

## 32. `app/src/main/res/drawable/ic_launcher_foreground.xml`

```xml
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="108dp" android:height="108dp"
    android:viewportWidth="108" android:viewportHeight="108">
    <path android:fillColor="#C8613F" android:pathData="M54,54m-27,0a27,27 0,1 1,54 0a27,27 0,1 1,-54 0" />
    <path android:fillColor="#F4EFE8" android:pathData="M46,40 L46,68 L70,54 Z" />
</vector>
```

---

## 33. `app/src/main/res/mipmap-anydpi/ic_launcher.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@color/xeno_bg" />
    <foreground android:drawable="@drawable/ic_launcher_foreground" />
</adaptive-icon>
```

---

## 34. `app/src/main/res/values/themes.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="xeno_bg">#E9E4DC</color>
    <style name="Theme.Xeno" parent="android:Theme.Material.Light.NoActionBar">
        <item name="android:windowBackground">@color/xeno_bg</item>
        <item name="android:statusBarColor">@android:color/transparent</item>
        <item name="android:navigationBarColor">@android:color/transparent</item>
        <item name="android:windowLightStatusBar">true</item>
        <item name="android:windowLightNavigationBar">true</item>
    </style>
    <style name="Theme.Xeno.Video" parent="Theme.Xeno">
        <item name="android:windowBackground">@android:color/black</item>
        <item name="android:windowLightStatusBar">false</item>
        <item name="android:windowLightNavigationBar">false</item>
    </style>
</resources>
```
