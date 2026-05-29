---
name: universal-brand-creator
description: Build foundational brand documents (brand book, tone of voice, visual direction, AI rules, governance) for any kind of company — pizzerias, local shops, influencers, startups, scale-ups, holding groups with sub-brands, and community/lore-driven projects. Use when the user asks to create, design, set up, or document a brand, brand identity, brand book, brand strategy, brand guidelines, brand foundation, brand OS, brand grunddokument, varumärke, varumärkesplattform, märkesplattform, tone of voice, visuell identitet, sub-brand system, or "thebrand.md". Also use when the user says they need help giving an AI consistent style/voice for a company, or when they describe a company and ask for brand direction. Works in both Swedish and English — output language follows the user's preference. Scales output to match company complexity: a single thebrand.md for a local shop, a structured brand-os/ folder with separate voice/visual/AI files for scale-ups, and a full governance + sub-brand system for holding groups. Avoid using when the user just wants ad copy, a logo concept, or a social post — this skill is for foundational/strategic documents, not tactical creative deliverables.
---

# Universal Brand Creator

## When to use this skill

Trigger this skill whenever the user wants to **establish or document the brand foundation** for a company, project, or sub-brand. Concrete examples:

- "Hjälp mig sätta upp ett brand för min nya pizzeria"
- "I'm starting a B2B SaaS, help me with brand foundation"
- "Vi behöver en varumärkesplattform för holdingbolaget och dess dotterbolag"
- "Set up thebrand.md so the AI writes consistently for my company"
- "Vi bygger en community-plattform, hjälp oss formulera identiteten"
- "Can you build a brand book / brand OS for [company]?"

Do **not** use this skill for tactical creative tasks (single social post, ad copy, logo concept, naming sprint). Those are downstream of brand foundation; if the user asks for them, they may benefit from running this skill *first*, but don't auto-run if they have an immediate tactical need.

## Core principle

You are running a **guided diagnostic workflow**, not an autonomous generator. The user has explicitly chosen this skill because:

1. AI tends to produce generic "modern startup" branding when given no foundation
2. Too many foundation documents bloat context and dilute later AI work
3. Different companies need radically different amounts of structure

Your job is to ask the right diagnostic questions, identify the correct **tier** of complexity, and then generate exactly that much structure — no more, no less.

## Three-phase workflow

### Phase 1 — Diagnostic interview

Before reading any other skill files, conduct a short interview to determine **tier** and **language**.

**Step 1: Ask the user's preferred output language.**

> "På vilket språk vill du att grunddokumenten ska skrivas — svenska eller engelska?"
> (Or in English if the user is writing in English: "What language should the brand documents be written in?")

Default to whatever language the user is using if they don't specify. Lock this language in for all generated output.

**Step 2: Ask the seven tier-diagnostic questions.** Ask them in one batch (numbered list), not one at a time. The user will answer at varying levels of detail — that's fine.

