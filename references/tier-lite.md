# Tier: Lite

**For:** Local single-location business, freelancer, simple e-commerce, side project. The user needs *just enough* brand foundation to write consistently and look intentional — nothing more.

**Output:** ONE file, `thebrand.md`, written to the user's project root (or wherever they specify).

**Interview:** 10–15 minutes. Six question blocks. No deep schema dives.

**Total words:** 800–1500.

---

## Schema sections used

| Section | Status |
|---|---|
| 1. Identity | **Required** (light) |
| 2. Personality | **Required** (light — pick sides, no archetypes) |
| 3. Audience | **Required** (one paragraph) |
| 4. Visual Direction | **Required** (typography, color, image style only) |
| 5. Communication / Voice | **Required** (with short forbidden list) |
| 6. AI Layer | **Optional** — include only if user said AI usage is "daily" or "primary writer" |
| 7. System Level | **Skipped** |
| 8. Deliverables | **Required** (one bullet list of "next 3 things to make") |

---

## Interview script (in user's language)

Ask in this order, in **two blocks**. Don't ask one at a time — let the user batch-answer.

### Block A — Identity + Personality (one batch)

1. Vad är företaget och vad gör det i en mening?
2. Var kommer namnet ifrån? (Om det finns en historia)
3. Vad är din mission — vad ska förändras hos kunden efter att de mött er?
4. På varje axel, välj en sida (inte båda):
   - Lugn ↔ Energisk
   - Premium ↔ Folklig
   - Traditionell ↔ Modern
   - Seriös ↔ Lekfull
5. Om brandet vore en person på en middag, vem specifikt skulle det vara? (Inte "professionell och varm" — utan typ "Anders, 47, lågmäld, har starka åsikter, sarkastisk torrhet")

### Block B — Audience + Visual + Voice + Deliverables (one batch)

6. Vem är primärkunden? Var bor de, hur gamla, vad gör de? Vad är ögonblicket de bestämmer sig för att leta efter någon som er?
7. Vilken känsla ska de lämna med efter att ha mött er?
8. Vad ska absolut INTE se ut som er? (Vad är "icke-er" visuellt?)
9. Tre färger eller en färgkänsla? Typsnittsstil (tråkigt klassiskt, lite handgjort, retro, modernt, etc.)?
10. Ge mig en mening som låter exakt som er. Och en mening som låter helt fel.
11. Ord eller fraser som ni vägrar säga? Och varför just dem?
12. Vad ska vi göra härnäst med det här brandet — sajt, social, skyltar, meny, något annat? Top 3 i prioritetsordning.

### Optional Block C — AI Layer (only if AI usage was "daily" or "primary writer")

13. Hur kommer du använda AI? För vad? (Sociala inlägg, mejl, menytexter, kundsvar?)
14. Ge ett exempel på AI-output som skulle få dig att rycka till av obehag.
15. Ge ett exempel på AI-output som skulle få dig att tänka "det här är *vi*."

---

## Pushback rules

Lite tier still has standards. Push back at least once if you see:

- **"Professionell och vänlig"** as personality → ask for a person, not adjectives
- **"Modernt och rent"** as visual → ask what *kind* of modern, from what era/place
- **A mission with no specific outcome** → ask "vad förändras konkret hos kunden?"
- **No forbidden words** → ask for at least 3 with reasons

One pushback per block is the limit. Lite users have small projects; don't grind them.

---

## Output structure

Write a single file (in the user's language) following `assets/output-templates/lite/thebrand.md.tmpl`. The template has these sections:

1. **Vad vi är** (Identity — 2–3 sentences)
2. **Vår personlighet** (Personality — the four axis picks + the "person at the dinner" paragraph)
3. **Vem vi pratar med** (Audience — one paragraph)
4. **Hur vi ser ut** (Visual — typography stance, color stance, image stance — 3 short paragraphs)
5. **Hur vi låter** (Voice — example sentence "låter som oss", example "låter fel", forbidden words list with reasons)
6. **AI-användning** (only if Block C was run — 5–10 line cheat sheet)
7. **Vad vi gör härnäst** (Deliverables — bullet list of top 3 priorities)

Keep it scannable. The whole document should fit on a phone screen scroll.

---

## Lite-specific anti-patterns

- Don't add governance, sub-brand language, or motion principles. The user has one location.
- Don't write a "values" section. Personality covers it. Values sections always go generic.
- Don't include a long brand history unless the user explicitly gave you one.
- Don't write more than ~1500 words. If you're approaching that, you're over-tiering.

---

## Closing message to user (template)

> "Klart. Jag har skrivit `thebrand.md` i din projektmapp. Du kan:
>
> 1. Läsa igenom och säga till om något känns fel — vi justerar direkt.
> 2. Peka framtida AI-prompts på filen (eller klistra in relevanta delar) så följer AI:n din röst.
> 3. När du är redo för nästa steg — sajt, social-mall, meny — säg till så bygger vi vidare från den här grunden."
