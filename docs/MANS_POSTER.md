# Mans Poster — Implementation Plan

**Status:** Planning only. Phase 0 documentation. No Mans Poster code is implemented yet.

Mans Poster is a local, offline Liquid Glass recap poster generator for Echo Music / Mans Music. It turns existing Wrapped statistics into shareable PNG posters.

It is intentionally independent from Mans Island. Mans Poster must not import, reference, or depend on the Mans Island overlay, `WindowManager`, or `SYSTEM_ALERT_WINDOW`.

---

## 1. Scope

### V1 in scope

- Two fixed poster formats:
  - Bento: **1080 × 1350** (4:5).
  - Editorial: **1080 × 1920** (9:16).
- Preview and PNG export.
- Cover artwork, palette accent, and Liquid Glass panels.
- Data from the existing Wrapped statistics pipeline.
- Save to gallery on Android 10+.
- Share via `FileProvider` on all supported versions.
- Optional 2× export only when the memory guard allows it.
- Existing local fonts only.

### V1 explicitly out of scope

- MP4 or animated video export.
- Apple emoji sprites or platform-specific emoji artwork.
- Runtime font download.
- Auvalys, ZNX, or any third-party poster branding.
- A new database, new DAO, or database writes.
- Changes to playback, MediaSession, ExoPlayer, queue, crossfade, or audio focus.
- Any dependency on Mans Island.
- Reusing Wrapped's 3× `CardDims` export pipeline.

---

## 2. Reused foundation

| Existing component | Reuse rule |
|---|---|
| `WrappedData` | Read-only source of recap fields. |
| `EchoWrappedViewModel` | Used as-is. Do not modify its API or behavior. |
| `WrappedPosterTheme` | Reused theme definitions, mapped into poster tokens. |
| `WrappedShareHelper` | Extended only with poster-safe save/share helpers; existing behavior preserved. |
| Coil 3 | Artwork loading with bounded size and `allowHardware(false)`. |
| Palette 1.0.0 | Accent extraction from a small artwork sample. |
| `LocalAlbumArtFetcher` | Local album art where available; placeholder fallback otherwise. |

`EchoWrappedViewModel` already exposes `uiState`, `selectedRange`, `setTimeRange()`, and `loadWrappedData()`. Mans Poster must consume that public API directly instead of adding a parallel recap loader. No refactor of `EchoWrappedViewModel` is planned for v1.

---

## 3. Data model

The poster layer maps verified `WrappedData` fields into its own render model. It must not invent statistics.

```kotlin
data class MansPosterTrack(
  val title: String,
  val artist: String,
  val artworkUri: String?,
  val playCount: Long?,
  val durationMs: Long?,
)

data class MansPosterData(
  val periodLabel: String,
  val totalMinutes: Long,
  val uniqueSongs: Int,
  val uniqueArtists: Int,
  val uniqueAlbums: Int,
  val topSong: MansPosterTrack?,
  val topSongs: List<MansPosterTrack>,
  val topArtist: String?,
  val topArtists: List<String>,
  val topAlbum: String?,
  val topAlbums: List<String>,
  val dominantVibe: String?,
)
```

Rules:

- Missing or null fields are omitted from the poster, not replaced with fabricated values.
- `WrappedData` does not currently provide total play count, listening streak, genre, or user name. These fields must not appear unless they become verified data later.
- Stats lists are matched defensively if a list is empty or shorter than expected.
- Long titles and artist names are truncated with ellipsis or wrapped within the layout's constraints.

---

## 4. Fixed-density rendering

The existing Wrapped export scales design pixels by 3×. Mans Poster must not do that.

```kotlin
object MansPosterDims {
  const val DESIGN_WIDTH = 1080f
  const val DESIGN_HEIGHT_4X5 = 1350f
  const val DESIGN_HEIGHT_9X16 = 1920f
}
```

Export density is fixed:

| Density | 4:5 output | 9:16 output |
|---:|---|---|
| 1× | 1080 × 1350 | 1080 × 1920 |
| 2× | 2160 × 2700 | 2160 × 3840 |

Rules:

- `LocalDensity` font scale is ignored for export.
- The export layer must be measured and laid out at the exact output pixel size.
- `CardDims`, `CARD_WIDTH_PX`, and `CARD_HEIGHT_PX` must not be used inside `mansposter`.
- A test must assert exact bitmap dimensions.
- 2× is never the default.

---

## 5. Memory policy

### Artwork

- Poster artwork maximum decode size: **1024 px**.
- Palette sample maximum size: **64 px**.
- All Mans artwork loads use `allowHardware(false)`.
- Poster artwork cache budget: **12 MB**, bounded by bytes.
- Cache key includes artwork identifier, requested size, and hardware policy.
- Do not decode full-resolution source images.
- Do not keep duplicate hardware and software bitmaps for the same artwork.

