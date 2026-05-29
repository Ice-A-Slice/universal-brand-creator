# Creative-tier templates

Creative tier mostly **reuses Strong-tier templates** with adaptations, and adds lore-specific files.

## Files to write

**Reuse from `../strong/`:**
- `strong/thebrand.md.tmpl` → `brand-os/thebrand.md` (but reframe Identity as Origin Story — see `creative/thebrand-creative.md.tmpl` for the adaptation)
- `strong/visual.md.tmpl` → `brand-os/visual.md`
- `strong/system.md.tmpl` → `brand-os/system.md`
- `strong/_deliverables.md.tmpl` → `brand-os/_deliverables.md`

**Creative-specific (this folder):**
- `creative/thebrand-creative.md.tmpl` → overrides strong's thebrand.md for Creative tier
- `creative/voice-creative.md.tmpl` → overrides strong's voice.md (adds collective-voice rules)
- `creative/ai-rules-creative.md.tmpl` → overrides strong's ai-rules.md (anti-flattening focus)
- `creative/lore/origin.md.tmpl`
- `creative/lore/vocabulary.md.tmpl`
- `creative/lore/world-rules.md.tmpl`
- `creative/personas/<persona-name>.md.tmpl` (one per named lore character/collective)

## Final output structure

```
brand-os/
├── thebrand.md           (from creative/thebrand-creative.md.tmpl)
├── voice.md              (from creative/voice-creative.md.tmpl)
├── visual.md             (from strong/visual.md.tmpl)
├── ai-rules.md           (from creative/ai-rules-creative.md.tmpl)
├── system.md             (from strong/system.md.tmpl)
├── _deliverables.md      (from strong/_deliverables.md.tmpl)
├── lore/
│   ├── origin.md         (from creative/lore/origin.md.tmpl)
│   ├── vocabulary.md     (from creative/lore/vocabulary.md.tmpl)
│   └── world-rules.md    (from creative/lore/world-rules.md.tmpl)
└── personas/             (only if user has named lore characters/collectives)
    └── <persona>.md      (from creative/personas/persona.md.tmpl)
```

If the user has a Creative + Holding hybrid, see `../holding/README.md` for the cross-pattern: Holding's governance and architecture files plus Creative's lore approach within sub-brands.
