# Island Media Controls: local changes

These are my changes to the Windhawk mod **Island Media Controls**. They are based on upstream **v1.0.50** by usho (MIT):
<https://github.com/ramensoftware/windhawk-mods/blob/main/mods/island-media-controls.wh.cpp>

Use this document to carry the changes over to a newer upstream version.

| File | What it is |
|---|---|
| `island-media-controls.wh.cpp` | The full modified mod (paste into Windhawk → Modify) |
| `island-media-controls.patch` | Unified diff against upstream v1.0.50 |
| `island-media-controls-CHANGES.md` | This document |

---

## 1. How to migrate

1. **Try the patch first.** Save the new upstream file as `island-media-controls.wh.cpp` and run:
   ```bash
   patch --dry-run -p0 island-media-controls.wh.cpp < island-media-controls.patch
   ```
   - If it applies cleanly, run it again without `--dry-run`.
   - The patch uses LF line endings. If the upstream file has CRLF, run `sed -i 's/\r$//' island-media-controls.wh.cpp` first.
   - `patch` tolerates line shifts. It only fails where upstream rewrote the surrounding code.
2. **Fix the failed parts by hand.** For each `*.rej` hunk, find the feature in section 4 below. Each feature lists the upstream functions it touches and the new code it adds.
   - **Self-contained blocks:** most new code sits in its own blocks (`namespace lyrics`, `namespace spectrum`, the scrolling-text helpers, player-lyrics, audio-bar and album-fill sections). Those blocks can be copied over whole.
   - **Hook points:** only the small changes inside existing upstream functions usually need redoing.
3. **Keep the mod ID** (`island-media-controls-fork`), so your settings and stored values carry over.
4. **Compile in Windhawk** and work through the checklist in section 7.
5. **Don't accept upstream updates** for the modified mod in Windhawk afterwards. An update replaces the whole file.

**Upstream version text.** The lyrics User-Agent uses `WH_MOD_VERSION`, so it follows the version in the header automatically. It needs no change.

---

## 2. Settings added

| Setting key | Default | Meaning |
|---|---|---|
| `Main.Position` → new option `taskbar_after_start` | fork default | "Taskbar - after Start button overlay" |
| `Main.Monitor` | `0` | 0 = primary; 1..16 = Nth monitor in `EnumDisplayMonitors` order |
| `Main.ReserveStartSpace` | `true` | Keep taskbar room for the island (only with `taskbar_after_start`) |
| `Main.ScrollType` | `loop` | `loop` = continuous loop, `ping_pong` = upstream's back and forth (only with `Main.ScrollLongTitles`) |
| `Main.PlayerBlurMethod` | `windows_blur` | `windows_blur` = live blur drawn by Windows (default, section 4.14); switch back to `screen_capture` for Liquid Glass edge distortion or custom blur strength |
| `Advanced.IslandCornerRadius` | `8` | 0 = automatic pill; 1–28 px custom radius |
| `AlbumColors.IslandTint` | `80` | Album-colour island background strength in % (0 = off) |
| `AlbumColors.ProgressFill` | `true` | Fill the island left→right with track progress |
| `Lyrics.ShowInIsland` | `true` | Current lyric line replaces the artist line |
| `Lyrics.ShowInPlayer` | `true` | Lyrics button and full lyrics in the expanded player (Fullsize only) |
| `Lyrics.CacheSize` | `500` | Songs kept in the disk cache (0 = memory only) |
| `Lyrics.OffsetMs` | `0` | Lyric timing offset, −3000..3000 ms |
| `Spectrum.ShowInIsland` | `true` | Classic audio bars in the island |
| `Spectrum.BarCount` | `6` | 3–10 bars |

New YAML groups: `AlbumColors` ("Album colors and progress"), `Lyrics`, `Spectrum` ("Audio bars").

**`Settings` struct fields:**
- `monitor`, `reserveStartSpace`, `islandCornerRadius`
- `scrollLoop`
- `playerWindowsBlur`
- `albumTintStrength`, `progressFill`
- `lyricsInIsland`, `lyricsInPlayer`, `lyricsCacheSize`, `lyricsOffsetMs`
- `spectrumInIsland`, `spectrumBarCount`

