**English (Main)** | [한국어 (Korean)](../lang/ko/convergence/TRANSLATION_GUIDE.md) | [Technical Guide](TECHNICAL_GUIDE.md)

# *The Blackwell Convergence*: Translation & Voice Guide

> [!NOTE]
> Follow the [Pre-Translation Protocol](../guide/pre-translation-protocol.md) before drafting lines. AI outputs must be treated as assistive drafts requiring human review and in-game QA.

---

## 1. Narrative Core & Atmosphere
- **6 Months After *Legacy***: Set six months after *The Blackwell Legacy*, Rosa and Joey now operate as an established spirit-detective duo in New York. The investigation connects a suicidal businessman ghost, a Park Gallery tragedy, an indie film actor's ghost, and the shadowy **Meltzer Foundation**—ultimately uncovering the identity of **The Countess** introduced in *Unbound* (1973) and rescuing trapped literary ghosts (**Joe Gould** and **Joseph Mitchell**) in Limbo.
- **Tonal Balance**: Rosa is more poised and investigative than in *Legacy*, while Joey keeps his 1930s cynicism—testing their bond when Joey is temporarily endangered near the climax.

---

## 2. Character Voice & Register Matrix

| Character | Base Register | Relationship & Tone Rules |
| :--- | :--- | :--- |
| **Rosangela "Rosa" Blackwell** | **Poised Polite vs. Snappy Casual** | - **External interviews / clients**: Calm, attentive, polite.<br>- **Joey Mallone**: Sharp, unhesitating casual banter.<br>- **Stranded Ghosts**: Empathetic, steady reassurance. |
| **Joey Mallone** | **1930s New Yorker Banter (Casual)** | - Sarcastic, streetwise, protective.<br>- **Addressing Rosa**: **`Sweetheart`** / **`Kid`** (teasing/protective, never romantic).<br>- **Madeline**: Equal spirit-guide respect. |
| **Madeline (`cMaddy`)** | **Refined, Elegantly Archaic Polite** | - The Countess's former spirit guide; dignified, sorrowful, treats Rosa and Joey with formal grace. |
| **The Countess (`cCountess`)** | **Fractured, Chilling, Archaic** | - Alternates between fragmented past memories and cold, predatory obsession. |
| **Allen Prentice (`cAllen`)** | **Panicked, Volatile** | - Businessman on the ledge in denial of his fatal fall; defensive, frantic, easily provoked. |
| **Frank Lyons (`cFrank`)** | **Upbeat, Theatrical Actor** | - Good-natured indie actor proud of his craft and fond of his cat; chatty and polite. |
| **Claude Miller (`cClaude`)** | **Drunk, Bitter, Cynical** | - Alcoholic street-turned-gallery painter; sharp, self-deprecating, defensive about his art. |
| **Paul Sterling (`cPaul`)** | **Slick Corporate Polite** | - Meltzer Foundation front-man; smooth, rehearsed venture-capital charm. |
| **Charles Meltzer (`cCharles`)** | **Curt, Cold, Emotionless** | - Terse, flat responses; visibly annoyed by everyone except Paul. |
| **Josie Park (`cPark`)** & **Monique Durand (`cMonique`)** | **Vibrant Gallery Host / Terrified Artist** | - Josie is bubbly and upbeat; Monique is breathless, paranoid, and hunted. |
| **Joseph Mitchell (`cMitchell`)** | **Dignified, Literary Gentleman** | - *The New Yorker* writer; reflective, measured, cultured prose-like poise. |
| **Joe Gould (`cGould`)** | **Eccentric, Grandiloquent Bohemian** | - Harvard-educated Greenwich Village eccentric; chatty, theatrical, passionately rambles about his *Oral History* and seagull translations. |

---

## 3. Locked Glossary

| Source Term | Localization Rule | Notes |
| :--- | :--- | :--- |
| **Bestower / Spirit Guide** | Same as *Legacy* & *Unbound* | Series-wide consistency |
| **The Countess / The Dark Lady** | Distinct titles (*백작부인* / *어둠의 여인*) | Keep both epithets consistent |
| **Meltzer Foundation / Lazarus Technologies** | Organization names | Match Oogle search keywords |
| **Park Gallery / Minetta Tavern** | Locations | Match map unlock popups & Oogle |
| **Water Under the Bridge** | Film title (*다리 아래 흐르는 물*) | Frank Lyons's final indie film |
| **Oral History of Our Time** | Joe Gould's magnum opus | Keep exact phrasing across dialogues & notes |
| **Oview** | Rosa's smartphone/search device | Match Bmail/Oogle UI |

---

## 4. Tricky Dialogues & High-Risk Pitfalls (Clean-Room Examples)

1. **Context-Dependent Short Replies (`Nothing. Yet.` / `No. I'm not.`)**:
   - In scenes inspecting something not yet visible (`&18 Nothing. Yet.`), verify whether the speaker means *"I'm not doing anything"* vs. *"I don't see anything yet"* from the room context.
   - Elliptical negatives like `&183 No. I'm not.` (answering *"You're not really my wife, are you?"*) or `&136 No, I'm not.` can distort into *"I'm nothing"* or *"I don't do that"* if translated without the preceding question.
2. **Name Spelling & Register Separation (`Allen` vs. 1920s–30s Cast)**:
   - Lock **Allen Prentice / Allen Liken** spelling and keep Allen's polite speech separate from 1920s–30s characters (`Joe Gould`, `Frank Lyons`, `Bart`), who intentionally use older/period speech. Keep Joey's address toward Allen consistent (`자네` in Korean, not alternating between `당신`/`너`).
3. **Sarcastic Praise (`The Park Gallery`)**:
   - `&939 Man, she's clever. I bet she came up with that all by herself.` is Joey mocking Josie Park for naming the gallery after her own surname—avoid flat, literal praise.
4. **Combined `Title[[Description` & Search Keyword Sync**:
   - Ensure every clue title, `New location:` popup, Bmail login credential, and Oogle search term uses identical localized spelling.
5. **Voice Tag & `trac` Formatting Parity**:
   - Preserve leading `&N ` tags, `[` / `[[` markers, and trailing whitespace—and never leave stray blank lines in `.trs`.
