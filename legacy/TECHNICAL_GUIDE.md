**English (Main)** | [한국어 (Korean)](../lang/ko/legacy/TECHNICAL_GUIDE.md)

# *The Blackwell Legacy*: Technical Localization Guide

> [!NOTE]
> **Scope & Safety Notice**  
> This guide covers **PC (Windows)** non-invasive localization architecture for *The Blackwell Legacy* (Adventure Game Studio).  
> - Official runtime/Steam integration DLLs (such as `agsteam-unified.dll`) must **not** be replaced or bypassed.

---

## 1. Engine & Encoding Baseline
- **Engine**: Adventure Game Studio (AGS) `3.6.1.35` (format `3060114`), 32-bit x86 PC build, native resolution **`320×240`**.
- **Text Encoding (`uformat`)**:
  - AGS checks `game.options[OPT_GAMETEXTENCODING]` (`options[49]`) at startup.
  - Set `OPT_GAMETEXTENCODING = 65001` (UTF-8) and `translation=korean` (or your target `.tra` name) in `acsetup.cfg`.
  - **Symptom of Misconfiguration**: If `options[49]` remains `1252` (ANSI), multi-byte UTF-8 characters are decoded as extended single-byte characters with no matching glyphs, leaving **only ASCII punctuation (`.`, `,`, `"`)** visible on screen.

---

## 2. Font Slots & Rendering Pitfalls

### 2.1 Recommended Font Slot Layout (`agsfnt0.ttf` – `agsfnt9.ttf`)
At `320×240`, narrow UI elements cannot share the same font metrics as main dialogue:

| Slot(s) | UI Role | Recommended Type |
| :--- | :--- | :--- |
| `agsfnt0` – `agsfnt5`, `agsfnt7`, `agsfnt9` | Dialogue, narration, system menus | Clear retro serif/sans TTF (e.g., `DOSMyungjo.ttf`) |
| `agsfnt6` | Hover tooltips | Thin 1px-stroke 9px pixel TTF (e.g., `Galmuri9.ttf` — avoids crushed strokes at 10–11px) |
| `agsfnt8` | Notebook clue list | Compact 11pt pixel/bitmap TTF (e.g., `neodgm.ttf`) |

### 2.2 The 1-bit Monochrome TTF "Missing First Character" Bug
- **Symptom**: The first character of a string (or first rendered glyph of a font) disappears as a blank `16px` space (e.g., `"Window"` → `"  ndow"`).
- **Root Cause**: Certain retro TTFs (such as `DOSSaemmul.ttf`) embed 1-bit monochrome bitmap strikes (`ft_pixel_mode_mono`). AGS's `alfont_textout_aa` expects 8-bit grayscale glyphs (`pixel_mode_grays`); when a glyph loads as monochrome, `aa_available` caches as `0` and `alfont_textout_aa` advances the cursor without drawing pixels. Furthermore, loading old save files can restore `OPT_ANTIALIASFONTS = 1`, re-triggering the bug even if disabled in `game28.dta`.
- **Safe Solution**: Avoid TTFs with 1-bit embedded monochrome bitmap strikes. Use clean 8-bit grayscale/outline TTFs (e.g., `DOSMyungjo`, `neodgm`, `Galmuri11-Bold`) so anti-aliased rendering never drops glyphs regardless of save state.

---

## 3. Notebook, Hover Tooltips & Scroll Usability
- **Tooltip Bounding Box**: The original `320×240` tooltip GUI is tight (~`10px` height in original assets). When using `11pt` multi-byte pixel fonts, expand the tooltip boundary (verified reference: **`175×70px`**) and keep clue hint translations concise (≤ 5 lines) so text never clips.
- **Left-Edge Coordinate Clamping**: Expanding tooltip width without clamping its X position causes negative X coordinates near the left edge of the screen (`mouse.x` small), clipping the leftmost character. Ensure tooltip GUI X coordinates are clamped within screen bounds (`[0, 80]` at `320px` width).
- **Mouse Wheel Support**: Dialogue choices and notebook clue lists benefit from mouse-wheel scroll bindings in script/UI handling.