All are read in `ReadSettings`. It also sets `g_targetMonitor`.

### 2.1 Fork identity and changed upstream defaults

The mod is published locally as a separate fork, so it installs next to (not over) the official mod and upstream updates never overwrite it.

- **Header:** `@id island-media-controls-fork`, `@name Island Media Controls (Fork)`. Everything else in the header is upstream's, plus `-lwinhttp`. `WH_MOD_ID` follows the id, so the fork's window message and storage folder don't clash with the official mod.
- **Readme:** starts with `# Island Media Controls (Fork)`, a note that this is an unofficial fork of usho's mod, the list of added features and a `---` rule. Upstream's readme follows (its own `# Island Media Controls` heading line is dropped, and "Scroll long titles" reads "Scroll long text").
- **Upstream settings whose default the fork changes:**

| Setting key | Upstream default | Fork default |
|---|---|---|
| `Main.Position` | `tray_left` | `taskbar_after_start` |
| `Main.PopupBackdropCoverEffect` | `dark_only` | `on` |
| `Main.ScrollLongTitles` (renamed "Scroll long text") | `false` | `true` |
| `Main.CompactBlur`, `CompactBorderlessBlur`, `CompactMicaBlur`, `CompactLiquidBlur` | `true` | `false` |
| `Behavior.HideWhenNoMedia` | `false` | `true` |
| `Behavior.PopupExpansionAlignment` | `auto` | `center` |

All other upstream defaults are unchanged. Because the id is new, settings from the official mod don't carry over; the fork starts from these defaults.

---

## 3. Shared infrastructure

- **Compiler options:** `-lwinhttp` is appended to `// @compilerOptions`.
- **Includes:** `<winhttp.h>`, `<mmdeviceapi.h>`, `<audioclient.h>`, `<winrt/Windows.UI.Xaml.Documents.h>`.
- **`MediaState::album`:** a new field, filled from `props.AlbumTitle()` next to where upstream sets the title and artist. It's used for LRCLIB lookups.
- **Extras timer:** `kLyricsTimerId` (0x494D4C59), every 120 ms.
  - **Set:** in `StartTaskbarLayoutMonitor` when any of lyrics (island or player), audio bars, album tint or progress fill is on.
  - **Killed:** in `StopTaskbarLayoutMonitor`.
  - **Callback:** `OnLyricsTimer` calls `UpdateCompactLyricLine`, `UpdatePopupLyricsIdle`, `UpdateSpectrumIdle` and `UpdateAlbumFill`, each when its setting is on.
- **Worker threads:**
  - **Start:** `lyrics::StartThread()` and `spectrum::StartThread()` in `Wh_ModAfterInit`.
  - **Stop:** `lyrics::StopThread()` and `spectrum::StopThread()` in `Wh_ModUninit`, after `StopMediaThread()`.
- **Globals must be `[[clang::no_destroy]]`:** Explorer can exit (for example at shutdown) without Windhawk calling `Wh_ModUninit`, and static destructors then run. A still-joinable `std::thread` calls `std::terminate`, and destroying a mutex or condition variable a worker is using is undefined, so Explorer crashes on exit and Windhawk reports instability. Upstream already follows this rule. Every new global with a destructor carries the attribute:
  - `lyrics::` `g_mutex`, `g_data`, `g_thread`, `g_wakeMutex`, `g_wakeCv`, and the cache's `g_dir`;
  - `spectrum::` `g_mutex`, `g_ring`, `g_thread`, `g_wakeMutex`, `g_wakeCv`;
  - `g_popupLyricsKey`, `g_popupLyricsLines`, `g_popupLyricsLineOpacity`, `g_popupLyricsWordVisuals`, `g_popupLyricsCenters`;
  - `g_popupLyricsHostTapped`, `g_popupLyricsHostMoved`, `g_popupLyricsHostExited`;
  - `g_compactLyricWords`, `g_compactLyricWordVisuals`;
  - `g_spectrumShown`, `g_spectrumHeights`, `g_spectrumOpacity`, `g_spectrumTrackKey`;
  - all new XAML element globals.
