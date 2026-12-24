**English (Main)** | [한국어 (Korean)](../lang/ko/pre-translation-protocol.md) | [日本語 (Japanese)](../lang/ja/pre-translation-protocol.md) | [中文 (Chinese)](../lang/zh/pre-translation-protocol.md)

# Pre-Translation Protocol for AI Agents

> *"Before you touch a single sentence of another man's story, listen long enough to know who is speaking—and what the machine expects."*

Before translating a single line of dialogue, any AI coding or translation agent working on an Adventure Game Studio (AGS) title **must** complete Phases 0–4 below. Do **not** translate chronologically line-by-line without full narrative, speaker, and engine context.

---

## Reference Hierarchy
1. **Primary Source**: The original English script, voice cues, and scene context.
2. **Secondary Reference**: Any official non-English localization shipped by the developer (use only to cross-check UI length, abbreviations, or ambiguous turns—never copy blindly).

---

## Core Principle: AI Is a Tool, Not a Translator
> [!IMPORTANT]
> **Mandatory Human Review & Error Baseline**
>
> - **AI is an assistive tool, not a human translator.** Both AI agents and human translators working from this repository must treat **technical defects and translation errors as the baseline expectation**, no matter how thorough the pre-processing, glossaries, or automated checks are.
> - Automated pipelines routinely miss subtle subtext, speaker/listener shifts, multi-line pacing, engine quirks, or edge-case formatting bugs.
> - **Human translator review and in-game QA are mandatory.** An AI agent must never present raw or script-checked output as final, complete, or error-free without human verification.

## Standard Documentation Structure (Adaptable)
As a baseline standard, each game chapter uses a **2-part unified structure (+ optional deep-dive appendix)**:
1. **`TRANSLATION_GUIDE.md`** *(Required Standard)*: Unified story/theme overview, character voice & honorific matrix, locked glossary, and clean-room tricky-dialogue notes.
2. **`TECHNICAL_GUIDE.md`** *(Required Standard)*: AGS version, `.tra`/container format, font/glyph setup, key-preservation rules, and UI/layout constraints.
3. **`characters/`** *(Optional Appendix)*: Per-character deep-dive sheets for large multi-cast titles when a single table is not enough.

> *Note: This structure is a recommended standard, not a rigid rule. Organizers and translators may adjust, split, or merge files according to each game's scale and workflow preference.*

## Clean-Room & Non-Invasive Patch Boundary
- **No Asset Redistribution**: Public guides must never redistribute full original scripts or copyrighted assets; include only clean-room summaries and small tricky-dialogue examples.
- **Respect Runtime Integrity**: Never replace or bypass official runtime/DRM/Steam DLLs (such as `agssteam_unified.dll`). Prefer native, non-invasive localization mechanisms (`.tra` files, custom fonts, and clean resource overrides).
- **Clean Delta Packaging & Secondary Plugins**: Never redistribute original `.exe`, `.spr`, or `.dta` files in release archives—apply local binary/CLIB deltas (`*_<lang>.delta`) against the user's installed game files instead. If a custom runtime hook (such as commentary subtitles) is needed, register a **separate standalone plugin** named with your target language code (e.g., `<lang>_commentary.dll`, such as `kr_commentary.dll`, `ja_commentary.dll`, `zh_commentary.dll`) in `game28.dta`'s plugin table rather than proxying or overwriting official DLLs.

## Local AI Routing & Token Efficiency (Hybrid Workflow)
When combining a free local LLM (e.g., Ollama) with a frontier/paid model, route tasks by **error risk** rather than volume alone—avoiding the *"Frontier Review Trap"* where a paid model ends up re-reading and re-translating everything from scratch:

- **Delegate to Local AI (Low Risk, High Savings)**:
  - Short, low-context chunks (`oneshot`): UI labels, menus, system/save prompts, item names, and achievements.
  - Bulk static QA scanning: flagging suspected mistranslations, register drift, or glossary mismatches across large files.
  - Large-log/dump summarization and initial speaker/scene tagging.
- **Keep on Frontier Model / Human (High Risk)**:
  - Story-heavy dialogue, emotional beats, humor/puns, and shifting speaker–listener relationships.
  - Multi-file code patching, iterative execution debugging, and binary/rendering reverse engineering (`CLIB`, `SCOM`, `game28.dta`, font metrics).
- **Deterministic Gate First**: Always validate local AI outputs with deterministic scripts (regex, tag/whitespace parity, glossary lock, line-length checks) before escalating **only the failing exceptions** to a frontier model or human reviewer. Run local inference sequentially (FIFO) to avoid VRAM contention.

