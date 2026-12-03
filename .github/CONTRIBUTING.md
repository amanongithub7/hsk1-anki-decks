# Contributing

Corrections, extra words and new decks are all welcome, and contributors get
credited. There are two ways in, depending on how much you have.

## How to contribute?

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
what your source is, whether the textbook page, a dictionary entry, your teacher, etc.

### 2. Open a pull request

**Note: this repository ships the **built** `.apkg`, which is a binary.** A
pull request that swaps it out cannot be reviewed because the diff just says
`Binary files differ`, and no one can see what your change is.

So the reviewable unit here is a **row**, not a file. A correction is a line.

1. **Clone** the repository and make a branch named for the fix:

   ```sh
   git clone https://github.com/amanongithub7/hsk1-anki-decks
   cd hsk1-anki-decks
   git checkout -b fix/tone-of-xiawu
   ```

2. **Add one line** to [`corrections.tsv`](../contrib/corrections.tsv),
   tab-separated, without removing the header:

   ```text
   deck	headword	field	current	corrected	why
   中文 HSK-1::Topics::Time & Dates	半	english	half	half past (the hour); 30 minutes	textbook p. 52 only uses it for "half past"
   ```

   - For `deck`, use the full subdeck path as it appears inside Anki.
   - `field` is one of `hanzi`, `pinyin`, `english`, `sentence`, `audio` or
     `add-word`.
   - Put a source or a reason in `why` so that a reviewer can understand the reason for the change.

3. **Commit and push**, then open the pull request:

   ```sh
   git add contrib/corrections.tsv
   git commit -m "fix(pinyin): correct the tone on 下午 (xiàwǔ, afternoon)"
   git push -u origin fix/tone-of-xiawu
   ```

4. **What happens next.** A maintainer will check each row against the source, fold
   the accepted ones into the vocabulary files, rebuild the deck, and pushes the
   regenerated `hsk1-anki-decks.apkg` onto your branch. The `.apkg` in the final diff
   is then the _result_ of the review, not the proposal.

5. **Re-import** once it is merged. Download the new `hsk1-anki-decks.apkg` and
   import it as normal: Anki matches notes by their internal id and updates only
   what changed, so your review history is untouched. **Do not delete the old deck
   first.**

## What does a reviewer check?

- the tone matches the hanzi, and the pinyin matches the tone marks;
- the English is the sense the textbook uses, not a dictionary's first gloss;
- the word is in the right deck, and not duplicated in another;
- the sentence is grammatical and within the course's vocabulary;
- the audio actually says what the card prints.

## Bigger contributions

Want to add a deck, a lesson's worth of words, or **translation support for another language**?
Open an issue
first and describe it. It is much easier to agree on the shape of a new deck
than to review one that already exists. Accepted work is credited here and in
the release notes.