- **`g_accentOverride`:** a `std::optional<Color>` declared next to `g_popupAccentColor`. While it's set, `PopupAccentColor()` returns it. That lets other UI reuse the progress bar's colour functions (`PopupProgressCleanStartColor`, `PopupProgressVividColor`) for a specific album accent.
- **Stored values:**
  - `Wh_SetIntValue(L"PopupLyricsViewOn")`: whether the player lyrics view is open.
  - Mod storage folder `…\lyrics\*.lrc`: the disk cache.
- **Teardown:** both island teardown paths in `RemoveIslandGridImpl` reset `g_compactArtistScroll` next to upstream's `g_compactScroll`, and call:
  - `ReleaseStartClusterReservation`
  - `ResetSpectrumUi`
  - `ResetCompactLyricWordState`
  - `ResetAlbumFill`

  Both popup teardown paths (`ResetPopupXamlElementState`, `DestroyExpandedPopup`) call `ResetPopupLyricsState`.

---

## 4. Features, and where they touch upstream code

### 4.1 Placement "Taskbar - after Start button overlay"
**What:** puts the island right after the Start button group, the one that the "Start button always on the left" mod (taskbar-start-button-position) pins to the left. It follows Start, plus Search / Task View / Widgets when they sit next to it.

**New code:**
- `IsStartClusterButton`: matches `ExperienceToggleButton`, `AugmentedEntryPointButton`, `SearchBoxButton`, and `TaskbarExtensionElement` holding Search or ComposerEntry.
- `FindStartClusterTrailingEdge(vertical, edge)`: walks from Start through adjacent system buttons, within 6 px, using `ActualOffset` and the inner element bounds.
- Globals `g_startClusterRepeater` and `g_startClusterRepeaterParent`.

**Upstream hooks:**
- **`UpdateIslandPlacement`:** a new branch, `else if (position == taskbar_after_start && FindStartClusterTrailingEdge(...))`. If Start isn't found, it falls back to the left placement.
- **`PopupShouldExpandRight` and `DynamicTransportExpandsRight`:** both treat `taskbar_after_start` like `taskbar_left_edge`.

### 4.2 Monitor selection
**What:** `Main.Monitor` picks which taskbar hosts the island.

**New code:**
- `FindPrimaryTaskbarWnd`.
- `GetMonitorByIndex`: `EnumDisplayMonitors`, numbered from 1.
- `std::atomic<int> g_targetMonitor`.

**Upstream hooks:**
- **`FindCurrentProcessTaskbarWnd`:** returns the `Shell_SecondaryTrayWnd` on the chosen monitor, on the same thread. Otherwise it returns the primary taskbar.
- **`GetTaskbarXamlRoot`:** handles the secondary class. It uses its `WorkerW` child and `CSecondaryTaskBand` symbols.
- **`HookTaskbarSymbols`:** adds *optional* hooks for `CSecondaryTaskBand::GetTaskbarHost` and the `CSecondaryTaskBand` `ITaskListWndSite` vftable. They're optional so that a symbol mismatch doesn't break loading.
- **`InjectIslandGrid`:** re-resolves the target every time.
- **`OnTaskbarLayoutTimer`:** every 5 ticks (~3 s), moves the island to the target taskbar if it showed up later.

**Note:** secondary taskbars have no tray, so the "Tray - …" placements land at the far edge there.

### 4.3 Reserve taskbar space (`Main.ReserveStartSpace`)
**What:** on a crowded taskbar, app icons shrink or overflow instead of going behind the island.

**How:** when the first app icon would reach the island's end (`firstApp < islandEnd + 2`):
- it adds a leading `Margin` to `TaskbarFrameRepeater`, sized to the island width plus 4 plus the left and right margins;
- it shifts the Start-cluster buttons back with a `TranslateTransform` `RenderTransform`, so they don't move on screen.

It releases the space with hysteresis, `firstApp - (packed ? applied : applied*0.5) > islandEnd + 8`, throttled to 1.5 s.

