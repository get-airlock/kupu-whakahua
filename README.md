# kupu-whakahua

**kupu** = word · **whakahua** = to pronounce, to sound out.

A browser plugin (and the pipeline behind it) that adds a **paraphonetic pronunciation gloss** to indigenous words on the page — matched to the phonology of the reader's own session language, not a generic IPA approximation.

Seed language: **te reo Māori.** First reader-language: **English.**

## Why

For people who **see** te reo on a screen but have never **heard** it spoken — including Māori from whom the language was taken and who are bringing it back, and non-Māori learners encountering it in the wild. With no elder present to sound a word out, the plugin becomes a **voice surrogate**: not just "the closest phoneme," but a short breath-note — *"the `wh` is breath, not a hard f"* — because for heritage learners the **feel** of the sound carries the meaning back.

It is a **repatriation tool** as much as a learning tool. The README is written so other people building the same thing for other languages can **fork the method, not just the code.**

## The method (fork this)

1. **Corpus → IPA.** Pull the language's phoneme inventory from freely-available resources, map each word (kupu) to IPA. This is the stable anchor — see [`/corpus`](corpus/).
2. **IPA → session-language approximation.** For each reader-language, compute the nearest pronunciation a mouth that owns *that* phoneme set can make, plus a generous breath-note. Mostly a one-time build per language pair, not live inference.
3. **Plugin.** DOM-scan for known kupu, inline/hover gloss driven by the browser's session-language flag. The shell is the easy part; **the mapping pipeline is the real work.**

## Monorepo structure

```
kupu-whakahua/
├── corpus/
│   ├── te-reo-phoneme-inventory.json   ✅ seeded
│   ├── pilot-kupu.json                 ✅ seeded (50 of 50, DRAFT — needs fluent-speaker verification)
│   └── sources.md                      ✅ seeded
├── pipeline/        (ipa-mapper · language-pair-approximator · tests) — next
├── plugin/          (manifest · content-script · styles) — after the corpus passes the gate
└── feedback/        (fluent-speaker sessions · iteration-log) — drives corpus + pipeline in lockstep
```

## The verification gate (non-negotiable)

The English gloss is a **bridge, not the truth.** The IPA is the anchor; the gloss is a guess at how an English mouth gets close. **Nothing scales past the pilot until a fluent speaker has heard each gloss and said "yes, that lands" or "no, that's wrong."** Ande has fluent friends to test with — that is the gate. The repatriation work happens *in* that loop, not in this file.

## Status

- ✅ Phoneme inventory + **full 50-kupu pilot** drafted (Otto, day 1).
- ⏳ Fluent-speaker stress-test (Ande's friends) → iterate the gloss language. **This is the gate.**
- ⏳ Plugin shell (DOM-scan + hover) once the corpus passes the gate.
- ⏳ Scale 50 → 1,000 core kupu after the method is proven.
- Owner: Otto (the build), for Ande. Monorepo, one source of truth.

*Ka pai e hoa.*