---

## 4. Graphic Text: Room Backgrounds (`room*.crm`) vs. Sprites
A common localization trap in *The Blackwell Legacy* is mistaking full-screen room scenes for inventory sprites:

1. **Full-Screen Notes/Letters Are Rooms, Not Sprites**:
   - Inventory `Sprite 33` (JoAnn's note) and `Sprite 34` (JoAnn's doodle) are only small **`159×184` thumbnails**.
   - When inspected full-screen, the game calls `ChangeRoom(28)`, `ChangeRoom(29)`, or `ChangeRoom(34)` and renders the **`320×240` room background** (`room28.crm`, `room29.crm`, `room34.crm`).
   - **AGS Disk Override**: Place modified `roomN.crm` files directly in the game directory during testing; AGS prioritizes loose `roomN.crm` files on disk over compiled `game28.dta` / archive copies.
   - **LZW Scan Validation Guard**: When scanning/repacking LZW-compressed room backgrounds inside `.crm`, never accept the first error-free `lzwexpand` offset blindly—enforce `stride == 1280` (`320 * 4`), `height == 240`, and `uncompressed_size == 307208`.
2. **Actual Sprite Text Targets**:
   - **Typewriter Letters**: 18 letter pages (use crisp `11pt` pixel fonts to avoid blurry outlines at `320×240`).
   - **JoAnn's Handwritten Letter (`Sprite 534`)**: Clean the original handwritten signature (`"Mom (and Dad and Jack)"`) pixel-by-pixel, composite the localized handwritten signature, and tighten line spacing so text does not overlap the bottom navigation bar.
   - **Letter #20 (`Sprite 550`)**: Preserve aspect ratio when re-injecting localized text to prevent distortion.

---

## 5. `.tra` Key Matching & Script Integrity
- **Exact Source Key Parity**: Every `.tra` key must match the compiled script string byte-for-byte, including voice tags (`&123 ` with its trailing space), line-break markers (`[`, `[[`), format specifiers, and **trailing whitespace** at the end of original strings.
- **Save Compatibility**: Pure `.tra` + non-destructive font/room/sprite overrides remain compatible with existing English save files.

---

## 6. Clean Delta Packaging & Standalone Commentary Plugin

To distribute patches without redistributing copyrighted game executables (`.exe`), full sprite archives (`acsprset.spr`), or replacing official Steam/GOG runtime DLLs (`agsteam-unified.dll`), use a **local delta-patching + secondary AGS plugin** architecture (replacing `<lang>` with your target language code, e.g., `kr`, `ja`, `zh`):

1. **Zero Redistribution of Original Binaries**:
   - Do **not** ship `Blackwell Legacy.exe`, `acsprset.spr`, or `agsteam-unified*.dll` in release archives.
   - Instead, ship compact binary/asset deltas (`pe_<lang>.delta`, `acsprset_<lang>.delta`, `room*_<lang>_bg.lzw`, `game28_<lang>.dta`) and a lightweight local patcher that reads the user's installed `Blackwell Legacy.exe`, backs it up as `.<lang>_bak`, and rebuilds the embedded `CLIB v30` archive (`CLIB\x01\x02\x03\x04SIGE`) atomically on disk.
2. **Standalone Commentary Plugin (`<lang>_commentary.dll`) Alongside Untouched `agsteam-unified.dll`**:
   - Never proxy or overwrite `agsteam-unified.dll`. Leave the official Steam/GOG DLL 100% untouched.
   - In `game28.dta`'s plugin table (format version `1`, located immediately before `"agsteam-unified.dll\0"`), increment the plugin count from `1` to `2` and append `"<lang>_commentary.dll\0"` (e.g., `kr_commentary.dll`) + `uint32(0)` (empty plugin data).
   - AGS loads both plugins sequentially on startup: `agsteam-unified.dll` handles Steam/GOG integration normally, while `<lang>_commentary.dll` runs independently to render `commentary_subs.dat` subtitles without interfering with the official DLL.