**Code:**
- `StartReserveShift`, `IsNeutralRenderTransform`, `ReleaseStartReserveShifts`, `ReleaseStartClusterReservation`, `SetStartReserve`.
- The check runs inside `FindStartClusterTrailingEdge`.
- Recycled items parked off-screen (offset < −1000) are ignored.

**Do not** reserve space by changing a button's own margin or width. The taskbar layout sizes buttons itself, and the Start mod already uses those margins. Logs proved neither works.

### 4.4 Island corner radius
In the layout function (the one that sets `g_layout.compactWidth`):

```cpp
g_layout.cornerRadius = g_settings.islandCornerRadius > 0
    ? std::min(double(g_settings.islandCornerRadius), compactHeight * 0.5)
    : Clamp(compactHeight * 0.50, 12.0, 23.0);   // upstream default
```

### 4.5 Synced lyrics in the island (LRCLIB)
**What:** the artist line shows the current lyric while playing, with ♪ for instrumental gaps. Before the first line, and for songs without synced lyrics, it shows the artist.

**`namespace lyrics`** (adapted from *Dynamic Island for Windows*, MIT; credited in the source) contains:
- **Data and threading:** `Word`, `Line` and `Data`; `g_mutex`, `g_data` and `g_revision`; a worker thread with a condition variable; `g_activeRequest`, so `StopThread` can cancel an HTTP request in flight.
- **HTTP:** `HttpGet` on `lrclib.net` over HTTPS. Timeouts are 5/5/6/8 s. The User-Agent is `IslandMediaControls-Windhawk/<version>`.
- **Parsing:** `UrlEncode`/`Enc`, `JsonUnescape`, `JsonString`, `JsonNumber`, `SplitArray`, and a hand-written `ParseTimestamp` (not `swscanf`). `ParseLrc` handles several timestamps on one line and inline Enhanced LRC `<mm:ss.xx>` word timestamps; `ParseLyricsfile` parses LRCLIB's YAML v1.0 `lyricsfile` word-sync payload with zero external dependencies. `FinalizeWordTimings` fills missing `end_ms` bounds and drops single-word arrays back to line-only mode.
- **Matching helpers:**
  - `CleanTitle` drops "(feat. …)", "- Remastered", " | Channel" and similar.
  - `PrimaryArtist` turns "A, B", "A feat. B" or "A - Topic" into "A".
  - `NormalizeMatch` and `TextMatch` compare names.
- **`Consider`** scores the candidates:
  - title must match;
  - length within 10 s;
  - an artist mismatch is only accepted when the length is within **1 s** (likely a cover otherwise). Upstream Dynamic Island used 3 s;
  - word-synced candidates get a `+8` tie-breaker bonus.
- **`Fetch`** tries these in order:
  1. `/api/get` with title, artist, album and duration.
  2. `/api/get` with the cleaned title and artist.
  3. `/api/search?q=`.
  4. `/api/search?track_name=`.
- **Worker loop:** `Publish` hands results to the UI, and `ThreadProc` runs the lookups. Network failures are retried after 15 s, doubling up to 240 s.
- **UI helpers:** `CurrentLineInfo(...)` and `CurrentLine(out, &fraction)`. The fraction drives panning of long lines (character-progress weighted for word-synced lines, or 15%→85% line-time fraction otherwise).

**Island UI code**, after the namespace:
- `WordHighlightProgress` (smoothstep Apple Music-style illumination), `CompactSecondLine`, `ApplyCompactArtistText`, `PaintCompactLyricWords`, `UpdateCompactLyricLine`, and `ResetCompactLyricWordState`. Word-synced lines render per-word `Documents::Run` elements with a 60 fps `CompositionTarget::Rendering` loop while playing and compact. A lyric change slides in like a track change.

**Upstream hook:** `UpdatePlayerContents` uses `CompactSecondLine(...)` for the compact artist line.

### 4.6 Island text fixes
1. **Cover no longer flashes on lyric changes:**
   - global `g_compactArtTransitionActive`, set from `animateArt` in `StartCompactTrackTransition`;
   - `OnCompactTextRendering` only touches the art's opacity, and `SyncCircularSideArtworkVisuals`, while that flag is set.
