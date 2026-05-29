# Holding-tier templates

Holding tier uses **two sets** of templates:

1. **For the mother brand** — use `../strong/*.md.tmpl` (all of them). Mother brand gets the full Strong treatment.
2. **For each sub-brand** — use `sub-brands/*.md.tmpl` (the templates in this folder's `sub-brands/` subfolder). Sub-brands extend the mother brand rather than restating everything.
3. **Holding-only files** — `governance.md.tmpl`, `architecture.md.tmpl`, `semantic-map.md.tmpl`, and `_session-notes.md.tmpl` (in this folder). These don't exist at other tiers.

Final output structure:

```
brand-os/
├── thebrand.md           (from strong/thebrand.md.tmpl)
├── voice.md              (from strong/voice.md.tmpl)
├── visual.md             (from strong/visual.md.tmpl)
├── motion.md             (from strong/motion.md.tmpl)
├── ai-rules.md           (from strong/ai-rules.md.tmpl)
├── system.md             (from strong/system.md.tmpl)
├── governance.md         (from holding/governance.md.tmpl)        ← Holding only
├── architecture.md       (from holding/architecture.md.tmpl)      ← Holding only
├── semantic-map.md       (from holding/semantic-map.md.tmpl)      ← Holding only
├── _session-notes.md     (from holding/_session-notes.md.tmpl)    ← Holding only
├── _deliverables.md      (from strong/_deliverables.md.tmpl)
└── sub-brands/
    ├── <slug-1>/
    │   ├── thebrand.md   (from holding/sub-brands/thebrand.md.tmpl)
    │   ├── voice.md      (from holding/sub-brands/voice.md.tmpl)
    │   ├── visual.md     (from holding/sub-brands/visual.md.tmpl)
    │   └── ai-rules.md   (from holding/sub-brands/ai-rules.md.tmpl)
    └── <slug-2>/
        └── ...
```
