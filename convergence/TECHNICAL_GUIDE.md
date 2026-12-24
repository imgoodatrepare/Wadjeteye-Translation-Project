**English (Main)** | [한국어 (Korean)](../lang/ko/convergence/TECHNICAL_GUIDE.md) | [Translation Guide](TRANSLATION_GUIDE.md)

# *The Blackwell Convergence*: Technical Localization Guide

> [!NOTE]
> **Scope & Safety Notice**  
> This guide covers **PC (Windows)** non-invasive localization architecture for *The Blackwell Convergence* (Adventure Game Studio).  
> - Official runtime/Steam integration DLLs (such as `agsteam-unified.dll`) must **not** be replaced or bypassed.

---

## 1. Engine & Identification Baseline
- **Engine**: Adventure Game Studio (AGS) `3.6.1.35` (format `3060114`), 32-bit x86 PC build, native resolution **`320×240`**.
- **Duplicate `uniqueid` Warning**: *Convergence* shares the exact same `uniqueid` (`1178134605` / `0x463870CD`) as *The Blackwell Unbound*. Automated tooling must always verify `gamename` alongside `uniqueid` before patching.
- **Text Encoding (`uformat` & `.trs` Header Requirement)**:
  - Set `OPT_GAMETEXTENCODING = 65001` (UTF-8) in `game28.dta` and `translation=korean` (or target `.tra`) in `acsetup.cfg`, keeping `korean.tra` and `default.tra` synchronized.
  - **CRITICAL (`ext_sopts` Mojibake Trap)**: Even with `options[49] = 65001`, AGS checks the `"encoding"` key inside the compiled `.tra` `ext_sopts` block when loading translations. If the `.trs` header omits `//#Encoding=UTF-8` and `//#GameEncoding=UTF-8`, AGS falls back to `set_uformat(U_ASCII)` and renders UTF-8 bytes as CP1252 mojibake (`ê·¸...`). Always include both directives at the top of `.trs`.

---

## 2. Font Slots & UI Layout (`agsfnt0.ttf` – `agsfnt14.ttf`)
| Slot(s) | UI Role | Recommended Type |
| :--- | :--- | :--- |
| `agsfnt0`, `1`, `2`, `4`, `5`, `11` | Main dialogue, narration, menus | `DOSMyungjo.ttf` (`16px`, `antialias=0`) |
| `agsfnt3` | Oogle / Bmail body, `gNoteNew` popup body | `Galmuri9.ttf` (`10px`, Regular) |
| `agsfnt6`–`10`, `12`–`14` | Notebook clue list, tooltips, map, `gOptions`, Bmail list | `Galmuri11-Bold.ttf` (`12px`) |

- **Stock `size = 1` Font Table Trap**: In *Convergence*'s stock `game28.dta` font table, original WFN slots (`Font 0–4, 6–7, 9, 14`) have `size = 1`. Replacing them with TTFs without updating the font table causes AGS to rasterize glyphs at 1px scale (completely crushed). Explicitly set metrics in `game28.dta` (e.g., `size=16, lspace=18` for dialogue; `size=10–12, lspace=12–14` for UI/notebook).
- **UI Box Constraints**:
  - `gNoteNew` (`newnote_text`): Expand to `(72, 6, 118, 70)` and keep combined `"Title[[Description"` strings concise (≤ 5–6 lines at `10px`).
  - `gBmail_text` / `gBmail_text2`: Use `Font 3` (`10px`) and keep each email page within 3–4 lines.
  - `gOptions`: Widen `Label19`–`Label21` and assign `Font 6` (`12px`) so localized option labels (`Load`, `Voice`, `Subtitles`, `Commentary`, `Achievements`) do not overlap.

---

## 3. Notebook (`Notes.asc`) & Combined-Key Architecture
- **`CompareNotes$2` Safety**: Unlike *Legacy* and *Unbound*, *Convergence* compares **integer IDs** in `CompareNotes$2`, so translating clue titles does not soft-lock clue combinations.
- **Draw-Time vs. AddItem Translation (`Null pointer` Crash)**: Translating inside `ListBox_AddItem` causes a `Null pointer` crash at `Notes.asc` line 304. Translate at draw-time (`GUIListBox::Draw`) instead.
- **`Title[[Description` Combined Keys**: Both `gNoteNew` clue popups and **6 map location unlock popups (`New location: ...`)** query `.tra` using the combined `"Title[[Description"` string. Add full combined keys—not just split lines—to `.trs`/`.tra`.

---

## 4. Oogle & Bmail Keyword Normalization
- **Oogle Search (`Computer.asc`, `ComputerSearchProcess$0`)**: Compares `TextBox1.Text.LowerCase()` against hardcoded lowercase English strings (`"claude udin"`, `"meltzer foundation"`, `"joseph mitchell"`, `"lazarus technologies"`, `"days gone by"`, etc.). Inject a bytecode normalizer right after `LowerCase()` (using `SCMD_CREATESTRING` → `MEMWRITEPTR` for managed `ScriptString*` assignment) to map localized search terms back to the English literals.
- **Bmail Login**: Map localized usernames (`Charles`, `Paul`, `Rosa`) and passwords (`scooter`, `tennis53`) to their expected ASCII strings in the same way.

---

## 5. `.trs` Compilation Pitfalls & Save Compatibility
- **`trac` Blank-Line Shift Bug**: `trac` pairs odd/even lines immediately after the 4-line `//#` header without skipping blank lines. A single accidental blank line shifts every subsequent pair into reverse (`Target → Source`) order. Always verify even line count and zero unintended empty `dst` entries after compiling.
- **Room Graphics (`room4.crm`, `room26.crm`) & Newspapers (`gRosaNewspaper`, `gObit`)**: Multi-label newspaper/obituary overlays easily collide at `320×240`; blank out colliding labels and bake clean localized typography into the underlying sprites/room backgrounds.
- **Saved Games Caching**: AGS saves store GUI font IDs and already-populated `GUIListBox` strings (`Saved Games\Blackwell Convergence\agssave.*`). Existing saves may continue displaying old fonts unless tested on a fresh save or updated.
- **Clean Delta Packaging & Standalone Commentary Plugin**: Ship local `CLIB v30` deltas (`game28.dta`, `room4.crm`, `room26.crm`) instead of `Convergence.exe`, leave `agsteam-unified.dll` untouched, and register `<lang>_commentary.dll` as a secondary plugin in `game28.dta`.