2. **Scrolling long text:** since v1.0.50 this extends upstream's `TitleScroller`. The fork's old marquee code (`CompactMarquee`, `StepCompactMarquee`, the StackPanel viewports and so on) is gone.
   - **`Main.ScrollType` = `loop`:** the text, a gap of 3 em and a second copy of the text move at 30 DIP/s without a pause between loops. When paused, the text glides back to the start, or on to the copy if past halfway, and rendering stops.
   - **`Main.ScrollType` = `ping_pong`:** upstream's behaviour, unchanged.
   - **Where it applies:** the island's title and artist, and the expanded player's title. Upstream only scrolls the titles.
   - **Lyric lines:** pan across once as they're sung, with either type.
   - **`Main.ScrollLongTitles` off:** nothing scrolls, lyric lines included. Long text ends in "…".
   - **Added to `TitleScroller`:** `copy`, `cycle`, `position`, `lastFrame`, `followsLyrics`, `TickLoop`, `StartFrames` and `Resume`. `Tick` hands over to `TickLoop` for the loop and for lyric lines. `Restart` sizes the copy. `Wrap` creates it.
   - **New scroller:** `g_compactArtistScroll`, created in `BuildIslandGrid`.
   - **Helpers after `namespace spectrum`:** `ScrollingTextPlaying`, `ScrollingTextVisible`, `CompactLyricScrollFraction` and `ResumeScrollingText`. `OnTaskbarLayoutTimer` calls the last one.
   - **`GetElementScreenRect`:** uses the fixed row for the artist line too, not only the title.
   - **`UpdatePlayerContents` and `UpdateCompactLyricLine`:** set the artist text only when it changed, then call `Restart()`.

### 4.7 Full lyrics in the expanded player (`Lyrics.ShowInPlayer`)
**What:**
- A lyrics button (glyph `\uE8BD`, 32×32) sits at the right end of the controls row. Only this button toggles lyrics. Clicking the cover when lyrics are hidden is upstream's "Control the source app from artwork" (`Behavior.ArtworkWindowControl`). While lyrics are showing, hovering over a lyric line underlines it and clicking jumps directly to that line's timestamp instead of opening the player.
- The cover crossfades to a darkened, blurred copy of itself, keeping its rounded corners.
- The lines are listed with the current one bright (with Apple Music-style word-by-word highlight via `Documents::Run` when word-sync data is available), kept at 42% of the height, and the rest dimmed.
- The mouse wheel scrolls; it returns to the current line after 3 s.
- The open/closed choice is remembered in `PopupLyricsViewOn`.
- Fullsize only.

**Upstream hooks:**
- **`InitializePopupXamlHost`:**
  - inside `artHost`, after `art`: adds `lyricsCover` (Image) and `lyricsHost` (Canvas, with a `ScaleTransform`, holding a `StackPanel` of TextBlocks with a `TranslateTransform`);
  - after `controlsPanel` in `playbackContent`: adds `lyricsButton`;
  - assigns the `g_popupLyrics*` globals.
- **`UpdatePopupXamlVisuals`:**
  - `alignPopupArtImage(g_popupLyricsCover)`;
  - `LayoutPopupLyrics(artW, artH, targetArtW, targetArtH)`, which lays the text out at the final art size and scales it during the morph;
  - after positioning `g_popupXamlControls`: `PositionPopupLyricsButton(...)`.
- **`UpdatePlayerContents`:** after `g_popupXamlArt.Source(nextArt)`, sets `g_popupLyricsCover.Source(MakePopupLyricsCoverSource(preparedArtwork->popupArtBitmap))`.

**New code:**
- `BuildPopupLyricsCoverBitmap`: averages down to 24×24, three box-blur passes, un-premultiplies, scales back up bilinearly, keeps the original alpha mask, and darkens to ×0.48.
- `SyncPopupLyricsLines`, `ComputePopupLyricsCenters`, `StepPopupLyrics`, `OnPopupLyricsRendering`, `TogglePopupLyricsView`, `ScrollPopupLyrics`, `SeekToPopupLyricLine`, `PopupLyricsLineIndexAtHostY`, `SetPopupLyricsHoverIndex`, `UpdatePopupLyricsHover`, `ClearPopupLyricsHover`, `HandlePopupLyricsTap`, `UpdatePopupLyricsIdle`, `ResetPopupLyricsState`.
- In `namespace lyrics`: `CurrentTrackPosition`, `LinesFor`, `LineIndexAt`.
- `lyrics::Enabled()` returns `lyricsInIsland || lyricsInPlayer`.

