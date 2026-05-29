# Tier: Medium

**For:** Small startup, influencer brand, regional chain, small agency, freelancer with multiple income streams. The user needs separated documents so different parts of the team (or different AI tools) can use the relevant slice.

**Output:** A `brand-os/` folder with 3–5 files.

**Interview:** 25–40 minutes. Usually one sitting.

**Total words:** 2500–5000 across all files.

---

## Schema sections used

| Section | Status |
|---|---|
| 1. Identity | **Required** |
| 2. Personality | **Required** (axis picks + the "person at the dinner" + optional archetype) |
| 3. Audience | **Required** (primary + anti-audience) |
| 4. Visual Direction | **Required** (typography, color, image, motion — light, no UI density) |
| 5. Communication / Voice | **Required** (full forbidden list, 3 situational examples: apology, announcement, no) |
| 6. AI Layer | **Required** (minimal — system prompt scaffold + 3 good/bad pairs) |
| 7. System Level | **Light** — one paragraph confirming "no sub-brands, no governance needed, here's our update cadence" |
| 8. Deliverables | **Required** (prioritized list, 5–7 items) |

---

## Interview script

Ask in **three blocks**, with pauses between. Each block ~5–10 minutes of input.

### Block A — Identity + Personality (10 min)

Run all of Section 1 (Identity) and Section 2 (Personality) from `universal-brand-schema.md`. Skip "anti-hire" question unless team feels relevant. Offer archetype walkthrough if user is stuck — see `archetypes.md`.

### Block B — Audience + Voice (10 min)

Run all of Section 3 (Audience) including anti-audience. Run all of Section 5 (Voice) including the three situational examples (apology, announcement, no).

Special instruction for the forbidden list: ask the user to write at least 8 entries, with *why* each one is forbidden. If they can only think of 3, prime them by reading `voice-patterns.md` for common AI-generic vocabulary and asking "do any of these feel wrong for you?"

### Block C — Visual + AI Layer + Deliverables (10 min)

Run Section 4 (Visual) but skip UI density and layout philosophy. Focus on typography, color, image style, motion register.

Run Section 6 (AI Layer) with the minimal version: how AI is used, one cringe example, one proud example, anything to never say.

Run Section 8 (Deliverables) — ask for the top 5–7 things to be made next.

---

## Pushback rules

Medium tier deserves real pushback. Expect at least one round of revision per block:

- If Personality is symmetric ("bold yet humble") → reject and ask for picks
- If Audience could describe a competitor → ask for trigger event and what they currently trust
- If Visual is "modern and clean" → ask for cultural reference, era, region
- If Voice has no forbidden list → don't let the user past this block until there are 8+ entries
- If AI Layer is "be on-brand" → demand concrete cringe/proud examples

---

## Output structure

Write the following files to `./brand-os/`:

1. **`brand-os/thebrand.md`** — Index + Identity + Personality + Audience. The "front page" of the brand OS.
2. **`brand-os/voice.md`** — Full tone of voice: register, rhythm, humor, allowed/forbidden vocabulary, situational examples.
3. **`brand-os/visual.md`** — Typography, color, image style, motion register. Light on UI/layout.
4. **`brand-os/ai-rules.md`** — System-prompt scaffold + good/bad pairs + never-say list + escalate-list. Start from `assets/prompts/ai-rules-boilerplate.md`.
5. **`brand-os/_deliverables.md`** *(optional, can be folded into `thebrand.md` if short)* — Prioritized next-to-make list.

Use templates in `assets/output-templates/medium/`.

---

## Medium-specific anti-patterns

- Don't add `governance.md`, `sub-brands/`, or `semantic-map.md`. Those are Holding-tier.
- Don't write a `motion.md` — motion is a paragraph in `visual.md` for this tier.
- Don't write more than 5 files. If you feel an urge for a 6th, ask the user if they want to upgrade to Strong.
- Don't write a 3000-word `thebrand.md`. The index file should be 600–1000 words.

---

## Closing message to user (template)

> "Klart. Jag har skrivit följande till `brand-os/`:
> - `thebrand.md` — vad ni är, hur ni känns, vem ni pratar med
> - `voice.md` — hur ni låter, fasta regler
> - `visual.md` — typografi, färg, bild, motion
> - `ai-rules.md` — så AI håller sig på er linje
>
> Nästa steg jag rekommenderar:
> 1. Läs igenom `voice.md` och `ai-rules.md` först — det är de som direkt ändrar hur AI:n skriver för er.
> 2. När ni gör en ny sajt eller social-mall, peka designern (eller AI:n) på `brand-os/`.
> 3. Sätt en kvartalsvis check: läs igenom `thebrand.md` och se om något har drivit. Brand-OS är inte statisk — den åldras."