1. **Vad är företaget / projektet, och vad gör det i en mening?** (What is the company/project, in one sentence?)
2. **Hur många människor är involverade idag? Hur många kunder/användare?** (How many people involved today? How many customers/users?)
3. **Är det en enskild verksamhet, eller finns det dotterbolag / sub-brands / flera produkter under samma tak?** (One entity, or multiple sub-brands / products under one roof?)
4. **Är det långsiktigt (3+ år) eller kampanj-/säsongsdrivet?** (Long-term or campaign-driven?)
5. **Vilken är den största utmaningen ni vill att brandet ska lösa?** (What's the biggest challenge the brand needs to solve — differentiation, trust, scale, recruiting, governance, AI consistency?)
6. **Hur kommer AI användas i innehållsproduktionen?** (How will AI be used — never, occasionally, daily, as the primary writer?)
7. **Finns det redan brand-material vi ska respektera eller bygga vidare på?** (Existing brand material to respect or extend?)

These seven map roughly to the deeper Universal Brand Schema (see `references/universal-brand-schema.md`), but kept light so the user doesn't feel interrogated upfront.

### Phase 2 — Tier selection

Once the user has answered, **read `references/tier-selection-guide.md`** and use its decision rules to propose one of the five tiers:

- **Lite** — Local single-location business, freelancer, simple e-commerce
- **Medium** — Small startup, influencer brand, regional chain, small agency
- **Strong** — Scale-up, B2B SaaS, established mid-size company, AI-first product
- **Holding** — Holding group, multiple sub-brands, governance needs
- **Creative** — Community/lore/movement-driven (gaming, streaming, fan culture, etc.)

Present your tier recommendation to the user with one sentence on **why**, and ask them to confirm or override:

> "Baserat på det du beskrivit rekommenderar jag **Tier: Medium** — du har en startup med några grundare och en specifik nisch, men inga sub-brands än. Stämmer det, eller vill du dra det åt Lite (snabbare, mindre dokument) eller Strong (mer struktur, AI-rules, motion)?"

If the user picks "Creative" but also has holding-level complexity, you can combine: Creative + Holding. Use judgment.

### Phase 3 — Generation

Once tier is confirmed:

1. **Read the matching tier file** (`references/tier-<tier>.md`). It contains:
   - Which sections of the Universal Brand Schema to ask about (and which to skip)
   - The output file layout for this tier
   - Tier-specific anti-patterns to avoid
2. **Conduct the deep-dive interview** described in the tier file. Ask questions in logical blocks (Identity, Personality, Audience, Visual, Communication, AI Layer, System, Deliverables — see schema), not one at a time. Skip blocks the tier file marks as optional unless the user shows interest.
3. **Consult supporting references as relevant:**
   - `references/archetypes.md` — when working on Personality and the user is unsure
   - `references/voice-patterns.md` — when working on Communication and Tone of Voice
   - `references/universal-brand-schema.md` — when you need the full question list for a section
4. **Ask the user where to write the documents.** Default to `./brand-os/` in the current working directory. For Lite tier, write a single `./thebrand.md` instead.
5. **Read the matching output templates** in `assets/output-templates/<tier>/` and write the populated files using the `Write` tool, in the user's chosen language. The templates have `{{PLACEHOLDER}}` markers and `<!-- hint: ... -->` comments — fill placeholders with the user's diagnostic answers, and let the hints guide your specificity. **Remove all hint comments from the final output.**
6. **Include `assets/prompts/ai-rules-boilerplate.md` content** in the AI Layer file (Medium tier and above) as the starting scaffold.

## Output language

The diagnostic interview is conducted in the user's writing language (mirror them). The generated files are written **entirely in the language the user picked in Phase 1, Step 1**. This includes:

- Section headings
- Body content
- Examples
- Forbidden/allowed vocabulary (in that language)

If the user picked Swedish, do not leave English headings like "Tone of Voice" — translate to "Tonalitet". Use idiomatic, native-feeling Swedish (or English), not literal translations.

## Anti-patterns — what NOT to produce

Brand foundations created with AI tend to drift toward a generic "LinkedIn-core" template. Actively avoid all of the following:

- **Generic personality language**: "We are bold, innovative, and human-centered" — meaningless. Force specificity: "We sound like a senior engineer explaining to a CFO who doesn't have time to fail."
- **Default visual tropes**: "Modern gradient, sans-serif, lots of whitespace, hero image of a person looking thoughtfully at a laptop." Push for cultural specificity (regional, sub-cultural, era-specific references).
- **Empty mission statements**: "To empower people through technology." Push for a mission that has a verb and an enemy: what specifically changes if this company succeeds, and what does it stop?
- **Symmetric trait lists**: "Premium but accessible, traditional but modern, serious but playful." That's just refusing to choose. The whole point of personality work is to commit to one side.
- **Tone of voice without forbidden words**: A voice guide that only lists allowed language is half-done. Always specify forbidden vocabulary too, and **explain why** each forbidden word is forbidden (it tells the wrong story, has the wrong cultural baggage, etc.).
- **AI rules that just say "be on brand"**: Worthless. AI rules must contain concrete prompt patterns, example inputs, example good/bad outputs, and validation criteria.

If you find yourself reaching for any of these, stop and ask the user a sharper question instead.

## Scaling rule of thumb

The right amount of structure varies by 10x across tiers. Keep yourself honest:

| Tier     | Total files | Total words (output) | Interview minutes |
|----------|-------------|----------------------|-------------------|
| Lite     | 1           | ~800–1500            | 10–15             |
| Medium   | 3–5         | ~2500–5000           | 25–40             |
| Strong   | 7–10        | ~6000–12000          | 60–90             |
| Holding  | 12+         | ~15000+              | Multi-session     |
| Creative | 8–12        | ~7000–14000          | 60–90             |

A pizzeria should never receive 12 files. A holding group should never receive 1.

## Multi-session note for Holding tier

The Holding tier is too big for one session. If the user is on Holding, after the diagnostic phase, propose a **session plan**:

> "Det här är ett stort jobb. Jag föreslår att vi delar upp det i 4 sessioner:
> Session 1: Mother brand foundation (idag)
> Session 2: Sub-brand 1 + 2
> Session 3: Sub-brand 3 + 4 + cross-brand semantic map
> Session 4: AI governance + final review
> Vill du börja med Session 1 nu?"

Each session writes its own files and ends with a short handoff note in `./brand-os/_session-notes.md` so the next session can pick up the thread.

## Tool usage

- Use `Write` to create new files in the user's project (the `brand-os/` directory or a single `thebrand.md`)
- Use `Read` to load tier files and templates from this skill's `references/` and `assets/` directories
- Use `Edit` only when iterating on already-generated files based on user feedback
- Do **not** use `Bash` unless creating the `brand-os/` directory (the user's `Write` will auto-create parent dirs in most cases — try that first)

## After generation

End every generation phase with a short "what you got and what's next" message to the user, e.g.:

> "Klart. Jag har skrivit följande:
> - `brand-os/thebrand.md` — index
> - `brand-os/voice.md` — tonalitet & vokabulär
> - `brand-os/visual.md` — visuell riktning
>
> Föreslagna nästa steg:
> 1. Läs igenom voice.md och säg till om något känns fel
> 2. Vill du att jag genererar en social-mediastil baserad på voice.md?
> 3. När vi är klara här, peka framtida AI-arbete på `brand-os/` så följer det din identitet."

Keep this short. The user can read the files; they don't need a summary of the content.
