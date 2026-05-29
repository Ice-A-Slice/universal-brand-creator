# Tier: Strong

**For:** Scale-up, established B2B SaaS, AI-first product, mid-size company, agency with multiple practice areas. The user expects a *system* — not just documents, but rules that other AIs and other people will follow.

**Output:** A `brand-os/` folder with 7–10 files.

**Interview:** 60–90 minutes total. Almost always split across two sittings: foundation in session 1, system layer in session 2.

**Total words:** 6000–12000 across all files.

---

## Schema sections used

All eight sections at full depth. No skips.

| Section | Status |
|---|---|
| 1. Identity | **Full** |
| 2. Personality | **Full** (axes + archetype + anti-hire) |
| 3. Audience | **Full** (primary, anti, trigger event, fear, trust) |
| 4. Visual Direction | **Full** (incl. UI density, layout, motion) |
| 5. Communication / Voice | **Full** (incl. sentence rhythm, 3+ situational examples, 15+ forbidden) |
| 6. AI Layer | **Full** (system prompt, 5+ pairs, validation checklist, refuse-topics) |
| 7. System Level | **Full** (decision rights, update cadence) |
| 8. Deliverables | **Full** (each enabled deliverable becomes a stub) |

---

## Session plan

Strong tier almost never works in one sitting. Propose this structure at the end of Phase 2:

> "Det här är ett större jobb. Jag föreslår två sessioner:
>
> **Session 1 (idag, ~45 min):** Foundation — Identity, Personality, Audience, Voice. Vi skriver `thebrand.md` och `voice.md`.
>
> **Session 2 (när du har tid, ~45 min):** System — Visual depth, AI-rules, Motion, System level, Deliverables. Vi skriver de återstående filerna.
>
> Mellan sessionerna kan du leva med Foundation och se om något känns fel. Då justerar vi innan vi bygger ovanpå. Funkar det?"

If the user wants to do everything in one go, fine — but warn them that quality drops after ~90 min.

---

## Session 1 — Foundation

### Block A: Identity (10 min)

Full Section 1. Probe etymology. Probe "why now." Don't accept generic mission — quote the schema example back if needed.

### Block B: Personality (15 min)

Full Section 2 including anti-hire. Walk through archetypes (`archetypes.md`) — pick primary + secondary. Force commitments on each axis.

### Block C: Audience (10 min)

Full Section 3. Push hard on trigger event. Ask for *one named persona* (a real or composite person, named, with job title and life situation).

### Block D: Voice (10 min)

Full Section 5. Demand 15+ forbidden entries with reasons. Demand the three situational examples (apology, announcement, no) drafted live in the interview. These become anchor examples for `voice.md`.

### Write Session 1 output

- `brand-os/thebrand.md` — Identity + Personality summary + the named persona + link/pointer to other files
- `brand-os/voice.md` — Full voice document

Pause. Suggest a 24–48h gap before Session 2.

---

## Session 2 — System

### Block E: Visual (15 min)

Full Section 4. Get cultural references for typography (era, region, designer if known). Get color *psychology* not just hex codes. Get motion register. Get layout philosophy. Get UI density stance.

### Block F: AI Layer (15 min)

Full Section 6. Demand:
- 5+ good/bad pairs
- Validation checklist (5–8 yes/no items a human can run pre-publish)
- 3+ refuse-and-escalate topics
- A starting system prompt scaffold (use `assets/prompts/ai-rules-boilerplate.md`)

### Block G: System Level + Deliverables (10 min)

Section 7: confirm no sub-brands (if there are, you're in Holding territory — stop and reconfirm tier). Set decision rights: who approves brand exceptions, who updates the OS, on what cadence.

Section 8: walk the full deliverables checklist. For each "yes," briefly note priority and any known constraint.

### Write Session 2 output

- `brand-os/visual.md` — Full visual document
- `brand-os/motion.md` — Motion principles (animation curves, durations, when motion is used, when it isn't)
- `brand-os/ai-rules.md` — Full AI layer
- `brand-os/system.md` — Decision rights, update cadence, change log header
- `brand-os/social.md` — Per-platform tone adjustments and templates *(only if social is in Deliverables)*
- `brand-os/_deliverables.md` — Prioritized list with stubs

Update `brand-os/thebrand.md` to be a proper index pointing at all the above.

---

## Pushback rules

Pushback on Strong is non-negotiable. Be the strict editor.

- **Personality without commitment** → don't write the doc until commitments exist
- **Audience without trigger event and named persona** → keep asking
- **Visual without cultural reference** → quote the schema generic example back ("Modern, clean..." is the failure mode)
- **Voice with fewer than 15 forbidden entries** → keep prompting from `voice-patterns.md`
- **AI rules without good/bad pairs** → write a quick example yourself ("would this be on brand?") and ask the user to judge

If the user resists pushback consistently, gently note: "Vi kan ta det här i ett enklare format om du vill. Strong-tier kostar tid att göra rätt — det är därför den ger mer värde."

---

## Output structure summary

```
brand-os/
├── thebrand.md      # Index + Identity + Personality + named persona
├── voice.md         # Full tone of voice
├── visual.md        # Typography, color, image, layout, UI density
├── motion.md        # Motion principles
├── ai-rules.md      # AI system prompt + good/bad + validation + refuse topics
├── system.md        # Decision rights, update cadence
├── social.md        # Optional — per-platform adjustments
└── _deliverables.md # Prioritized next-to-make
```

Use templates in `assets/output-templates/strong/`.

---

## Strong-specific anti-patterns

- Don't add `governance.md` or `sub-brands/` — those are Holding-tier indicators. If they come up, stop and reconfirm tier.
- Don't make `thebrand.md` a dumping ground. It's an index + the brand's essential character. Detail lives in the specialized files.
- Don't try to ship all of Strong in one session. The output quality is dramatically better with the gap.
- Don't write more than 12000 words total. If you're approaching that, you're padding.

---

## Closing message to user (template)

> "Klart. Brand OS:en ligger i `brand-os/`. Filerna:
>
> [list with one-line descriptions]
>
> Tre saker jag rekommenderar i ordning:
>
> 1. **Idag:** Läs `voice.md` och `ai-rules.md`. Kör en av era befintliga AI-prompts med systemprompten i `ai-rules.md` framför — se hur output ändras.
> 2. **Denna vecka:** Dela `brand-os/` med teamet. Be om en runda fältfeedback från någon som faktiskt skriver kundkommunikation dagligen.
> 3. **Denna månad:** Sätt en kvartalsvis review-cadence i `system.md`. Brand-OS:en måste åldras med er — annars börjar den ljuga om er om 18 månader."