### Export

- Only one export may be in flight at a time.
- 1× is the default.
- 2× is allowed only when all of the following are true:
  - the device is not `isLowRamDevice`;
  - available heap has enough headroom for the target bitmap plus a safety margin;
  - the target pixel count is within the approved limit.
- If 2× export fails with `OutOfMemoryError`, retry once at 1× and show a clear message.
- If 1× also fails, fail gracefully without crashing the app.
- Avoid unnecessary `Bitmap.copy()` calls.
- Compress on `Dispatchers.IO`.
- Recycle only bitmaps owned by the export path and no longer referenced by the UI or cache.

`MansPosterMemoryGuard` owns the decision and must be unit tested.

---

## 6. Layouts

### Bento — 1080 × 1350

- Header with period label and Echo Music branding.
- Large cover artwork with Liquid Glass treatment.
- Top song block.
- Stat tiles for minutes, songs, artists, and albums.
- Supporting list for top artists or top albums.
- Footer with subtle Echo Music branding.

### Editorial — 1080 × 1920

- Full-height composition.
- Large cover hero.
- Dominant period summary.
- Top song and top artist sections.
- Ranked list of top tracks.
- Footer with Echo Music branding.

Both layouts use:

- Shared tokens for spacing, radius, typography, and color.
- A shared Liquid Glass panel component.
- Existing local fonts only.
- Text measurement that supports wrapping, max lines, and ellipsis.
- Graceful fallback when artwork or palette data is unavailable.

---

## 7. Palette

- Extract accent colors from a small artwork sample.
- Prefer colors with usable saturation and luminance.
- Compute contrast against poster background and choose an accessible ink color.
- Fall back to the selected `WrappedPosterTheme` when artwork is null, unreadable, or produces low-quality colors.
- Cache accent results by artwork identifier plus theme.

---

## 8. Export and sharing

### Android 10+ (API 29+)

- Save PNG to `Pictures/Echo Music` through MediaStore.
- PNG, quality 100, `ARGB_8888`.
- Unique, filesystem-safe filename.

### Android 8–9 (API 26–28)

- No new storage permission is planned.
- Share through a cache file exposed by `FileProvider`.
- Gallery save is not part of v1 on these versions unless a later approved change adds it.

### Share

- Standard share sheet.
- Optional Instagram Story intent for 9:16.
- Catch `ActivityNotFoundException` and fall back to the share sheet.
- Grant read URI permission to the receiving app.

### FileProvider

- Authority must always be derived from `context.packageName`.
- Never hardcode the application ID.
- Reuse the existing provider configuration. New paths are not required for v1 if sharing uses `cacheDir`.

---

## 9. Independence rules

Hard rules:

1. `com.music.echo.mansposter` must not import `com.music.echo.mansisland`.
2. `com.music.echo.mansposter` must not import `android.view.WindowManager` or reference `SYSTEM_ALERT_WINDOW`.
3. `com.music.echo.mansisland` must not import `com.music.echo.mansposter`.
4. Shared helpers live only in `com.music.echo.manscore` and must stay free of UI overlay and playback state.
5. Mans Poster must not start, bind, or control playback.
6. Opening the poster must not require the floating island to be enabled.

CI is expected to add a grep-based boundary check. Review must also enforce these rules.

---

## 10. Playback invariants

Mans Poster does not change:

- `applicationId` or `vivoIslandPackage`.
- `MusicService`, `PlayerConnection`, ExoPlayer, or MediaSession.
- Queue, crossfade, audio focus, or audio effects.
- Existing Wrapped screens or their behavior.

If the poster is opened from Wrapped, the existing Wrapped auto-play/pause behavior is accepted and documented, not modified in Phase 4.

---

## 11. Planned files

Phase 3 and Phase 4 are expected to create:

```text
app/src/main/kotlin/com/music/echo/mansposter/
  model/
  data/
  render/
  export/
  ui/
app/src/main/kotlin/com/music/echo/manscore/
  MansArtworkLoader.kt
  MansArtworkSpec.kt
  MansArtworkCache.kt
  MansPalette.kt
app/src/test/kotlin/com/music/echo/mansposter/
app/src/test/kotlin/com/music/echo/manscore/
```

No poster files have been created in Phase 0.

---

## 12. Verification targets

- Exact 1× output: 1080 × 1350 and 1080 × 1920.
- 2× output only when the memory guard allows it.
- No use of Wrapped 3× dimensions.
- No island imports.
- No new Gradle dependency.
- No MP4, Apple emoji, runtime font download, or third-party branding.
- Save and share work on the supported API range.
- OOM is handled without a crash.

See `docs/MANS_QA.md` for the full manual matrix.