---

## Phase 0: Technical & Bytecode Reconnaissance (Read-Only)
1. **Engine & Assets**: Identify the AGS version, `CLIB` container layout, text encoding (`UTF-8` vs. ANSI), font slot assignments (main dialogue vs. narrow tooltips/notebooks), and fullscreen room backgrounds (`room*.crm`) vs. inventory/GUI sprites.
2. **Bytecode Safety Blacklist**: Inspect `SCOM` / scripts for hardcoded string comparisons (e.g., clue-combining keys, search keywords, surface/material tags, puzzle passwords, toggle labels). Lock those keys from naive translation or decouple display text from internal comparison keys.
3. **Token & Whitespace Rules**: Inventory all voice tags (`&123 ` with trailing space), line-break markers (`[[`, `[`), format specifiers (`%s`, `%d`), markup (`<img>`), and trailing spaces in `.tra` keys.

## Phase 1: Narrative Arc & Relationship Mapping
1. **Full Story Outline**: Summarize the plot act-by-act (cases, twists, historical/fictional references, and core themes) before drafting translations.
2. **Dynamic Relationship Graph**: Map every major pair (e.g., investigator ↔ spirit guide, mentor ↔ student, detective ↔ suspect) and note **where the relationship shifts** across the game.

## Phase 2: Speaker Grouping, Voice Matrix & Glossary Lock
1. **Group by Speaker, Not Line Number**: Audit and translate lines grouped by speaker (`&ID` / character) to prevent register drift.
2. **Character Voice Sheets**: For each major/supporting character, define universal linguistic attributes and map them to your target language:
   - Era & background (e.g., 1930s Depression-era streetwise cynic vs. 1970s weary medium vs. modern introverted journalist)
   - **Speaker × Listener Politeness/Honorific Matrix** (strangers, allies, partners, spirits, antagonists)
   - Signature terms of address, verbal tics, and **explicitly forbidden anachronisms or mistranslations**
3. **UI vs. Monologue Separation**:
   - **Dialog options / achievements**: Use concise declarative or nominal phrasing (avoid awkward imperatives).
   - **Examine / failure monologues**: Use natural internal self-talk matching the protagonist's voice.
4. **Lock Glossary**: Freeze all character names, organizations, locations, and lore terms before batch translation.
5. **Batching & Context Continuity**: Never split large scripts into arbitrary fixed-line chunks without context. Keep a shared locked preamble (story summary + glossary + voice matrix) for prompt-cache efficiency, batch by scene or speaker, and include 5–10 lines of preceding dialogue overlap across batch boundaries.
6. **Voice Acting & Graphic Text Alignment**: Wadjet Eye titles are fully voiced—align pacing, pauses, sarcasm, and speaker age/tone with the audible performance. For text-bearing sprites (newspapers, notes, signs), preserve the original art style, resolution, and alpha channel, or use clean caption/tooltip fallbacks if uneditable.

## Phase 3: Ambiguity Pre-Audit & Clean Output Rules
1. **Flag High-Risk Lines First**: Check the chapter's *Tricky Dialogues* list (idioms, puns, gender/number-ambiguous pronouns, clipped UI labels) before translating.
2. **No Inline Translator Notes**: Never leave `(or ...)` / parenthetical explanations in final runtime strings unless required for an unresolvable puzzle mechanic.
3. **Pre-Flight Verification**: After translation, run deterministic checks for tag/whitespace parity, glossary compliance, bytecode-blacklist integrity, target-script glyph coverage, and UI/tooltip bounding-box fit before runtime testing.

## Phase 4: In-Game Runtime QA & Human Final Review
1. **Rendering & Layout Check**: Verify in-game that there are no missing glyphs (`□`), clipped textboxes, overflowing tooltips, or awkward manual line breaks.
2. **Interactive & Puzzle Logic**: Play-test key mechanics—clue combining (`CompareNotes`), keyword search bars, passwords, and phonebooks—to confirm script comparisons work normally.
3. **Audio-Subtitle Sync & Save Stability**: Confirm `&ID` voice lines match the translated speaker/emotion and that saving/loading works cleanly.
4. **Mandatory Human Sign-off**: Have a human translator review the playthrough and edge cases; never treat automated checks alone as final release approval.

---

## Language-Specific Notes *(Upcoming)*
> *Notes for individual target languages (e.g., CJK line-wrapping/glyphs, RTL layout, keyboard/IME search workarounds, honorific systems) will be added here in subsequent chapters.*
