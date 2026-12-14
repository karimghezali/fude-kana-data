# fude-kana-data

Stroke-order data for the 176 Japanese kana used by the [Fude](https://fudejapanese.com) app for iOS and Android, in JSON.

**This is a derivative work of [KanjiVG](https://kanjivg.tagaini.net/) by Ulrich Apel, and is distributed under the same licence: [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).**

---

## What this is

KanjiVG publishes stroke-order data for Japanese characters as SVG. This repository contains that data, extracted for kana only and reshaped into a per-character JSON format that is convenient for handwriting-recognition work.

The data is published here so that anyone can obtain it, reuse it, and redistribute it under CC BY-SA 3.0, independently of any application that embeds it.

## What was changed

The following modifications were made to the original KanjiVG data:

- Extracted the kana subset only (hiragana, katakana, voiced forms, yōon components); kanji were discarded.
- Converted each character from SVG paths to a JSON object with one entry per stroke.
- Resampled each stroke into an ordered list of points.
- Derived, for each stroke, its dominant direction and an indication of whether it forms a closed loop.
- Normalised coordinates into a unit-square reference frame.

Stroke count and stroke order are preserved. No stroke was added, removed, or reordered. The shape of one stroke was modified (below); every other stroke follows the KanjiVG geometry.

The kana were converted from KanjiVG release **r20250816**.

### Modified stroke: hiragana り

Since 27 August 2026, stroke 1 of り (U+308A, `kana-data/0308a.json`) is **not** KanjiVG's drawing. Following review feedback that it was too long, its vertical extent is scaled by 0.834473 about the stroke's starting point, with horizontal positions unchanged. Its height relative to the whole character goes from 0.72 to 0.60, and its direction vector was recomputed. Stroke 2 is unchanged.

## Format

```
kana-data/
  index.json          list of all characters with their codepoints
  <codepoint>.json    one file per character
```

Each character file contains the character, its codepoint, and its ordered strokes.

## Licence

Copyright of the original data: © Ulrich Apel, [KanjiVG](https://kanjivg.tagaini.net/).

The original data and this derivative work are both licensed under the
[Creative Commons Attribution-ShareAlike 3.0 Unported licence](https://creativecommons.org/licenses/by-sa/3.0/).

You are free to share and adapt this data, including commercially, provided that you:

- **give attribution** to Ulrich Apel and KanjiVG, link to the licence, and indicate whether you made changes;
- **share alike** — distribute any derivative under CC BY-SA 3.0 or a compatible licence;
- **impose no additional restrictions**, including technological measures, that would prevent a recipient from exercising these rights.

See [`LICENSE`](./LICENSE) and [`NOTICE`](./NOTICE).

## Who uses this

[Fude](https://fudejapanese.com) — an iOS and Android app for learning to write hiragana and katakana by hand. Fude embeds this data. The app's own code and design are not covered by CC BY-SA and remain proprietary; only the stroke data in this repository is.
