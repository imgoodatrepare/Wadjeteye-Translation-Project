**English (Main)** | [한국어 (Korean)](../lang/ko/legacy/TRANSLATION_GUIDE.md) | [Technical Guide](TECHNICAL_GUIDE.md)

# *The Blackwell Legacy*: Translation & Voice Guide

> [!NOTE]
> Follow the [Pre-Translation Protocol](../guide/pre-translation-protocol.md) before drafting lines. AI outputs must be treated as assistive drafts requiring human review and in-game QA.

---

## 1. Narrative Core & Atmosphere
- **From Isolation to Connection**: Rosangela "Rosa" Blackwell—an introverted, headache-ridden freelance book reviewer in New York—inherits her late aunt Lauren's burden as a spirit medium ("Bestower") after Lauren dies following a 20-year coma at Bellevue Hospital. Paired unwillingly with 1930s spirit guide Joey Mallone, Rosa gradually learns to listen to stranded ghosts and confront the grief she had shut out.
- **Tonal Balance**: Quiet, melancholic New York urban mystery balanced against Rosa's dry self-deprecation and Joey's brisk, cynical 1930s banter.

---

## 2. Character Voice & Register Matrix

| Character | Base Register | Relationship & Tone Rules |
| :--- | :--- | :--- |
| **Rosangela "Rosa" Blackwell** | **Dual Register (Polite vs. Casual)** | - **Strangers, interviewees, doctors (Alli, Kelly, Dr. Quentin)**: Hesitant, polite, slightly awkward (*"Excuse me..."*, *"If you don't mind..."*).<br>- **Neighbor Nishanthi**: Warm, appreciative, mildly flustered politeness.<br>- **Joey Mallone**: Shifts from terrified/guarded to sharp, snappy casual banter as they become reluctant partners.<br>- **Stranded Ghosts (Susan)**: Gentle, empathetic, reassuring.<br>- **Monologues / Examine**: Dry, cynical journalist self-talk. |
| **Joey Mallone** | **1930s New Yorker Banter (Casual)** | - Fast-talking, streetwise, sarcastic Depression-era cynic.<br>- **Addressing Rosa**: Consistently uses **`Sweetheart`** / **`Kid`** (never romantic—use natural teasing/protective equivalents; e.g., Korean *아가씨* / *꼬맹이*).<br>- **Stranded Ghosts**: Drops the jokes; becomes calm, steady, and firm.<br>- **Antagonists (The Deacon)**: Cold, biting mockery.<br>- **Avoid**: Overly formal deference to Rosa or modern internet slang. |
| **Susan Lee** *(Ghost)* | **Trembling, Panic-Stricken** | - NYU student in denial about her own death, overwhelmed by guilt and the whispering voice in her head. Keep pauses (`...`) and breathless phrasing intact. |
| **Adrian Sterling** *(Ghost)* | **Melancholic, Artistic, Bitter** | - Promising art student deceived by The Deacon. Thoughtful, haunted, self-reproachful tone. |
| **Alli Rossi & Kelly Sharwit** | **Modern 20s College Speech** | - **Alli**: Emotional, guilt-ridden, tearful, slightly erratic.<br>- **Kelly**: Cold, defensive, blunt realist trying to stay out of trouble. |
| **Nishanthi Sharma** | **Warm Neighborly Politeness** | - Cheerful neighbor across the hall (owner of dog **Mims**); genuinely caring, slightly nosy big-sister energy. |
| **Dr. Quentin (Doc)** | **Clinical, Weary Professionalism** | - Bellevue Hospital psychiatrist who treated Lauren for 20 years. Calm, procedural, quietly sympathetic. |
| **Campus/Park Guard** | **Grumpy, Rule-Bound** | - Tired New York security guard; terse, dismissive, strictly by-the-book until persuaded. |
| **Jim Burdo** *(Temp Doorman)* | **Snarky Teenager (Not an Old Man!)** | - **Teenage** union-strike replacement doorman smoking out front. Cocky and sarcastic toward adults, yet still a teenager—**never** translate him as an elderly caretaker or archaic elder. |
| **The Deacon** *(Antagonist)* | **Hypocritical Cleric → Cruel Tyrant** | - Begins with gentle, pious pastoral warmth to lure lonely souls, then snaps into cold, archaic cruelty once unmasked. |

---

## 3. Locked Glossary

| Source Term | Meaning / Localization Rule | Notes |
| :--- | :--- | :--- |
| **Bestower** | Spirit medium / guide of the Blackwell bloodline | Keep consistent across series |
| **Ties** | Unfinished earthly attachments binding a ghost | Key lore concept |
| **Spook** | Dismissive slang for an ordinary ghost | Joey's habitual term |
| **Sweetheart / Kid** | Joey's signature address for Rosa | Teasing/protective, never literal "lover" |
| **R.A. (Resident Assistant)** | Dormitory **student advisor / assistant** | Do **not** mistranslate as adult dormitory warden/matron (`R.A.'s door`, Adrian clues) |
| **Deacon** | Both character alias and church deacon role | Preserve clerical nuance in Alli's clue explanation |
| **Mims** | Nishanthi's dog | Proper name |

---

## 4. Tricky Dialogues & High-Risk Pitfalls (Clean-Room Examples)

1. **Age Misidentification (`Jim Burdo`)**:
   - Reading lines out of context makes Jim sound like a gruff older building superintendent, but he is a **teenager** filling in during a doorman strike.
   - *Example*: `&7 Jeez, where have YOU been?` / `&39 You really don't get out much, do you?` → Keep it as a cocky teenager's sarcastic quip, not elderly/archaic speech.
2. **Interrogation Line-Shift Trap (Kelly / Adrian `JoAnn` branch)**:
   - Short back-and-forth responses (`&46`–`&50`) can easily shift by one line during batch alignment:
     - `&46 As I said, I wouldn't know.`
     - `&47 All I know is that JoAnn's roommate, Kelly, never complained.`
     - `&48 But since Kelly rarely spent the night in the room, that's not surprising.`
     - `&49 No. It's not my place to ask.`
     - `&50 I don't think she had any problems.`
   - Always verify 1:1 against `&ID` voice tags.
3. **Tooltip Length Limit (`320×240`)**:
   - Notebook hover clue descriptions must fit within the expanded **`175×70px`** tooltip box (≤ 5 lines). Keep clue hints concise without dropping puzzle information.
4. **Voice Tag & Whitespace Parity**:
   - Preserve leading `&N ` voice tags (including the trailing space) and any trailing spaces on source `.tra` keys.
