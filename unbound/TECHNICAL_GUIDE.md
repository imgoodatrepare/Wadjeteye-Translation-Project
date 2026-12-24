**English (Main)** | [한국어 (Korean)](../lang/ko/unbound/TECHNICAL_GUIDE.md) | [Translation Guide](TRANSLATION_GUIDE.md)

# *The Blackwell Unbound*: Technical Localization Guide

> [!NOTE]
> **Scope & Safety Notice**  
> This guide covers **PC (Windows)** non-invasive localization architecture for *The Blackwell Unbound* (Adventure Game Studio).  
> - Official runtime/Steam integration DLLs (such as `agsteam-unified.dll`) must **not** be replaced or bypassed.

---

## 1. Engine & Encoding Baseline
- **Engine**: Adventure Game Studio (AGS) `3.6.1.35` (format `3060114`), 32-bit x86 PC build, native resolution **`320×240`**.
- **Text Encoding (`uformat`)**:
  - Set `OPT_GAMETEXTENCODING = 65001` (UTF-8) inside `game28.dta` and `translation=korean` (or your target `.tra` name) in `acsetup.cfg`.
  - Keep `korean.tra` and `default.tra` synchronized in the game directory so AGS always resolves the localized table.

---

## 2. Font Slots & Tooltip Bounding Box
- **Recommended Font Slot Layout (`agsfnt0.ttf` – `agsfnt9.ttf`)**:
  - `agsfnt0` – `agsfnt5`, `agsfnt9`: Main dialogue, narration, and menus (e.g., `DOSMyungjo.ttf`, `16px` with `1px` outline for readability against bright night-sky and neon backgrounds).
  - `agsfnt6` – `agsfnt8`: Notebook clue list, clue descriptions, and narrow UI (e.g., `Galmuri11.ttf` Regular `11px` — avoid overly bold strokes that crush dense characters at `320×240`).
- **Tooltip GUI Expansion (`gTooltip`, GUI ID 4)**:
  - The original `gTooltip` (`95×10`) and its label (`93×10`) clip multi-byte descenders and bottom strokes.
  - Expand `gTooltip` to **`240×28`** (internal label **`236×26`** at `X=2, Y=1`) and clamp tooltip GUI X coordinates within `[0, 80]` on a `320px` screen so left/right edges never clip.

---

## 3. Notebook Clue Combination (`CompareNotes`) Decoupling
- **Root Cause**: `CompareNotes()` in `Module1.asc` compares hardcoded English strings on label objects (e.g., `note1.Text == "Ghost on the promenade"`, `"Ghost at construction site"`). If `Label.Text` is translated in-place, clue combinations break. Meanwhile, `notes_list` lacks the `kGUICtrl_Translated` (`0x80`) flag (`0x54` instead of `0xD4`).
- **Required Fix**:
  1. Enable the `0x80` (`kGUICtrl_Translated`) flag on `notes_list` (`0x54` → `0xD4`) so localized clue titles appear in the list.
  2. Decouple `Sc_Label_SetText` / `GUIListBox::PrepareTextToDraw` / `GUIButton::PrepareTextToDraw` translation lookup so the UI displays localized text while `note1.Text` / `note2.Text` retain the original English comparison keys internally.

---

## 4. Phonebook Keyword Search (`PhoneLookUp`)
- **Root Cause**: `PhoneLookUp` in `Module3.asc` converts user input via `input.LowerCase()` and compares it directly (`==`) against ~40 hardcoded lowercase English entries (`"jambalaya records"`, `"cecil sharpe"`, `"harriet sherman"`, `"johnny ivory's"`, `"the new yorker"`, `"columbia university"`, `"seagram realty"`, etc.). Typing localized names fails with the fallback line (`&346`).
- **Required Fix**:
  - Inject a bytecode normalizer into `PhoneLookUp` (or hook the comparison input) that maps localized keyword variants (with and without spaces/honorifics) back to the exact hardcoded lowercase English strings expected by the script.

---

## 5. Graphic Text (`room14.crm` & `room16.crm`) & Clean Delta Packaging
- **Room Backgrounds**: In-game full-screen documents/letters (such as the construction site letter in `room14.crm` and `room16.crm`) are **room backgrounds**, not inventory sprites. Recompress patched bitmaps with AGS LZW (`lzwcompress`) and inject them into the embedded `CLIB v30` archive (`Unbound.exe`).
- **Clean Packaging & Standalone Commentary Plugin**:
  - Never redistribute `Unbound.exe` or `agsteam-unified*.dll`. Ship compact deltas (`unbound_spec.gz`, `room14_gfx.bin`, `room16_gfx.bin`) and patch `Unbound.exe` locally after backing it up.
  - For developer commentary subtitles, leave `agsteam-unified.dll` untouched and register a separate `<lang>_commentary.dll` plugin in `game28.dta`'s plugin table alongside `commentary_subs.dat`.
