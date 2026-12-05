# Mans Features — QA Plan

**Status:** Planning only. Phase 0 documentation.

This QA plan covers Mans Island and Mans Poster. It separates automated tests from manual device validation. No test result in this document is a claim that CI or device testing has already been executed.

---

## 1. Test layers

| Layer | Purpose | Runs where |
|---|---|---|
| Pure unit tests | State, geometry, formatting, mapping, dimensions, memory policy | JVM / Gradle |
| Robolectric tests | Permission gate, window manager shadows, limited Android framework behavior | JVM / Gradle |
| Manual device QA | Real overlay permission, OEM behavior, playback, export, sharing | Physical devices |
| CI | Compile, unit tests, artifact build, package-boundary grep | GitHub Actions |

Compose rendering is not approved for Robolectric screenshot testing in v1. Use unit tests plus manual visual checks.

---

## 2. Automated test inventory

### Mans core

| Test | Coverage |
|---|---|
| `MansFormattersTest` | `0:00`, `0:59`, `1:00`, `1:02:03`, large values |
| `MansArtworkCacheTest` | Byte-based eviction, size limit, trim |
| `MansArtworkLoaderTest` | Size cap, cache key, placeholder, null artwork |
| `MansPaletteTest` | Dark, light, monochrome, null artwork, fallback |

### Mans Island

| Test | Coverage |
|---|---|
| `MansIslandStateReducerTest` | Expand, collapse, hide, drag, seek, track change, error |
| `MansIslandWindowMathTest` | Clamp, snap, rotation remap, insets |
| `MansIslandAutoCollapseTest` | Virtual-time collapse, interaction reset, pause while dragging |
| `MansIslandModeTest` | Default `OFF`, mutual exclusion, unavailable Origin mode |
| `MansIslandPlaybackControllerTest` | Command mapping with a fake bridge |
| `MansIslandPermissionsTest` | Permission granted/denied gate |

### Mans Poster

| Test | Coverage |
|---|---|
| `MansPosterDataMapperTest` | Null top song, empty stats, missing artwork, long text |
| `MansPosterDimsTest` | Exact 1080×1350, 1080×1920, 2160×2700, 2160×3840 |
| `MansPosterPaletteTest` | Accent and contrast fallback |
| `MansPosterMemoryGuardTest` | Low-RAM rejection, 2× gate, 1× fallback |
| `MansPosterTextLayoutTest` | Wrap, ellipsis, max lines, CJK, Arabic, emoji |
| `MansPosterExporterTest` | Filename, MIME, compression, URI grant, OOM fallback |

---

## 3. Mans Island manual matrix

### Devices and OS

| Dimension | Values |
|---|---|
| Android API | 26, 29, 31, 33, 34, 35, 36 |
| OEM | Google Pixel, Samsung One UI, Xiaomi HyperOS, OPPO/Realme ColorOS, vivo OriginOS |
| Navigation | Gesture navigation and 3-button navigation |
| Orientation | Portrait, landscape, multi-window |
| Display | 60 Hz and high refresh, tall and short screens |
| Theme | Light and dark system theme |
| Font scale | Default and 200% |

### Permission

- [ ] Permission not granted: enabling the feature opens the correct settings page.
- [ ] Permission granted: overlay can be enabled.
- [ ] Permission revoked while overlay is visible: overlay hides or stops safely.
- [ ] OEM hides or renames the overlay permission: fallback message is understandable.
- [ ] No `RECORD_AUDIO` prompt ever appears because of the island.

### Playback

- [ ] Play and pause from the overlay affect the existing `MusicService` player.
- [ ] Previous and next use the existing player queue.
- [ ] Seeking updates the real player once on release.
- [ ] Overlay reflects playback started from the app.
- [ ] Overlay reflects playback started from the notification.
- [ ] Overlay reflects playback started from a Bluetooth headset.
- [ ] Service stopped: overlay hides or becomes unavailable without stale controls.
- [ ] Cast is active: overlay is hidden or read-only, as documented.
- [ ] LAN remote is active: limitation is documented and no crash occurs.

### Layout and interaction

- [ ] Compact shows artwork, title, artist, play/pause, and progress.
- [ ] Tap expands; collapse control returns to compact.
- [ ] Drag moves the overlay smoothly.
- [ ] Release snaps to the nearest horizontal edge.
- [ ] Position survives app restart.
- [ ] Position is re-clamped after rotation.
- [ ] Auto-collapse after inactivity works and resets on interaction.
- [ ] Auto-collapse does not run while dragging or seeking.
- [ ] Long title and artist use ellipsis.
- [ ] Missing artwork shows a clean placeholder.
- [ ] Overlay does not appear on the lock screen.
- [ ] Overlay does not block system gestures unnecessarily.

### Lifecycle and leaks

