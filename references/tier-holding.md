# Tier: Holding

**For:** Holding groups, koncerner, moderbolag with multiple sub-brands, organizations with real governance needs and stakeholder politics. The user is responsible for a *system of brands*, not one brand.

**Output:** A `brand-os/` folder with 12+ files including a `sub-brands/` subdirectory.

**Interview:** Multi-session. Plan for 3–5 sittings.

**Total words:** 15000+.

---

## Session plan

You **must** propose a session plan up front. The user cannot do Holding tier in one shot, and trying to will produce thin work.

> "Det här är ett systembygge, inte ett dokument. Jag föreslår 4 sessioner:
>
> **Session 1: Mother brand foundation** (~60 min, idag) — Identity, Personality, Audience, Voice för moderbolaget.
>
> **Session 2: Visual + AI + System** (~60 min) — Visuell riktning för mother, AI-rules, governance och decision rights.
>
> **Session 3: Sub-brands** (varies — ~45 min per sub-brand) — En sub-brand i taget. Vi följer en lättare struktur per sub-brand och kopplar tillbaka till mother.
>
> **Session 4: Semantic map + final review** (~45 min) — Hur sub-brands relaterar till mother och varandra. Korslänkning och sista granskning.
>
> Vill vi börja med Session 1 nu?"

Adjust session count for the number of sub-brands. 2 sub-brands → 1 session 3. 6 sub-brands → 3 separate session 3s.

Save session progress in `brand-os/_session-notes.md` so future sessions can pick up where you left off.

---

## Schema sections used

All eight sections, full depth, **for the mother brand**. Then a tier-Medium-equivalent depth for each sub-brand, inheriting from the mother.

---

## Session 1: Mother brand foundation

Run blocks A–D from Tier Strong (Identity, Personality, Audience, Voice) — for the *mother brand only*. Treat the holding entity itself as a brand: it has its own identity, audience (often investors, partners, recruits, and the public-facing umbrella), personality, voice.

A common pitfall: users want to skip mother brand work because "the sub-brands are what customers see." Don't let them. The mother brand is what makes the system coherent. Without it, sub-brands drift.

Write:
- `brand-os/thebrand.md` — Mother brand index
- `brand-os/voice.md` — Mother brand voice
- `brand-os/_session-notes.md` — "Session 1 done. Next: visual, AI, governance."

---

## Session 2: Visual + AI + System

Run blocks E–G from Tier Strong for mother brand. Plus:

### Special: Naming and sub-brand architecture

Ask explicitly:

- **Branded house, house of brands, or hybrid?**
  - *Branded house:* sub-brands all carry the mother brand prominently (Google Maps, Google Drive)
  - *House of brands:* sub-brands stand alone with no visible mother (P&G's Tide, Gillette, Pampers)
  - *Hybrid:* mother brand endorses sub-brand visibly but sub-brand has strong own identity (Volkswagen Group → Audi, Porsche)
- **Naming convention:** how are sub-brands named — descriptive ("Acme Insurance"), suggestive ("Lumos"), abstract ("Kappa")?
- **Approval workflow:** when a new sub-brand is proposed, who decides? Board? Founder? Brand council?

Write:
- `brand-os/visual.md`
- `brand-os/motion.md`
- `brand-os/ai-rules.md` (mother — sub-brands will get inheritance rules)
- `brand-os/system.md`
- `brand-os/governance.md` — **new for Holding** — decision rights, approval workflow, sub-brand creation process, exception handling, dispute resolution
- `brand-os/architecture.md` — **new for Holding** — branded house/house of brands stance, naming convention, visual relationship to sub-brands

---

## Session 3: Sub-brands (one per session, or batch if simple)

For each sub-brand, run a tier-Medium-equivalent interview. The shortcut is: many fields *inherit* from mother and only need confirmation.

For each sub-brand, create `brand-os/sub-brands/<sub-brand-slug>/`:

- `thebrand.md` — Sub-brand identity, audience, personality (often distinct from mother), how it relates to mother
- `voice.md` — Sub-brand voice (often a *tonal shift* from mother, not a different language)
- `visual.md` — Sub-brand visual (typography may differ, color usually differs, image style adjusts)
- `ai-rules.md` — Sub-brand AI rules, inheriting mother's never-say list and adding sub-brand specifics

Document the **inheritance rule** at the top of each sub-brand's `thebrand.md`: "This sub-brand inherits voice forbidden list, AI never-say list, and governance from `../../voice.md`, `../../ai-rules.md`, and `../../governance.md`. Anything below overrides or extends."

---

## Session 4: Semantic map + final review

Create `brand-os/semantic-map.md`. This is the document that *only* Holding tier produces. Contents:

- **The vocabulary territory** — what words/concepts the mother brand "owns" in the market, what each sub-brand owns, and where overlaps exist
- **Tension diagram** — where two sub-brands could confuse each other in customer minds, and the rules that prevent it
- **Cross-brand prohibitions** — things sub-brand A cannot say because it would cannibalize sub-brand B
- **Joint communications** — how the mother brand speaks when introducing or co-marketing sub-brands

Then walk the whole `brand-os/` with the user. Read aloud. Adjust drift. Fill gaps that emerged during sub-brand work.

Update `brand-os/_session-notes.md` to "complete" with a list of files and a recommended review cadence.

---

## Output structure summary

```
brand-os/
├── thebrand.md            # Mother brand index
├── voice.md
├── visual.md
├── motion.md
├── ai-rules.md            # Mother AI rules
├── system.md
├── governance.md          # NEW for Holding
├── architecture.md        # NEW for Holding — branded house/house of brands stance
├── semantic-map.md        # NEW for Holding — vocabulary, tension, joint comms
├── _deliverables.md
├── _session-notes.md      # Multi-session handoff
└── sub-brands/
    ├── <sub-brand-1>/
    │   ├── thebrand.md
    │   ├── voice.md
    │   ├── visual.md
    │   └── ai-rules.md
    ├── <sub-brand-2>/
    │   └── ...
    └── ...
```

Use templates in `assets/output-templates/holding/`.

---

## Pushback rules — Holding-specific

- **"We don't need a mother brand, we just have these sub-brands."** → Push back hard. You will produce a `mother-brand-of-air.md` that says "this is the implicit set of values shared by the sub-brands" — but that's a tell that something is unstable.
- **"We'll figure out governance later."** → No. Later means never. Governance is the cheapest thing to do up front and the most expensive thing to retrofit.
- **"All our sub-brands have the same voice."** → Often false. Probe: do they have the same audience? The same trigger event? Usually not. Force differentiation.
- **"Just one sub-brand right now."** → Confirm tier. If truly only one, this might be a Strong-tier project with future-Holding readiness. Use Strong + add a short `architecture.md` section. Don't run full Holding for hypothetical sub-brands.

---

## Closing message after Session 4 (template)

> "Brand OS:en är komplett. Sammanfattning:
>
> - 1 mother brand
> - [N] sub-brands
> - Governance, architecture, semantisk karta klara
>
> Tre saker som faktiskt avgör om det här systemet håller:
>
> 1. **Vem äger uppdateringar?** Du behöver en person — inte en kommitté. Skriv in namnet i `governance.md` om det inte redan står där.
>
> 2. **Hur upptäcker ni drift?** Sätt en kvartalsvis review där någon läser semantic-map.md mot vad sub-brands faktiskt säger i marknaden. Det är där allt börjar lossna i koncerner.
>
> 3. **Nästa sub-brand.** När någon föreslår en ny sub-brand, kör approval-workflowet i `governance.md`. Om någon hoppar över workflowet är systemet redan trasigt — då är frågan inte 'vad heter sub-brandet' utan 'vem accepterade att kringgå oss.'
>
> Lycka till."
