# Unavowed Simplified Chinese Demo Patch — Agent Specification

This document is the deterministic technical and localization specification for AI coding/translation agents producing the **Simplified Chinese (`zh-CN`) demo patch** for *Unavowed* (Adventure Game Studio), modeled on `E:\unavowed_japanes` and `C:\Users\안현욱\.gemini\antigravity\scratch\jp_test\build_jp_test_tra.py`.

---

## 1. Scope & Reference Files

- **Reference Builder**: `C:\Users\안현욱\.gemini\antigravity\scratch\jp_test\build_jp_test_tra.py`
- **Reference Distribution**: `E:\unavowed_japanes\`
- **Demo Coverage**: Translate all entries matching the `orig` keys in `JP_TRANS` from `build_jp_test_tra.py` (covering Opening Exorcism / Character Creation, Rooftop Exorcism Climax `room4`, `room4` non-voice narration & Origins, Dialog Options, Rooftop & Restaurant Conversations, Restaurant `room13`, and Arriving / Waking up in HQ).
- **Non-Demo Entries**: Keep original English (`orig` -> `orig`). Do **NOT** fall back to Korean strings from `korean.tra`.

---

## 2. `.tra` Binary Format & Key Matching Rules

1. **Encoding**: `UTF-8`
2. **Binary Layout**:
   - Preserve the 40-byte header, Block 1 ID (`<i`), Block 1 length (`<I`), `(olen, orig, tlen, trans)` entries terminated by an empty `(b"", b"")` pair, and the trailing `tail` bytes.
   - Cipher: `passwenc = b"Avis Durgan."` with **`i % 11`** (11-byte period, matching `decrypt_str` / `encrypt_str` in `build_jp_test_tra.py`).
3. **CRITICAL — Exact Key Preservation**:
   - Dictionary keys (`orig`) MUST match byte-for-byte, **including leading `&NNN ` tags and trailing spaces** (e.g., `"&178 Now answer true: "`, `"&54 I grow HUNGRY while you bicker!      "`, `"&55 CHOOSE!               "`).
   - **Never** `.strip()` keys when building or matching `CN_TRANS`.
4. **Output Files**:
   - Write `chinese.tra` and an identical copy named `default.tra`.
   - Set `[language]` -> `translation=chinese` in `acsetup.cfg`.

---

## 3. Font Slots

- **Replace these 15 font slots** with a single Simplified+Traditional CJK-capable TTF (`agsfnt_cn.ttf`):
  `[0, 1, 2, 3, 4, 5, 9, 10, 11, 12, 13, 14, 16, 17, 18]`
- **Leave these 4 font slots untouched**:
  `[6, 7, 8, 15]`
- Font requirement: Must support both GB2312 (Simplified) and Big5 / CJK Unified Ideographs (Traditional) without missing glyphs (`□`), and have uniform stroke weight or pixel-native hinting (e.g., `Microsoft YaHei`, `Noto Sans CJK`, `Fusion Pixel`, `Zpix`).

---

## 4. Formatting, Tokens & Line-Wrapping Rules

1. **Preserve all control tokens verbatim**:
   - Leading voice IDs: `&NNN ` (e.g., `&177 `, `&1779 `, `&17 `) — keep exact digits and single trailing space.
   - Engine variables: `$HERONAME` (do not translate or alter casing).
   - System angle-bracket markers: `<Say nothing>` -> `<保持沉默>` (must retain `<` and `>`).
2. **Manual Line Breaks (`[`)**:
   - Use `[` for line breaks on lines exceeding **24 CJK characters** (excluding `&NNN `).
   - **CRITICAL**: Place **NO spaces before or after `[`** (correct: `你的时间不多了[快回答我！`; wrong: `你的时间不多了 [ 快回答我！`).
   - Keep each subtitle to **at most 2 lines** (3 lines only if unavoidable).
3. **Punctuation & Spacing**:
   - Use full-width Chinese punctuation exclusively: `，`, `。`, `！`, `？`, `……`, `——`, `“`, `”`.
   - Never use `...` (use `……`).
   - Do not insert spaces between Chinese characters and numbers (e.g., `1万伏特`, not `1 万伏特`).

---

## 5. Character Voice, Pronouns & Canonical Glossary

### 5.1 Character Registers & Pronouns
- **Demon / Ritual Voice**: Commanding, formal/archaic (`住口！`, `吾以……之名`). Use `你` / `你们` (or `尔等` only in ritual incantations).
- **Eli Beckett**: Casual, sarcastic modern Mandarin (`我`, `喂`, `行吧`). Always `你`.
- **Mandana (Mandy)**: Stoic, formal, concise warrior tone; avoid casual sentence-final particles (`呀`, `嘛`, `啦`). Use `你`.
- **Gendered Variants**: Explicitly distinguish `他` (he/him) vs `她` (she/her) in paired lines (`&180`/`&182`, `&181`/`&183`, `&188`/`&189`, `&1790`/`&1791`, `&301`/`&302`, `&303`/`&304`).

### 5.2 Canonical Glossary (Single Term Only — No Slash Alternatives)

| Source Term | Canonical `zh-CN` | Future `zh-TW` Override |
| :--- | :--- | :--- |
| `Unavowed` (title) | `Unavowed` | `Unavowed` |
| `Origin: Actor` | `出身：演员` | `出身：演員` |
| `Origin: Bartender` | `出身：酒保` | `出身：酒保` |
| `Origin: Cop` | `出身：警察` | `出身：警察` |
| `Jinn` / `Jinn-child` | `巨灵` / `巨灵之子` | `巨靈` / `巨靈之子` |
| `mageling` | `小法师` | `小法師` |
| `Brooklyn` | `布鲁克林` | `布魯克林` |
| `Staten Island` | `史泰登岛` | `史泰登島` |
| `Bronx` | `布朗克斯` | `布朗克斯` |
| `Eli` | `伊莱` | `伊萊` |
| `Mandy` | `曼迪` | `曼蒂` |
| `Vicki` / `Franco` | `薇琪` / `弗兰科` | `薇琪` / `弗蘭科` |
| `Jonah` / `Sammy` | `乔纳` / `萨米` | `喬納` / `薩米` |
| `Zack` / `Morey` | `扎克` / `莫里` | `扎克` / `莫里` |

---

## 6. Traditional Chinese (`zh-TW`) Conversion Hooks

1. Avoid ambiguous single-character words with 1-to-many SC->TC mappings (`后`, `发`, `面`, `里`, `只`); prefer unambiguous compounds (`之后`, `里面`, `头发`) so `OpenCC (s2twp)` converts accurately.
2. Keep `CN_SC_TRANS` and `TW_OVERRIDE_MAP` separate in the build script.

---

## 7. Automated Validation Assertions

Before outputting `chinese.tra`, the build script must assert:
1. Every translated value preserves the exact leading `&NNN ` prefix of its `orig` key (if present).
2. Every `$HERONAME` in `orig` is present in `trans`.
3. Every `<...>` entry in `orig` starts with `<` and ends with `>` in `trans`.
4. No `trans` contains ` [ ` or `[ ` or ` [` (spaces adjacent to `[`).
5. Every `[`-split line segment (excluding `&NNN `) has length <= 24 characters (warn or fail if exceeded).
6. Output entry count matches `JP_TRANS` target coverage with zero Korean fallback strings in demo scope.
