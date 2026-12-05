# Mans Island — Implementation Plan

**Status:** Planning only. Phase 0 documentation. No Mans Island code is implemented yet.

Mans Island is an opt-in, system-wide floating now-playing overlay for Echo Music / Mans Music. It is intentionally **not** an AccessibilityService, **not** a second playback service, and **not** a second ExoPlayer or MediaSession.

This document records the approved v1 decisions, hard constraints, and the lifecycle design that Phase 1 and Phase 2 must follow.

---

## 1. Scope

### V1 in scope

- Opt-in floating overlay using `SYSTEM_ALERT_WINDOW` and `TYPE_APPLICATION_OVERLAY`.
- Compact pill with artwork, title, artist, play/pause, and progress.
- Expanded card with artwork, metadata, seek bar, previous, play/pause, and next.
- Drag positioning, edge snapping, persisted position.
- Auto-collapse after inactivity.
- Decorative visualizer only.
- Settings screen with enable/disable, mode selection, position reset, and overlay permission handling.
- Mutual exclusion between Mans Island and Origin Island.

### V1 explicitly out of scope

- AccessibilityService.
- A new playback service, ExoPlayer, or MediaSession.
- Queue editing, crossfade changes, audio focus changes, or audio effect changes.
- Real FFT / `android.media.audiofx.Visualizer`.
- Requesting `RECORD_AUDIO` for the visualizer.
- Shuffle and repeat controls (deferred to a later phase).
- A second overlay shown at the same time as Origin Island.
- Lock-screen metadata display.

---

## 2. Verified playback constraints

These facts come from the current repository and must not be violated:

| Constraint | Evidence |
|---|---|
| `MusicService` owns the single `ExoPlayer` | `app/src/main/kotlin/com/music/echo/playback/MusicService.kt` |
| `MusicService` owns the single `MediaLibrarySession` | `MusicService.kt` |
| `MusicBinder` exposes `service` | `MusicService.kt` |
| `PlayerConnection` is created by `MainActivity` | `MainActivity.kt` |
| `PlayerConnection` is bound in `onStart()` and unbound in `onStop()` | `MainActivity.kt` |
| `LocalPlayerConnection` is Activity-scoped | `MainActivity.kt` |
| `MusicService` runs in the app process | `AndroidManifest.xml` |
| `MusicService.isRunning` is available process-wide | `MusicService.kt` |

Because `PlayerConnection` is unbound when the Activity stops, **the overlay must never depend on it**. The overlay uses its own application-scoped binder connection to the existing `MusicService`.

---

## 3. Architecture

```text
MusicService (single ExoPlayer + single MediaLibrarySession)
        ▲
        │ bind (application context)
        │
MansIslandPlaybackBridge
        │  snapshot + commands
        ▼
MansIslandPlaybackController
        ├─ MansIslandStateReducer
        ├─ position ticker
        ├─ auto-collapse policy
        └─ decorative visualizer source
        │
        ▼
MansIslandOverlayManager
        ├─ WindowManager (TYPE_APPLICATION_OVERLAY)
        ├─ ComposeView + LifecycleOwner + ViewModelStore
        ├─ compact UI
        └─ expanded UI
```

Package boundaries:

```text
com.music.echo.mansisland
com.music.echo.manscore   (pure/shared helpers)
```

`mansisland` must not import `com.music.echo.mansposter.*`. `manscore` must not contain overlay, WindowManager, or playback state.

---

## 4. State model

The v1 state model is intentionally small and deterministic.

```kotlin
enum class MansIslandMode {
  OFF,
  MANS_OVERLAY,
  ORIGIN_SYSTEM,
}

enum class IslandPresentation {
  HIDDEN,
  COMPACT,
  EXPANDED,
}

data class IslandTrack(
  val id: String,
  val title: String,
  val artist: String,
  val album: String?,
  val artworkUri: String?,
  val durationMs: Long,
)

data class IslandPlaybackSnapshot(
  val track: IslandTrack?,
  val isPlaying: Boolean,
  val isBuffering: Boolean,
  val positionMs: Long,
  val durationMs: Long,
  val canSkipNext: Boolean,
  val canSkipPrevious: Boolean,
  val error: String?,
)

data class IslandUiState(
  val presentation: IslandPresentation,
  val snapshot: IslandPlaybackSnapshot,
  val accentArgb: Int,
  val visualizerFrame: IslandVisualizerFrame?,
  val isDragging: Boolean,
  val isSeeking: Boolean,
)
```

Rules:

- `MansIslandMode` defaults to `OFF`.
- `MANS_OVERLAY` and `ORIGIN_SYSTEM` are mutually exclusive.
- If the Origin adapter is unavailable, selecting `ORIGIN_SYSTEM` falls back to `OFF` with a user-visible message.
- State transitions are pure and testable in Phase 1.
- Accent color is stored as ARGB `Int` in the pure layer; Compose converts it to `Color` in the UI layer.

