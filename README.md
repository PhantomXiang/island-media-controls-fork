# Island Media Controls (Fork)

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

這是一個 [Island Media Controls](https://windhawk.net/mods/island-media-controls)（基於上游 **v1.0.50**，作者 usho）的非官方修改版（Fork）Windhawk 插件，為 Windows 11 工作列提供更豐富的媒體控制、同步歌詞、音訊視覺化與播放進度顯示功能。

### 開發聲明

> [!NOTE]
> 本專案的所有修改程式碼皆由 **Claude Opus 5.5**、**Claude Opus 5.6** 和 **Gemini Neon** 撰寫。本人僅負責提供想法與進行測試，並未親自撰寫任何程式碼。

### 致謝與來源

- **基於此插件改寫**：[Island Media Controls](https://windhawk.net/mods/island-media-controls)（作者 usho，MIT 授權）
- **歌詞與音樂視覺化抄自此插件**：[Dynamic Island for Windows](https://windhawk.net/mods/dynamic-island-for-windows)（MIT 授權）
- **播放進度（及專輯配色背景、跑馬燈行為）靈感抄自此插件**：[plasmusic-toolbar](https://github.com/ccatterina/plasmusic-toolbar)（GPL-3.0 授權；僅參考設計與行為並重新實作，未複製其程式碼）

### 新增功能與改動

- **開始按鈕右側定位與空間預留**：新增 `Taskbar - after Start button overlay` 位置選項，可將靈動島放在開始按鈕／搜尋／工作檢視等系統圖示右側，並支援自動預留工作列空間（`ReserveStartSpace`），避免工作列擁擠時應用程式圖示被遮擋。
- **多螢幕支援**：新增 `Main.Monitor` 設定，可指定將靈動島顯示於任意螢幕的工作列（需開啟 Windows 的「在所有顯示器上顯示我的工作列」）。
- **可調式圓角半徑**：透過 `Advanced.IslandCornerRadius` 自訂靈動島圓角大小（預設 `8px`，設為 `0` 則恢復原版自動膠囊圓角）。
- **同步歌詞顯示（LRCLIB）**：
  - 靈動島內的歌手列於播放時即時顯示當前歌詞（間奏顯示 `♪`），支援歌詞時間偏移微調（`Lyrics.OffsetMs`）。
  - 支援 **Apple Music 風格逐字高亮**（同時支援工作列靈動島與展開播放器），會自動解析 LRCLIB 線上的 `lyricsfile`（YAML v1.0）與 Enhanced LRC（`<mm:ss.xx>`）逐字時間戳。
  - 展開播放器（Fullsize 模式）新增歌詞按鈕，點擊後於暗化模糊的專輯封面背景上顯示完整同步歌詞，支援滑鼠滾輪瀏覽；滑鼠指向歌詞行時會顯示底線，點擊即可直接跳轉至對應時間（不會誤開播放器）。
  - 內建記憶體與本機磁碟快取（預設快取 500 首，可於 `Lyrics.CacheSize` 調整）。
- **長文字自動捲動改進**：支援標題、歌手名稱與歌詞自動捲動，新增「連續循環（`Continuous loop`）」與原版「來回捲動（`Back and forth`）」兩種模式；同時修正歌詞切換時專輯封面閃爍的問題。
- **即時音樂視覺化（音訊柱）**：使用 WASAPI loopback 即時讀取本機音訊，在靈動島右側顯示經典音訊柱（可調整 3–10 根），自動跟隨專輯配色並在切歌時呈現波紋動畫；啟用自動寬度時會自動擴充靈動島寬度以保留文字空間。
- **專輯配色背景與播放進度填充**：靈動島背景可依專輯封面主色漸變著色（`AlbumColors.IslandTint`），並以左至右的覆蓋層即時顯示曲目播放進度（`AlbumColors.ProgressFill`）。
- **Windows 11 Taskbar Styler 相容性修正**：預設關閉靈動島背景模糊，避免與 Windows 11 Taskbar Styler 同時使用時導致工作列變黑。
- **展開播放器原生模糊模式（預設）**：`Main.PlayerBlurMethod` 預設為 **`Windows blur`** 原生即時模糊，不需擷取螢幕且可正常被 OBS 錄影與截圖。**如果想要玻璃邊框變形效果（Liquid Glass 邊緣折射）或想自行控制模糊程度，請將 `Main.PlayerBlurMethod` 切回「螢幕擷取模式（`Screen capture`）」。**
- **獨立 Mod ID**：使用 `island-media-controls-fork` 作為獨立識別碼，可與官方版本並存，且不會被上游更新覆蓋。

### 安裝方式

1. 安裝並開啟 [Windhawk](https://windhawk.net/)。
2. 點擊建立新插件（**Create a new mod**）。
3. 複製本倉庫中的 [`island-media-controls.wh.cpp`](island-media-controls.wh.cpp) 完整內容並貼上取代預設程式碼。
4. 點擊 **Compile mod** 編譯並啟用插件。

### 檔案說明

| 檔案 | 說明 |
| --- | --- |
| [`island-media-controls.wh.cpp`](island-media-controls.wh.cpp) | 完整的修改版 Windhawk 插件原始碼 |
| [`island-media-controls.patch`](island-media-controls.patch) | 相對於上游 v1.0.50 的 Unified Diff 補丁檔 |
| [`island-media-controls-CHANGES.md`](island-media-controls-CHANGES.md) | 詳細的技術改動說明與上游版本遷移指南 |

### 隱私說明

- 歌詞功能會將曲目名稱、歌手、專輯名稱與歌曲時長傳送至 [lrclib.net](https://lrclib.net/) 以查詢同步歌詞。
- 音樂視覺化僅在本機透過 WASAPI 讀取系統音訊，不會傳送任何音訊資料至外部伺服器。

### 授權條款

本專案延續原版 `Island Media Controls` 採用 [**MIT License**](LICENSE)。

---

## English

This is an unofficial fork of [Island Media Controls](https://windhawk.net/mods/island-media-controls) (based on upstream **v1.0.50** by usho), a Windhawk mod for Windows 11 that adds Dynamic Island-style media controls to the taskbar, extended with synced lyrics, audio visualizer bars, album-colored progress fill, and more.

### Disclaimer / Authorship

> [!NOTE]
> All modifications in this repository were written by **Claude Opus 5.5**, **Claude Opus 5.6**, and **Gemini Neon**. I only provided ideas and testing, and did not write any code myself.

### Credits & Inspirations

- **Based on**: [Island Media Controls](https://windhawk.net/mods/island-media-controls) (by usho, MIT License)
- **Lyrics and audio visualizer adapted from**: [Dynamic Island for Windows](https://windhawk.net/mods/dynamic-island-for-windows) (MIT License)
- **Playback progress fill (plus album-colored background and marquee behavior) inspired by**: [plasmusic-toolbar](https://github.com/ccatterina/plasmusic-toolbar) (GPL-3.0; behavior was re-implemented from scratch, no code was copied)

### Features & Changes

- **After-Start Placement & Space Reservation**: Adds the `Taskbar - after Start button overlay` placement to position the island right after the Start/Search/Task View cluster, with optional space reservation (`ReserveStartSpace`) so crowded taskbar icons shrink or overflow instead of going behind the island.
- **Multi-Monitor Support**: Adds `Main.Monitor` to place the island on any display's taskbar (requires Windows' "Show my taskbar on all displays" option).
- **Adjustable Corner Radius**: Customize the island corner radius via `Advanced.IslandCornerRadius` (default `8px`; set to `0` for upstream's automatic pill shape).
- **Synced Lyrics (LRCLIB)**:
  - Displays the current lyric line in place of the artist line on the taskbar island (with `♪` during instrumental gaps), with adjustable timing offset (`Lyrics.OffsetMs`).
  - Supports **Apple Music-style word-by-word highlight** in both the taskbar island and expanded player, automatically parsing online LRCLIB `lyricsfile` (YAML v1.0) and Enhanced LRC (`<mm:ss.xx>`) timestamps.
  - Adds a lyrics toggle button in the Fullsize expanded player to view full scrolling lyrics over a darkened, blurred cover background with mouse-wheel scrolling. While lyrics are shown, hovering over a line underlines it and clicking jumps directly to that timestamp instead of opening the player.
  - Includes both in-memory and local disk caching (default 500 tracks, configurable via `Lyrics.CacheSize`).
- **Improved Long-Text Scrolling**: Scrolls long titles, artist names, and lyric lines with either a new **Continuous loop** mode or upstream's **Back and forth** mode, and fixes cover artwork flashing on lyric transitions.
- **Real-Time Audio Visualizer Bars**: Uses WASAPI loopback to display classic audio bars (3–10 bars) in the island, tinted with album accent colors, rippling on track skips, and automatically expanding island width when auto-sizing is enabled.
- **Album-Colored Background & Progress Fill**: Tints the island background using the current album's accent color (`AlbumColors.IslandTint`) and fills the island left-to-right to indicate track playback progress (`AlbumColors.ProgressFill`).
- **Windows 11 Taskbar Styler Compatibility Fix**: Disables compact island background blur by default to prevent the taskbar background from turning black when used alongside Windows 11 Taskbar Styler.
- **Native Windows Blur for Expanded Player (Default)**: `Main.PlayerBlurMethod` now defaults to **`Windows blur`** using a live `HostBackdropBrush` instead of screen capture, keeping the player visible in screenshots and OBS recordings. **If you want Liquid Glass edge distortion or custom blur-strength control, switch `Main.PlayerBlurMethod` back to `Screen capture`.**
- **Separate Mod ID**: Uses `island-media-controls-fork` so it installs alongside the official mod and will not be overwritten by upstream updates.

### Installation

1. Install and open [Windhawk](https://windhawk.net/).
2. Click **Create a new mod**.
3. Copy the entire contents of [`island-media-controls.wh.cpp`](island-media-controls.wh.cpp) and paste it into the editor.
4. Click **Compile mod** and enable it.

### Repository Files

| File | Description |
| --- | --- |
| [`island-media-controls.wh.cpp`](island-media-controls.wh.cpp) | Full modified Windhawk mod source code |
| [`island-media-controls.patch`](island-media-controls.patch) | Unified diff against upstream v1.0.50 |
| [`island-media-controls-CHANGES.md`](island-media-controls-CHANGES.md) | Detailed technical changelog and upstream migration guide |

### Privacy

- Lyrics lookups send the track title, artist, album, and duration to [lrclib.net](https://lrclib.net/).
- Audio visualizer bars read system audio locally via WASAPI only; no audio data leaves your device.

### License

Licensed under the [**MIT License**](LICENSE), following the upstream `Island Media Controls` mod.