**Note:** the transport buttons' own machinery (`MakePopupXamlButton`, the glyph and lens caches) is deliberately **not** used for the lyrics button. Those functions assume exactly three named buttons.

### 4.8 Lyrics cache
- **Memory:** an LRU of 50 songs in `ThreadProc`. A hit moves the song to the back.
- **Disk:** `namespace lyrics::disk`, one UTF-8 file per track at `<mod storage>\lyrics\<FNV-1a64 of track key>.lrc`.
  - **File format:**
    ```text
    IMC-LYRICS 2
    key	<artist|title key>
    status	found|none
    saved	<unix seconds>

    <startMs>	<endMs>	<text>
    	<wordStartMs>	<wordEndMs>	<wordText>
    …
    ```
    The fields are tab-separated. The key is checked on load, in case two tracks hash the same.
  - **Expiry:** found lyrics last 90 days, "none" results 3 days. Files over 512 KB are treated as corrupt.
  - **LRU:** a hit refreshes the file's last-write time with `SetFileTime`. After each write, `Trim` deletes the oldest files beyond `Lyrics.CacheSize`.
  - **Safe writes:** files are written to `.part`, then renamed with `MoveFileExW(REPLACE_EXISTING)`.
  - **Fallback:** if `Wh_GetModStoragePath` fails or the folder can't be created, only the memory cache is used.
  - **Lookup order:** memory cache, then disk cache, then network. Network results are written with `disk::Store`.

### 4.9 LRCLIB logging and failure handling
- **What's logged** (lines start with `lrclib:` or `lyrics:`):
  - every request, with its HTTP status and size, or the failing step and WinHTTP error;
  - every candidate, up to 15 per response, with the reason it was used or skipped;
  - the final pick;
  - cache hits, and the cache folder path.
- **`HttpResult`** has new `error` and `stage` fields.
- **`IsDefinitive()`** now treats any 4xx except 408 and 429 as a real "nothing here" answer. Upstream logic only accepted 200 and 404.
- **`Fetch`** no longer stops at the first failed request. It runs every step, and only marks the result "not definitive" (retry later) when a request failed.

### 4.10 Audio bars (`Spectrum.*`)
**What:** Dynamic Island's *classic bars* (a loudness history, not an FFT), placed at the end of the island's text.

**`namespace spectrum`:**
- WASAPI loopback on the default render device. It runs only while `g_needed` is true, meaning the bars are visible and media is playing.
- One RMS value per 64-frame chunk goes into a 48-entry ring, with an attack/release envelope of 0.7 / 0.15.
- Each bar reads every 4th ring entry.
- A stall watchdog reconnects after 5 s without packets while media plays.
- Float and 16-bit formats are handled; other formats show flat bars.

**UI:**
- `BuildSpectrumBars` creates a Canvas `Island_Spectrum` in grid **column 2** of `Island_Content`, the same Auto column as `Island_Details`.
- `StepSpectrum` and `OnSpectrumRendering` animate the bars.
- On a track change the bars ripple in the skip direction. `NoteMediaNavigationDirection` stores `g_spectrumNavDirection` and `g_spectrumNavTimeMs` for this.
- **Hidden** on vertical taskbars, with circular side artwork, and while `Island_Details` is visible.
- **Frozen** under the expanded player.

**Upstream hooks:**
- `BuildIslandGrid`: after appending `textHost`, and `g_spectrumDetails = details`.
- `NoteMediaNavigationDirection`.

