# HSK 1 decks — Elementary Chinese B (2)

An Anki package for the HSK 1 final on **Tuesday 5 January 2027** (the course
runs autumn 2026 and uses 《HSK标准教程》第 1 册 / *HSK Standard Course 1*).

Everything in here was built from the course's own material — the workbook
exercises, the lecture slides and the official HSK 1 word list — so the cards
drill what the paper actually tests.

## Install

1. Download `hsk1-decks.apkg`.
2. Open it with Anki. It merges into your collection; nothing you already have
   is touched.
3. Sync to AnkiWeb if you want it on your phone too.

| Device | App | Import how |
|---|---|---|
| Windows / macOS / Linux | Anki (free) | Double-click the file, or File → Import |
| Android | AnkiDroid (free) | Tap the file in Files/Downloads, or ⋮ → Import in the app |
| iPhone / iPad | AnkiMobile (£/€/$ paid) | Tap the file in Files, then "Open in AnkiMobile" |
| Browser | AnkiWeb | **Cannot import** — import on a device first, then sync |

You need a reasonably current Anki: **23.10 or newer** on desktop, **AnkiDroid
2.16+**, or a current AnkiMobile. Older versions cannot read the current
package format.

AnkiMobile is the only part of Anki that costs money. AnkiDroid on Android and
Anki on desktop are free.

## What's inside

**502 notes / 1,506 cards across 18 decks**, plus 5 parent decks that hold no
cards of their own and exist only to group the tree. Every note has three cards
(one of them a listening card whose front is just the audio) and every note has
audio.

### Vocabulary

| Deck | Notes | What it is |
|---|---|---|
| `Mixed Vocabulary` | 233 | Every word from every source in one deck |
| `Lesson Vocabulary` | 38 | Words the lecture slides teach beyond the HSK 1 list |
| `Pictures` | 78 | Picture → word, which is the direction the paper asks |
| `Topics::Positions & Directions` | 15 | 前边 / 后边 / 左边 / 右边 … (front / back / left / right) |
| `Topics::Objects & Animals` | 8 | |
| `Topics::People & Family` | 5 | |
| `Topics::Time & Dates` | 35 | 上午 / 下午 / 点 / 刻 / 半, plus clock-reading drills |

### Grammar

| Deck | Notes | What it is |
|---|---|---|
| `Grammar::L03` … `::L10` | 40 | Fill-in-the-blank drills, one deck per lesson, covering the ~26 language points |
| `Grammar::几 vs 多少` | 16 | 几 (how many, small numbers, needs a measure word) vs 多少 (how much, any size, always for prices) |

### Pronunciation and sentences

| Deck | Notes | What it is |
|---|---|---|
| `Pronunciation::Tone Rules` | 28 | 一 and 不 tone sandhi, 3rd-tone + 3rd-tone, half third tone — including the cases where *nothing* changes |
| `Sentences` | 6 | Whole-sentence cards |

## What is deliberately *not* in here

The original build had a 62-note `Listening::Official Audio` deck playing clips
cut from the workbook recordings. **Those clips are BLCU Press's audio** (北京语言大学出版社,
Beijing Language and Culture University Press) — the publisher's copyright, not ours — so they
are not in this package.

That deck is easy to rebuild yourself: you already have the lesson MP3s through
the course. The other 328 audio files here are machine-generated speech, not
recordings, so they carry no such problem.

## Notes on the content

- Pinyin is hand-written for whole sentences. Off-the-shelf pinyin conversion
  mis-reads common words — 都会 (dōu huì, "all can") comes out as `dū huì`,
  名字 (míngzi, name) as `míng zì`, 哪儿 (nǎr, where) as `nǎ ér` — so it is not
  trusted for anything longer than a word.
- The 69 emoji picture cards render with whatever emoji font your device has, so
  they look slightly different on Windows, Android and iOS. The 9 position
  diagrams are inline SVG and look identical everywhere.
- Note IDs are stable, so re-importing an updated version of this file **updates
  the existing notes instead of duplicating them**.

## Regenerating

The package is exported from the author's Anki collection with scheduling
stripped, so importing shows the cards as new:

```
exportPackage  deck="Elementary Chinese"  path=<abs>.apkg  includeSched=False
```

After that, the removal of the publisher's audio and the re-export are done in a
throwaway collection so the live one is never modified.
