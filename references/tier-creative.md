# Tier: Creative

**For:** Community-driven, lore-rich, movement-style brands. Streaming platforms with culture more than commerce, gaming scenes, esports collectives, music labels with scene identity, fan-driven IP, content brands where the audience considers themselves *members of something*. Halvtimme is the prototype: a streaming community where sub-brands are lore characters and collectives, not commercial divisions.

**Output:** A `brand-os/` folder with 8–12 files including a `lore/` subdirectory and (optionally) a `personas/` subdirectory.

**Interview:** 60–90 minutes, often across two sittings.

**Total words:** 7000–14000.

---

## What makes Creative tier different

A Creative brand is shaped from a different starting point than a commercial brand:

| Commercial brand starts with | Creative brand starts with |
|---|---|
| Audience problem to solve | Vibe / world / scene to inhabit |
| Mission/vision | Origin myth |
| Trust signals | Insider language |
| Tone of voice | Collective voice ("we" not "I" or "you") |
| Sub-brands = divisions | Sub-brands = characters/collectives/cells |

You must respect this. Don't run the standard commercial schema and rename the headings. The interview is *culturally* different.

---

## Schema sections used (adapted)

| Section | Status | Adaptation |
|---|---|---|
| 1. Identity | **Required** | Frame as "origin story" not "mission statement" |
| 2. Personality | **Required** | Frame as "what kind of energy" not "axes" — though axes can still help |
| 3. Audience | **Required** | Frame as "who already belongs vs. who could find their way in" — community-first |
| 4. Visual Direction | **Required** | Strong emphasis on cultural references, niches, era-bound aesthetics |
| 5. Communication / Voice | **Required** | Add **collective voice** (we vs. I/you), **insider vocabulary**, **lore-aware language** |
| 6. AI Layer | **Required** | Different anti-patterns — AI must not flatten the scene into marketing speak |
| 7. System Level | **Adapted** | Sub-brands are *characters/collectives*, governance is *codified culture* |
| 8. Deliverables | **Required** | Often includes content formats, streams, drops, events — not just slides |

---

## Interview script

### Block A: World + Origin (15 min)

Don't ask "what is the mission." Ask:

1. Berätta världen. Vad är det här för plats? Vad händer här som inte händer någon annanstans?
2. Hur startade det? Var det en idé, en grupp, en frustration över något annat?
3. Vad är det folk *säger* när de förklarar för en kompis vad det här är? (Den meningen är ofta mer ärlig än vad du själv säger.)
4. Vad är det här *inte* — vilken annan kultur eller plattform liknar det ytligt men är fel?

### Block B: Energy + Audience (15 min)

5. Vilken energi har det? (Glad kaos, lågmäld humor, högintensiv, melankoliskt mysigt, ironiskt sofistikerat?)
6. Vem hör hemma här? Inte demografiskt — kulturellt. Vad lyssnar de på, vad scrollar de förbi, vad citerar de?
7. Vem hör absolut INTE hemma här? Vem skulle förstöra stämningen om de kom in?
8. Vad är insider-tecknen? Slang, referenser, memes som signalerar "jag är en av er"?

### Block C: Collective voice + Lore (15 min)

9. Talar ni i "vi" eller "jag" eller "ni" eller en mix? (Detta är ofta avgörande för Creative-brands.)
10. Finns det karaktärer, alter ego, eller persona i lore:t? Beskriv var och en kort — namn, roll, ton.
11. Finns det återkommande fraser, inside jokes, ritualer? (Greetings, sign-offs, callbacks, traditioner.)
12. Vad är värsta sättet en outsider skulle försöka skriva som er? (Det är den AI-fällan vi behöver undvika.)

### Block D: Visual + Drops + AI (15 min)

13. Vilken estetik? Inte "modern och clean" — vilken specifik scen, era, subkultur, designtradition?
14. Hur ser content-flödet ut? Streams, posts, drops, events, merch, kollabs?
15. Hur används AI? För att skriva i collective-rösten, för moderation, för memes, för översättning?
16. Vilken AI-output skulle få community att skriva "cringe, ai-slop, du fattar inget"? Beskriv exakt vad som hade triggat det.

---

## Pushback rules