### 4.11 Audio bars: auto width and accent colours
- **Width:** in the layout function's `AutoSizeToTaskbar` branch, `compactWidth += SpectrumColumnWidth()` when the bars are on. That's 5 px per bar plus 6 px of margins, so the text keeps its width. Manual widths are left alone.
- **Colour:** the bars use a `LinearGradientBrush` from `PopupProgressCleanStartColor` at the bottom to `PopupProgressVividColor` at the top.
  - Both are computed for the current `g_media.preparedArtwork->accent` through `g_accentOverride`, so the colours work while the expanded player is closed.
  - They ease to new colours on a track change.

### 4.12 Album-colour background and progress fill (`AlbumColors.*`)
Modelled on plasmusic-toolbar.

**`BuildIslandGrid`:** after `mainIsland.Children().Append(background)`, adds a Grid `Island_AlbumFillClip`. It holds a tint Border and a progress-fill Border, and is clipped to the island's rounded shape with `ApplyMainWashCompositionClip`.

**`ApplyExpandedState`:** re-applies that clip next to the existing `Island_MainWashClip` one. The source menu's `Stretch` does the same, so the fill follows when the circular island widens.

**Tint:**
- The colour is the album accent mixed 50% toward black in dark mode, or 55% toward white in light mode.
- Its opacity is the strength setting.
- Colour changes animate through a `ColorAnimationUsingKeyFrames` (480 ms). Fading in and out uses a `DoubleAnimationUsingKeyFrames` (360 ms).

**Progress fill:**
- A full-width Border scaled with `ScaleX` = progress, origin on the left.
- Its colour is the title text colour, at 15% opacity while playing and 7% when paused.
- It updates on the 120 ms timer.

**Code:** `UpdateAlbumFill`, `ResetAlbumFill`, `AnimateAlbumTintColor`, `AnimateAlbumTintOpacity`.

### 4.13 Fix: taskbar turns black with Windows 11 Taskbar Styler
**Symptom:** with upstream v1.0.50, the styler's taskbar background turns black when the mod loads and on each new album, until the Start menu is opened.

**Cause:** `ApplyCompactSurface` (new in v1.0.50) sets `DWMWA_USE_HOSTBACKDROPBRUSH` (17) on the whole taskbar window for the island's blur. A new album changes the accent hash, so `UpdatePlayerContents` clears `g_themeVisualsValid`, and `UpdateThemeVisuals` calls `ApplyCompactSurface` again. That the attribute is what blacks out the styler's `CreateBackdropBrush` blur is inferred from the code, not measured.

**What the fork does:** upstream's blur is kept, because it's meant to show the desktop through the vanilla taskbar, but it's off by default.
- `Main.CompactBlur`, `Main.CompactBorderlessBlur`, `Main.CompactMicaBlur` and `Main.CompactLiquidBlur` default to `false` (`Settings::compactAcrylic` too), and their descriptions carry a warning. With blur off, the attribute is never set.
- The `acrylic` material has no blur switch. It uses the host backdrop whenever its blur strength is above 0%.
- `ApplyCompactSurface` skips the rebuild when nothing it depends on changed, so with blur on the attribute isn't set again for each album. The key is kept in the visual's `Comment`.

**After turning blur off:** restart Explorer once. `RestoreTaskbarBackdrop` can only clear the attribute if DWM let the mod read its previous state.

### 4.14 Player blur method (`Main.PlayerBlurMethod`)
Upstream captures the screen, blurs it, and shows it in a separate overlay window behind the player. `windows_blur` (now the **fork default**) replaces both with a `HostBackdropBrush` inside the player's own window. Switch back to `screen_capture` if you want Liquid Glass edge distortion or custom blur-strength control.

**New code:**
- `PlayerWindowsBlur()`: the setting is on and this system hasn't rejected it.
- `UsePopupCaptureOverlay()`: replaces `UseOverlayPopupBackdropMaterial()` wherever the question is "is there an overlay window?". The old function still decides material looks (fills, tints, strokes).
- `CreatePopupWindowsBlur`: called in `InitializePopupXamlHost`, just before `g_popupMorphSourceSurface` is added, so the blur is the bottom layer. Sets `DWMWA_USE_HOSTBACKDROPBRUSH` on the player window only. Acrylic adds a Gaussian from its blur strength.
- `SyncPopupWindowsBlur`: called in `UpdatePopupXamlVisuals`, next to the source-surface update. Moves, sizes, fades and clips the blur every frame, using `CreatePopupG2Geometry` with the same 0.65 inset as the shell paths.