- [ ] Rotate the Activity while the overlay is visible.
- [ ] Send the app to background for 30 minutes.
- [ ] Return to the app and use the overlay.
- [ ] Toggle the overlay 100 times without `WindowLeaked` or visible slowdown.
- [ ] Disable the feature: view removed, composition disposed, listener removed, service unbound, ticker stopped.
- [ ] Force stop the app: no orphan overlay remains.
- [ ] No `RECORD_AUDIO`, AccessibilityService, or second MediaSession appears in system settings.

---

## 4. Mans Poster manual matrix

### Output size

| Format | 1× | 2× |
|---|---|---|
| Bento 4:5 | 1080 × 1350 | 2160 × 2700 |
| Editorial 9:16 | 1080 × 1920 | 2160 × 3840 |

- [ ] 1× output matches exactly.
- [ ] 2× is offered only when allowed by the memory guard.
- [ ] 2× failure falls back to 1× once.
- [ ] No poster path uses Wrapped 3× dimensions.

### Data

- [ ] Normal recap with top song, top artist, top album, and stats.
- [ ] Top song is null.
- [ ] Stats lists are empty.
- [ ] Zero listening minutes.
- [ ] Very long song title.
- [ ] Very long artist name.
- [ ] Unicode, CJK, Arabic, and emoji text.
- [ ] Missing dominant vibe.
- [ ] Data from this year, last year, and all time.

### Artwork and palette

- [ ] Remote artwork loads.
- [ ] Local album art loads on API 29+.
- [ ] API 26–28 local artwork falls back cleanly.
- [ ] Missing artwork uses theme fallback.
- [ ] Corrupt artwork does not crash.
- [ ] Dark cover, light cover, and monochrome cover all produce readable text.
- [ ] Palette contrast is acceptable in both layouts.

### Export and sharing

- [ ] Save to gallery on API 29+ lands in `Pictures/Echo Music`.
- [ ] API 26–28 share uses a cache file and `FileProvider`.
- [ ] Share to Files works.
- [ ] Share to WhatsApp works.
- [ ] Share to Telegram works.
- [ ] Instagram Story flow works for 9:16.
- [ ] Missing target app falls back to the share sheet.
- [ ] Storage full shows a controlled error.
- [ ] Repeated exports do not leak memory or leave partial files.
- [ ] Rotate during export does not crash.
- [ ] Background the app during export does not crash.
- [ ] Process death during export leaves no corrupt gallery entry.

### Memory

- [ ] 1× export completes on a low-RAM device.
- [ ] Peak memory stays within the approved budget.
- [ ] 2× export is refused when memory is insufficient.
- [ ] Forced `OutOfMemoryError` test path falls back and reports a message.
- [ ] Artwork cache obeys its byte limit.

---

## 5. Package boundary checks

These checks are planned for CI and must also be reviewed manually:

```bash
grep -R "mansisland" app/src/main/kotlin/com/music/echo/mansposter
grep -R "mansposter" app/src/main/kotlin/com/music/echo/mansisland
grep -R "WindowManager\|SYSTEM_ALERT_WINDOW" app/src/main/kotlin/com/music/echo/mansposter
grep -R "CardDims\|CARD_WIDTH_PX\|CARD_HEIGHT_PX" app/src/main/kotlin/com/music/echo/mansposter
```

Expected result: no matches.

Also verify:

- [ ] No new Gradle dependency.
- [ ] No `applicationId` change.
- [ ] No new player, service, or MediaSession.
- [ ] No `RECORD_AUDIO` permission for v1.
- [ ] No AccessibilityService.
- [ ] No MP4, Apple emoji, runtime font download, or Auvalys/ZNX branding.

---

## 6. Performance budgets

| Metric | Target |
|---|---|
| Overlay first show after permission | Under 100 ms |
| Overlay hide | Under 50 ms |
| Progress ticker | 250 ms while visible |
| Idle overlay | No ticker and no listener leak |
| Poster preview | Smooth scrolling; no repeated artwork decode |
| 1× export on mid-range device | Under 3 seconds |
| 1× peak memory | Under 150 MB |
| 2× peak memory | Under 300 MB, otherwise refused |

These are targets for implementation QA, not verified current measurements.

---

## 7. CI validation

The existing `android-build.yml` is expected to run unit tests and build an APK. Mans-specific CI additions are planned for later phases.

Planned command:

```bash
./gradlew :app:testUniversalGmsDebugUnitTest \
  --tests "com.music.echo.mansisland.*" \
  --tests "com.music.echo.mansposter.*" \
  --tests "com.music.echo.manscore.*"
```

Do not claim CI success until GitHub Actions has actually completed a run for the relevant branch and commit.

---

## 8. Release checklist

- [ ] All automated tests pass in CI.
- [ ] Manual matrix completed on the minimum supported API.
- [ ] At least one non-Pixel OEM validated for overlay behavior.
- [ ] At least one low-RAM device validated for poster export.
- [ ] No package-boundary violations.
- [ ] No new dependency.
- [ ] No playback invariant broken.
- [ ] Documentation updated for any known limitation.