- **"Vi är en community."** Push: vilken sort? Ravers? Speedrunners? Doomscrollers som bestämt sig för att bygga något? Be them specific.
- **"Vår audience är gen Z."** Push: gen Z är 2 miljarder människor. Vilka *exakt*?
- **"Personality: chill men passionerade."** Push: är det chill eller passionerat när det krisar? Pick one.
- **Generic visual references ("retro," "y2k," "minimal")** → push for *specific source material* (a designer, a magazine, a game, a movie, a meme).
- **No insider vocabulary** → keep asking until you get at least 5 phrases or callbacks. If they truly don't exist yet, write a section called "vocabulary we want to build" instead of pretending it exists.

---

## Output structure

```
brand-os/
├── thebrand.md           # World + Origin + Energy + Audience (the front page of the world)
├── voice.md              # Collective voice rules + register + rhythm
├── lore/
│   ├── origin.md         # The story we tell about where this came from
│   ├── vocabulary.md     # Insider terms, callbacks, rituals — with meanings
│   └── world-rules.md    # What's true in our world, what we never break
├── personas/             # Optional, only if lore has named characters/collectives
│   ├── <persona-1>.md
│   └── <persona-2>.md
├── visual.md             # Aesthetic, source material, image style
├── ai-rules.md           # Anti-flattening AI rules, collective-voice prompts
├── system.md             # Update cadence, who owns lore canon
└── _deliverables.md      # Streams, drops, events, content formats
```

Use templates in `assets/output-templates/creative/`.

---

## AI rules for Creative — extra emphasis

Creative brands are the *most* vulnerable to AI flattening. Default LLM behavior is to smooth out culture into generic "engaging social copy." `ai-rules.md` for Creative must include:

- **Collective voice enforcement** — "Output is always in `[we/us/I/you/etc]` voice. Never default to brand-second-person 'we know you'."
- **Insider vocabulary preservation** — list of must-include-where-natural terms
- **Anti-marketing-speak filter** — explicit ban on "level up," "unleash," "passionate," "join the journey," "elevate," etc. (Add user's specific bans.)
- **Lore-consistency check** — "Before publishing, verify the post doesn't contradict anything in `lore/world-rules.md` or persona files."
- **Refuse fields** — AI should not impersonate named lore characters in unmoderated channels. That's a human's job, even if AI drafts.

---

## Holding + Creative hybrid

If the user has a holding-level structure where the sub-brands are *creative cells* (Halvtimme is the example — sub-brands as collectives with their own lore), run both Tier Holding's session plan AND Creative's adaptations. Specifically:

- Replace Holding's `architecture.md` "branded house vs house of brands" with "**how the cells relate** — same world, shared lore, distinct voices."
- Replace each Holding sub-brand folder's `thebrand.md` with a Creative-style world+persona document.
- Keep Holding's `governance.md` — but reframe as "**canon ownership**" rather than "approval workflow."

---

## Creative-specific anti-patterns

- Don't write a "mission statement." Write an origin story.
- Don't write "our values are integrity, curiosity, and connection." That's commercial brand defaults. Write the actual cultural commitments — "we don't shit on each other in public," "we credit before we claim," etc.
- Don't generate AI rules that make output sound like everyone else's brand voice. The whole point of Creative tier is that the brand has a *specific* cultural fingerprint.
- Don't oversimplify into a single tone-of-voice line. Creative brands have *several* simultaneous registers (in-character lore voice, out-of-character collective voice, public marketing voice).

---

## Closing message (template)

> "Klart. Lore och struktur ligger i `brand-os/`. Filerna:
>
> [list]
>
> Det här är ett levande system. Tre saker att hålla koll på:
>
> 1. **Lore lever bara om den används.** Citera vokabulär från `lore/vocabulary.md` i nästa stream/post — testa om community speglar tillbaka.
>
> 2. **AI-rules är försvar mot generification.** Kör en AI-test innan ni litar på rules:en — be AI:n skriva en post utan rules:en, sen med. Jämför.
>
> 3. **Vem äger canon?** En person, inte en grupp. Skriv in i `system.md`. Lore som ägs av kommitté blir Marvel-Phase-4 över tid."