**Upstream code changed:**
- `ShowExpandedPopup`: `g_popupMorphMaterialAvailability` is now set after `EnsureExpandedPopup`, because creating the window decides whether Windows blur works. The player isn't hidden from capture in this mode.
- `Main.AllowScreenCapture` is hidden in the settings and ignored in this mode.

**Fallback:** if any call fails, `g_popupWindowsBlurFailed` switches to screen capture until the settings change, and the log says `player Windows blur unavailable` or `player Windows blur failed`.

**Limits:** no Liquid Glass edge distortion, and Windows sets the minimum blur. In light mode, Acrylic and the transparent finishes still read the screen brightness once before opening (`PrepareTransparentPopupForegroundContrast`) to pick text colours.

---

## 5. Where the new blocks sit

Keep this order. Later blocks use earlier ones, and many are forward-declared near the globals at the top.

1. **Globals:**
   - next to `g_popupXamlArt`: `g_popupLyrics*` and forward declarations;
   - next to `g_compactTextHost`: `g_spectrumHost`, `g_spectrumDetails`, the nav-direction atomics and `SpectrumColumnWidth`;
   - next to `g_compactProgress`: the `g_album*` globals;
   - next to `g_popupAccentColor`: `g_accentOverride`.
2. **Before `StopTaskbarLayoutMonitor()`, in this order:**
   1. `namespace lyrics` (with `disk` inside)
   2. `namespace spectrum`
   3. the scrolling-text helpers
   4. player lyrics
   5. audio bars UI
   6. album fill
   7. `kLyricsTimerId`, `CompactSecondLine`, `UpdateCompactLyricLine`, `OnLyricsTimer`

---

## 6. Credits and licences

- **Lyrics lookup and classic audio bars:** adapted from *Dynamic Island for Windows* (windhawk-mods, MIT).
- **Marquee behaviour, album-colour background and progress fill:** modelled on *plasmusic-toolbar* by ccatterina (GPL-3.0). Its behaviour was re-implemented; no code was copied.
- **Base mod:** *Island Media Controls* by usho (MIT).

**Privacy:** lyrics lookups send the title, artist, album and length to lrclib.net. The audio bars read audio locally only.

---

## 7. Checklist after migrating

- [ ] Compiles in Windhawk with no errors.
- [ ] "After Start button" placement sits after Start / Task View. A crowded taskbar shrinks icons instead of covering them.
- [ ] Monitor setting moves the island to another monitor (needs "Show my taskbar on all displays").
- [ ] Corner radius setting works.
- [ ] Island lyric line changes in sync, without the cover flashing. Long titles and artist names loop while playing and return to the start when paused.
- [ ] Switching "Scrolling type" to "Back and forth" takes effect in the island and the expanded player.
- [ ] Expanded player: the lyrics button toggles the blurred lyrics view. When lyrics are hidden, clicking the cover brings the playing app forward. When lyrics are showing, hovering over a line underlines it, clicking seeks directly to that line without opening the player, the wheel scrolls, word-synced tracks highlight syllable-by-syllable, and the choice is remembered.
- [ ] Island lyric line highlights word-by-word on word-synced tracks.
- [ ] Log shows `lyrics: disk cache folder …`, and cache hits after replaying a song.
- [ ] Audio bars move with the music, use the album colours and ripple on skip. Island width grows with the bar count when "Match taskbar thickness" is on.
- [ ] Album tint and progress fill show, follow the rounded corners and change colour on track change.
- [ ] With Windows 11 Taskbar Styler on and Background blur off: the taskbar background survives loading the mod and changing to another album.
- [ ] "Player blur method" set to "Windows blur": the blur is live, follows the player's rounded shape while it opens and closes, and OBS records the player without flicker. No `player Windows blur` line in the log.
- [ ] Switching back to "Screen capture" restores the previous look.
- [ ] Restart Windows normally twice: Windhawk shows no instability warning for explorer.exe.