---

## 5. Playback bridge

`MansIslandPlaybackBridge` is a Hilt singleton with application scope.

### Responsibilities

- Bind to the existing `MusicService` with `BIND_AUTO_CREATE`.
- Obtain `MusicBinder.service`.
- Read `service.player`, `service.currentMediaMetadata`, and `service.playerFlow`.
- Add and remove a `Player.Listener`.
- Expose an `IslandPlaybackSnapshot` flow.
- Dispatch play, pause, previous, next, and seek commands.
- Never create a player, service, session, queue, or audio focus request.

### Connection rules

- Connect only when:
  - `MansIslandMode.MANS_OVERLAY` is active, and
  - overlay permission is granted, and
  - `MusicService.isRunning` is true.
- If `bindService` returns false, mark the bridge unavailable and hide the overlay.
- Handle `onServiceConnected`, `onServiceDisconnected`, and `onBindingDied`.
- Guard `unbindService` with an `isBound` flag.
- Do not force-start `MusicService` from the overlay.
- If the service starts after the overlay is enabled, the overlay waits for the next host-start/settings refresh. This is an accepted v1 limitation.

### Commands

V1 commands:

```text
play()
pause()
seekTo(positionMs)
seekToNext()
seekToPrevious()
```

No queue mutation, no crossfade changes, no audio focus changes, no `setMediaItems`, no `clearMediaItems`.

---

## 6. Overlay lifecycle and cleanup

### Application-scoped ownership

`MansIslandOverlayManager` is a Hilt singleton created with `@ApplicationContext` and `@ApplicationScope`. It never stores an Activity reference.

### Compose host

`MansIslandOverlayHost` creates:

- `ComposeView(ContextThemeWrapper(applicationContext, R.style.Theme_echomusic))`
- a small `IslandLifecycleOwner` implementing:
  - `LifecycleOwner`
  - `SavedStateRegistryOwner` (if the transitive `androidx.savedstate` API is available)
  - `ViewModelStoreOwner`

The host sets:

- `ViewTreeLifecycleOwner`
- `ViewTreeSavedStateRegistryOwner`
- `ViewTreeViewModelStoreOwner`

If `SavedStateRegistryOwner` is not directly resolvable at compile time, the overlay must not use `rememberSaveable`; it still sets `LifecycleOwner` and `ViewModelStoreOwner`.

### Show sequence

1. Verify mode is `MANS_OVERLAY`.
2. Verify `Settings.canDrawOverlays(context)`.
3. Verify `MusicService.isRunning`.
4. Create host and window parameters on the main thread.
5. Add the view with `WindowManager.addView`.
6. Move lifecycle to `RESUMED`.
7. Start the position ticker only when visible.

### Hide sequence

1. Remove the view with `WindowManager.removeViewImmediate`.
2. Guard with `isAdded` so hide is idempotent.
3. Call `ComposeView.disposeComposition()`.
4. Move lifecycle to `DESTROYED`.
5. Call `ViewModelStore.clear()`.
6. Stop ticker and decorative visualizer.
7. Null the view/lifecycle references.

### Disable sequence

1. Hide the overlay.
2. Remove the `Player.Listener`.
3. Cancel metadata/ticker jobs.
4. Call `unbindService` if `isBound`.
5. Clear `service` and `player` references.
6. Persist the disabled mode.

### Activity lifecycle

- `onStart` → `overlayManager.onHostStarted()`
- `onStop` → `overlayManager.onHostStopped()` (overlay may remain visible)
- `onDestroy` → `overlayManager.onHostDestroyed(isFinishing)`

Configuration changes must not remove the overlay. Process death removes it automatically.

### Window rules

- Type: `TYPE_APPLICATION_OVERLAY` (API 26+).
- Flags: `FLAG_NOT_FOCUSABLE`, `FLAG_NOT_TOUCH_MODAL`.
- Format: `PixelFormat.TRANSLUCENT`.
- Gravity: `TOP or START`.
- Cutout mode: `LAYOUT_IN_DISPLAY_CUTOUT_MODE_NEVER` on API 28+.
- No `FLAG_SHOW_WHEN_LOCKED`.
- All `WindowManager` operations on the main thread.
- Position clamped inside status bar and navigation bar insets.

---

## 7. Compact and expanded UI

### Compact

- Pill height approximately 56 dp.
- Artwork 40 dp.
- Title and artist with ellipsis.
- Play/pause button.
- Thin progress indicator.
- Tap to expand.
- Drag handle updates window position.

### Expanded

- Card width approximately 360 dp.
- Larger artwork.
- Title, artist, album.
- Seek bar: preview while dragging, seek on release.
- Previous, play/pause, next.
- Collapse button.
- Decorative visualizer.

No shuffle or repeat in v1.

---

## 8. Artwork loading and cache

Shared loader: `com.music.echo.manscore.MansArtworkLoader`.

### Size limits

