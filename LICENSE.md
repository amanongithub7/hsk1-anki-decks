# Licence

## The deck

Everything in this repository — the deck package `hsk1-decks.apkg`, the
vocabulary, pinyin, example sentences and pictures inside it, and this
documentation — is released under the **Creative Commons Attribution 4.0
International Licence (CC BY 4.0)**.

Full legal text: <https://creativecommons.org/licenses/by/4.0/legalcode>

CC BY 4.0 is the content equivalent of an open-source licence. In plain terms,
you are free to:

- **Share** — copy and redistribute the deck in any medium or format;
- **Adapt** — remix, transform and build upon it;
- **Use it commercially** — sell it, put it in a paid course, print it.

The one condition is **attribution**: say where it came from. You do not have to
share your changes under the same licence, and you do not need to ask first.

If you would rather changes stayed open too, fork it under CC BY-SA 4.0
instead; nothing here stops you.

### How to credit it

> Chinese vocabulary decks for HSK 1 (《HSK标准教程》第 1 册, *HSK Standard
> Course* Book 1) — built by aman, CC BY 4.0.

A link back to this repository is the usual way. Attribution belongs wherever a
reader would look for it: the deck description, the README, the course page.

### What this licence does not cover

The **audio is deliberately not here**. The 26 lesson recordings in the course's
`homework/` folder are published by 北京语言大学出版社 (Beijing Language and
Culture University Press) and are *not* covered by this licence, because they
are not distributed with this deck. Everything you can hear in
`hsk1-decks.apkg` was generated locally with macOS text-to-speech.

If you fork this and add the publisher's recordings back, that is your call and
your risk — it is not something this licence grants you.

---

## Contributing

Corrections, extra words and new decks are all welcome, and contributors get
credited. There are two ways in, depending on how much you have.

### 1. Open an issue

The fastest route, and the right one if you have spotted a problem but do not
want to work out the fix.

The most useful reports are:

- a wrong **tone** or a wrong **pinyin** syllable;
- a wrong or misleading **English** gloss;
- a word that is **missing** from a deck, or in the wrong deck;
- a card whose **audio** says something different from what is printed;
- a **fill-in-the-blank** whose blank admits more than one answer.

Say which deck and which word, and what you expected instead. If you can, say
what your source is — the textbook page, a dictionary entry, your teacher.

### 2. Open a pull request

The catch: this repository ships the **built** `.apkg`, which is a binary. A
pull request that swaps it out cannot be reviewed — the diff just says
`Binary files differ`, and no one can see whether your change is right.

So the reviewable unit here is a **row**, not a file. A correction is a line.

1. **Fork** the repository and make a branch named for the fix:

   ```sh
   git clone https://github.com/<owner>/hsk1-decks
   cd hsk1-decks
   git checkout -b fix/tone-of-xiawu
   ```

2. **Add one line** to [`contrib/corrections.tsv`](contrib/corrections.tsv),
   tab-separated, without removing the header:

   ```text
   deck	headword	field	current	corrected	why
   Topics::Time & Dates	半	english	half	half past (the hour); 30 minutes	textbook p. 52 only uses it for "half past"
   ```

   `field` is one of `hanzi`, `pinyin`, `english`, `sentence`, `audio` or
   `add-word`. Use the full subdeck path as it appears inside Anki. Put a source
   or a reason in `why` — a reviewer needs to be able to check it.

3. **Commit and push**, then open the pull request:

   ```sh
   git add contrib/corrections.tsv
   git commit -m "fix(pinyin): correct the tone on 下午 (xiàwǔ, afternoon)"
   git push -u origin fix/tone-of-xiawu
   ```

4. **What happens next.** A maintainer checks each row against the source, folds
   the accepted ones into the vocabulary files, rebuilds, and pushes the
   regenerated `hsk1-decks.apkg` onto your branch. The `.apkg` in the final diff
   is then the *result* of the review, not the proposal.

5. **Re-import** once it is merged. Download the new `hsk1-decks.apkg` and
   import it as normal: Anki matches notes by their internal id and updates only
   what changed, so your review history is untouched. Do not delete the old deck
   first.

### What a reviewer checks

- the tone matches the hanzi, and the pinyin matches the tone marks;
- the English is the sense the textbook uses, not a dictionary's first gloss;
- the word is in the right deck, and not duplicated in another;
- the sentence is grammatical and within the course's vocabulary;
- the audio actually says what the card prints.

### Bigger contributions

Want to add a deck, a lesson's worth of words, or a language? Open an issue
first and describe it. It is much easier to agree on the shape of a new deck
than to review one that already exists. Accepted work is credited here and in
the release notes.
