# ✍️ Human Edit Steroid

**Edit AI drafts until they sound like a person wrote them.**

Built for writers and marketers polishing AI-assisted text: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Draft board** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Human Edit Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Average sentence length: Words = 1800, Sentences = 95 → **18.95 words**
- Long sentence share: Long sentences = 18, Sentences = 95 → **18.95 %**
- Reading ease proxy: Words = 1800, Syllables = 2600 → **62.22 /100**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/human-edit-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Draft board board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Average sentence length** (words)
- **Long sentence share** (%)
- **Reading ease proxy** (/100)
- **Passive share** (%)
- **Filler words cut** (words)
- **Paragraph length** (words)
- **Hook strength** (/100)
- **Repetition share** (%)
- **Edit time** (minutes)
- **Voice match score** (%)
- **Cut target** (words)
- **Final length** (words)

## Honest limits

- Style maths supports editing; your voice and facts stay yours.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