| Context | Max decode size |
|---|---:|
| Island compact | 256 px |
| Island expanded | 512 px |
| Palette sample | 64 px |

### Cache

- `MansArtworkCache` uses `LruCache<String, Bitmap>` sized in bytes.
- Island cache budget: **6 MB**.
- Cache key includes artwork URI/id, requested size, and hardware policy.
- All Mans loads use `allowHardware(false)` so palette extraction and export are safe.
- Coil memory cache is disabled for Mans loads; the bounded Mans cache is the single source of truth.
- Coil disk cache remains enabled.
- On `onTrimMemory`, evict the cache.
- Do not decode original/full-size artwork.
- Do not recycle bitmaps that are still referenced by Compose or by the cache.

---

## 9. Visualizer

V1 uses a **decorative visualizer only**.

- Deterministic sine/noise bars driven by playback state and time.
- No `android.media.audiofx.Visualizer`.
- No `RECORD_AUDIO` permission request.
- No audio effect creation or modification.
- Animation stops when the overlay is hidden or collapsed if not visible.

Real FFT is deferred to a later phase and requires explicit product approval and an explicit microphone permission flow. It is not part of v1.

---

## 10. Progress, seek, drag, and auto-collapse

### Progress

- Ticker interval: 250 ms while visible.
- Ticker stops when hidden.
- Unknown duration shows an indeterminate state.

### Seek

- While dragging, update the preview only.
- Seek once on release.
- Clamp to `0..duration`.
- Do not seek on every frame.

### Drag

- Drag moves `WindowManager.LayoutParams.x/y`.
- On release, snap to the nearest horizontal edge with a 12 dp margin.
- Persist position in dp.
- Re-clamp after rotation or window-size change.

### Auto-collapse

- Expanded collapses after 6 seconds without interaction.
- Timer resets on tap, drag, or seek.
- Timer pauses while dragging or seeking.

---

## 11. Settings and permission

Settings screen: `settings/mans`.

Options:

- Mode: `OFF`, `Mans Island`, `Origin Island`.
- Overlay permission status and a button to open the system setting.
- Reset position.
- Origin Island status: unavailable in v1, shown as “Not available in this build”.

Permission rules:

- `Settings.canDrawOverlays(context)`.
- Open `ACTION_MANAGE_OVERLAY_PERMISSION` with `package:${context.packageName}`.
- Fall back to the generic overlay settings screen if the OEM does not handle the package URI.
- Never request `RECORD_AUDIO` for the island.
- Never use AccessibilityService.

Origin Island:

- `OriginIslandAdapter` is a no-op in v1.
- `ORIGIN_SYSTEM` cannot be enabled in v1.
- `MANS_OVERLAY` and `ORIGIN_SYSTEM` are mutually exclusive.
- On vivo builds, the default remains `OFF`.

---

## 12. Playback invariants

The following must remain unchanged:

- `applicationId` and `vivoIslandPackage`.
- The single `ExoPlayer` in `MusicService`.
- The single `MediaLibrarySession`.
- Queue contents and ordering.
- Crossfade behavior.
- Audio focus behavior.
- MediaSession callbacks.
- `PlayerConnection` API and lifecycle.
- `SessionArtworkPlayer`.
- Existing notification and widget behavior.

Island commands must use the existing player only. V1 does not edit the queue or change audio focus.

---

## 13. Testing

### Unit tests

- State reducer transitions.
- Mode mutual exclusion.
- Window clamp/snap/rotation math.
- Auto-collapse policy with virtual time.
- Playback controller command mapping with a fake bridge.
- Permission gate.
- Artwork cache eviction and size limits.

### Manual QA

See `docs/MANS_QA.md` for the full matrix. Minimum:

- API 26, 29, 31, 33, 34, 35, 36.
- Pixel, Samsung, Xiaomi, OPPO/Realme, vivo.
- Portrait, landscape, multi-window.
- Permission granted/denied/revoked.
- 100 show/hide cycles without leaks.
- No `RECORD_AUDIO` prompt.

---

## 14. Planned files

Phase 1 and Phase 2 are expected to create files under:

```text
app/src/main/kotlin/com/music/echo/mansisland/
  model/
  logic/
  playback/
  overlay/
  ui/
  settings/
  permission/
  origin/
app/src/main/kotlin/com/music/echo/manscore/
app/src/test/kotlin/com/music/echo/mansisland/
app/src/test/kotlin/com/music/echo/manscore/
```

This list is planning documentation; no files have been created in Phase 0.

---

## 15. Known limitations

- OEM overlay permission pages vary.
- Overlay cannot force-start `MusicService`.
- Cast/LAN remote state is not mirrored in v1.
- Real FFT is not available in v1.
- Overlay accessibility/TalkBack requires manual validation.
- Project package boundaries are enforced by review and CI grep, not by a separate Gradle module. A Gradle module extraction is not feasible while `MusicService` lives in `:app`.
