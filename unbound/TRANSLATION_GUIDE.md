**English (Main)** | [한국어 (Korean)](../lang/ko/unbound/TRANSLATION_GUIDE.md) | [Technical Guide](TECHNICAL_GUIDE.md)

# *The Blackwell Unbound*: Translation & Voice Guide

> [!NOTE]
> Follow the [Pre-Translation Protocol](../guide/pre-translation-protocol.md) before drafting lines. AI outputs must be treated as assistive drafts requiring human review and in-game QA.

---

## 1. Narrative Core & Atmosphere
- **1973 Prequel (Lauren Blackwell)**: Set 33 years before *The Blackwell Legacy*, this chapter follows Rosa's aunt **Lauren Blackwell**—a chain-smoking, sharp-tongued Bestower in 1973 Manhattan—and **Joey Mallone**, who has already worked with Lauren for years (after serving Lauren's mother Jocelyn).
- **Tonal Contrast**: Unlike Rosa's shy, hesitant politeness in *Legacy*, Lauren is fearless, dry, and blunt. Her relationship with Joey is an experienced, battle-tested partnership full of rapid-fire comebacks—yet shadowed by Lauren's growing nightmares, headaches, and fear of ending up institutionalized like her mother.
- **Foreshadowing**: Dictaphone recordings (`Dlauren`) include subtle foreshadowing of *Legacy* (such as a hospital room vision of a young Chinese girl—Susan Lee).

---

## 2. Character Voice & Register Matrix

| Character | Base Register | Relationship & Tone Rules |
| :--- | :--- | :--- |
| **Lauren Blackwell** | **Cool, Blunt, Dry** | - **Joey Mallone**: Fast, casual, no-nonsense banter (*"Shut up, Joey"*, *"Just blow on it"*). Zero hesitation.<br>- **Interviewees / Suspects (Mitchell, Jack, etc.)**: Sharp, detective-like interrogation; firm and direct.<br>- **Hostile Witnesses (Harriet, etc.)**: Refuses to back down; icy, pointed comebacks.<br>- **Stranded Ghosts (Isaac, Mavis, etc.)**: Calm, rational, firm persuasion to face reality and move on.<br>- **Dictaphone Logs (`Dlauren`)**: Weary, matter-of-fact self-recording about cigarettes, headaches, and strange dreams.<br>- **Philosophical Monologues (`Flauren`)**: Detached, world-weary medium perspective. |
| **Joey Mallone (1973)** | **1930s Streetwise Banter (Casual)** | - Veteran partner who knows all of Lauren's flaws and nags her about smoking.<br>- **Addressing Lauren**: Mostly **`Lauren`** or teasing **`Sweetheart`**.<br>- **Harriet / Hostile Figures**: Rough 1930s slang (*"old bat"* → natural sharp equivalent, never stiff literalism).<br>- **Stranded Ghosts**: Empathetic yet firm senior-spirit tone.<br>- **The Countess** *(Antagonist)*: Biting mockery and guarded hostility. |
| **Stranded Ghosts (Isaac, Mavis, etc.)** | **Obsessive / Regretful** | - Keep each ghost's artistic or personal fixation intact (e.g., jazz saxophonist Isaac's pride and unfinished music). |
| **Witnesses & Suspects (Harriet, Jack, Mitchell)** | **Era-Appropriate 1970s NY** | - Distinct social registers: cranky elderly neighbor, slick real-estate/building contacts, guarded musicians. |

---

## 3. Locked Glossary

| Source Term | Meaning / Localization Rule | Notes |
| :--- | :--- | :--- |
| **Bestower** | Spirit medium / guide | Keep consistent with *Legacy* |
| **Dictaphone** | Portable voice recorder | Lauren's nightly audio journal |
| **Old bat** | Grumpy/nasty old woman | Joey's slang for Harriet—avoid stiff literal translation |
| **Dough / Green** | Cash / money | Keep 1930s colloquial feel |
| **Jambalaya Records / Cecil Sharpe / Harriet Sherman / Johnny Ivory's / Seagram Realty** | Phonebook & clue entities | Must match the localized keywords mapped in `PhoneLookUp` and `notes_list` |
| **Site Foreman** *(Room 14 letter)* | Construction site supervisor | Use natural everyday job title (e.g., Korean `현장 소장`, not obscure `현장 십장`) |

---

## 4. Tricky Dialogues & High-Risk Pitfalls (Clean-Room Examples)

1. **Reversed Meaning in Short Banter (`Or maybe not.`)**:
   - In the Roosevelt Island promenade scene after hearing saxophone music, Joey says `"Or maybe not."` as an ironic hint of a twist—do **not** mistranslate it as *"Or maybe it was all for nothing"* (`아니면 말짱 꽝이든가`); keep the simple reversal (*"Or maybe not"* / `아니면, 아닐 수도 있고`).
2. **Lauren vs. Rosa Voice Drift**:
   - Never carry over Rosa's hesitant *"Excuse me..."* speech into Lauren's lines. Lauren confronts people head-on even when polite.
3. **Phonebook & Clue Name Consistency**:
   - Every place/person name appearing in dialogue, `notes_list`, `room14.crm` / `room16.crm` graphics, and `PhoneLookUp` must use the **exact same localized spelling** so players can look up numbers intuitively.
4. **Voice Tag & Whitespace Parity**:
   - Preserve leading `&N ` tags (including trailing space), `[`/`[[` line breaks, and trailing spaces on `.tra` keys.
