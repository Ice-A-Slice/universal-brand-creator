# Tier Selection Guide

Use this file in Phase 2 of the workflow, after the user has answered the seven diagnostic questions.

The goal is to confidently propose one of five tiers — **Lite**, **Medium**, **Strong**, **Holding**, **Creative** — with a short *why*. The user can override; you should not silently downgrade or upgrade.

---

## Decision tree (apply in order)

### Step 1: Holding check

If the user mentions **any** of the following, propose **Holding**:

- "Holdingbolag", "moderbolag", "koncern", "dotterbolag"
- More than one company name they're responsible for
- Multiple distinct products/services each with their own audience
- Sub-brands with their own teams
- "Vi behöver governance" or stakeholder approval workflows
- Multiple founders/owners with different agendas

→ Tier: **Holding**. Stop here.

### Step 2: Creative check

If the holding check failed but the user mentions **any** of the following, propose **Creative**:

- Community, movement, fandom, "rörelse", "kollektiv"
- Lore, world-building, characters, personas as part of the brand
- Sub-brands that are *playful and lore-driven*, not commercial divisions
- Gaming, streaming, fan culture, esports, music scene
- "Inte fokus på pengar / commercial — fokus på gemenskap"
- The user describes the brand as a *vibe* or *scene* more than a *business*

→ Tier: **Creative**. Stop here.

(Special case: a holding group whose sub-brands are *creative* in this sense — propose **Creative + Holding hybrid**. Tell the user you'll layer the two: Holding's governance with Creative's lore approach.)

### Step 3: Scale check

If neither Holding nor Creative applies, evaluate company scale:

| Signal | Score |
|---|---|
| Solo founder / 1–2 people | 0 |
| 3–10 people | 1 |
| 11–50 people | 2 |
| 50+ people | 3 |
| Single location, single product | 0 |
| Single location, multiple products OR multiple locations, single product | 1 |
| Multiple locations + multiple products (still one brand) | 2 |
| B2B SaaS or platform with API/developer audience | +1 |
| Heavy AI usage planned (AI as primary writer) | +1 |
| Long-term (3+ years) vs. campaign | +1 if long-term, 0 if campaign |
| Regulated industry (finance, health, legal) | +1 |

**Sum the score** and map:

- **0–1** → **Lite**
- **2–3** → **Medium**
- **4+** → **Strong**

### Step 4: Sanity check

Override the score in two cases:

1. **User explicitly wants minimal** — "Jag vill bara ha en enkel grund." → Drop one tier (Strong → Medium, Medium → Lite).
2. **User explicitly wants comprehensive** — "Vi vill ha det riktigt strukturerat från början." → Bump one tier (Lite → Medium, Medium → Strong).

Do not override more than one tier in either direction without telling the user *why* you're disagreeing with their scale.

---

## Tier descriptions for user confirmation

When you present the tier to the user, use a one-sentence summary like:

- **Lite**: "Ett enda samlat dokument (`thebrand.md`) med tonalitet, färger, några regler och en social-mall. ~10–15 min input."
- **Medium**: "En `brand-os/`-mapp med 3–5 filer: brand book, tonalitet, visuell riktning, plus ett enkelt AI-lager. ~30 min input."
- **Strong**: "En `brand-os/`-mapp med 7–10 filer inklusive separata AI-rules, social, motion, system. ~60–90 min input — ofta över två sittningar."
- **Holding**: "Ett komplett system: mother brand, sub-brands, governance, semantisk karta, AI-regler. Flera sessioner."
- **Creative**: "En Strong-bas plus lore-dokument, kollektiv-röst och sub-brand-personor. ~60–90 min input."

Always end with: **"Stämmer det? Vill du dra det åt en enklare eller mer omfattande nivå?"**

---

## Common ambiguous cases

### "Pizzeria som vill växa till en kedja"

Currently one location → Lite. But the user has growth ambition → Medium. Propose Medium with explicit note: "Jag drar det till Medium så att vi sätter en grund som håller för 5–10 platser, inte bara den första."

### "Influencer som börjar bygga business"

Single-person → score 0. But influencer brand often = strong personality + multi-platform → Medium. Influencer with multiple income streams (course + agency + product) → Strong.

### "Startup, 3 personer, men bygger AI-first produkt"

3 people = score 1, AI-first = +1, long-term = +1 → score 3 → Medium. Bump to Strong if the user says AI rules are critical from day one.

### "Konsulthus, 8 personer, B2B"

8 people = score 1, B2B = +1, long-term = +1 → score 3 → Medium. Bump to Strong if they have multiple practice areas that feel like sub-services.

### "Vi är en pizzeria men jag vill skriva med AI varje dag"

Don't upgrade past Medium for a pizzeria just because of AI usage. Propose Lite with an enhanced AI section ("Lite+AI"). If the user pushes, go to Medium. A pizzeria doesn't need 10 documents — but a daily AI workflow needs solid voice + AI rules, and Lite covers both.

---

## Anti-patterns in tier selection

- **Don't propose Strong by default to look thorough.** The whole point of this skill is matching effort to actual need. Over-tiering is just as bad as under-tiering.
- **Don't propose Holding to anyone with two products.** Sub-brands inside Holding tier mean *separately-positioned brands with their own audiences*. Two products under one brand is still one brand.
- **Don't propose Creative to anyone who mentions "community" once.** Creative is for brands whose identity is *primarily* a scene/movement/lore world. A B2B SaaS with a community Slack is still B2B SaaS.
- **Don't silently combine tiers.** If you think someone needs Holding + Creative, say so explicitly and explain why.
