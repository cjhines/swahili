# Contributing

## Adding cards

Vocabulary lives in themed decks, one YAML file each, in `decks/vocab/`. The file name is the
deck's ID (`time-and-dates.yaml`), and `title` is what the app shows.

```yaml
# yaml-language-server: $schema=../../schema/vocab-deck.schema.json
title: Time + dates
cards:
  - id: vocab-kesho
    kind: word
    sw: kesho
    en: tomorrow
```

In VS Code with the recommended YAML extension, the first line gives you autocomplete and inline
errors as you type.

### Card kinds

| `kind` | Required | Optional |
| --- | --- | --- |
| `word` (numbers, days, adjectives, phrases…) | `id`, `sw`, `en` | `alt`, `example`, `hint`, `note` |
| `noun` | `id`, `sw`, `en` | `plural`, `alt`, `example`, `hint`, `note` |
| `verb` | `id`, `sw` (the ku- form), `en.base`, `en.past`, `en.participle`, `en.ing`, `en.third` | `en.meaning`, `en.stative`, `en.tenses`, `example`, `alt`, `hint`, `note` |

- `alt`: other accepted Swahili forms, e.g. `alt: [alfu moja]` for *elfu moja*. Typing mode
  accepts them too.
- `en`: separate meanings with " / " (`to look / to look at`). Typing mode accepts any one of
  them; a comma doesn't separate meanings, and nor does a " / " inside brackets:
  `time (moment / occasion)` is one meaning, so "time" is right.
- `hint`: shown on the front when going English → Swahili, to tell apart words with the same
  English, e.g. `hint: (for someone)`.
- `example`: `{ sw: Ninasoma kitabu., en: I am reading a book. }`
- Verbs need every English form because Nani na Lini? builds sentences like "We didn't eat"
  from them:

  ```yaml
  - id: verb-kula
    kind: verb
    sw: kula
    en: { base: eat, past: ate, participle: eaten, ing: eating, third: eats }
    example: { sw: Ninakula wali., en: I am eating rice. }
  ```

  `third` is the he/she form ("eats", "goes out"). Typing mode accepts "He/she eats" for
  *anakula*, and stative verbs use it for their present.

  The forms describe **one** meaning, the one Nani na Lini? sentences use ("We didn't
  call"). The optional fields cover verbs that don't fit that mould:

  - `meaning`: what Vocabulary shows, if it's more than "to" + base:
    `meaning: to call / to shout`.
  - `stative: true`: for verbs that don't take "-ing" in the present. Their present is "I want"
    / "He/she wants" / "I don't want", not "I am wanting":
    `{ base: want, …, third: wants, stative: true }`.
  - `tenses`: the verb's own English for any tense, for verbs nothing else fits. *Kuweza* uses
    `present: { pos: can, neg: "can't" }`. Placeholders: `{be}` am/is/are, `{have}` have/has,
    `{do}` do/does, `{was}` was/were, `{simple}` (base, or `third` after he/she/it),
    `{subject}` (I, he/she…, for a second clause) and `{s}` ("s" after he/she/it), plus
    `{base}`, `{past}`, `{participle}`, `{ing}`. See *kuweza*, *kuitwa* and *kutoka* ("I am
    going out / I come from") in `decks/vocab/verbs.yaml`.

A verb can sit in any themed deck. Nani na Lini? picks up every `kind: verb` card wherever it is,
except those `rules.yaml` excludes (*kuwa*).

## Nani na Lini? grammar

Conjugations aren't written out card by card. They're built from
`decks/nani-na-lini/rules.yaml` (subjects, tense markers, negatives, the English templates, and
the quirks of particular verbs).

- **A verb behaves oddly**: add it under `verbs:` in `rules.yaml`. One-syllable verbs (*kula*,
  *kunywa*) are detected automatically. The quirks are:
  - `keepKu` for a verb that keeps its *ku-/kw-* anyway, like *kwisha*.
  - `textbookKeepsKu` for a verb that textbooks conjugate with its *ku-/kw-* but everyday speech
    doesn't, like *kwenda*. The app shows the everyday forms (*ninaenda*) and accepts the textbook
    ones (*ninakwenda*) when typing.
  - `exclude` to keep a verb out of Nani na Lini?: *kuwa*, whose present isn't am/is/are, and
    reciprocal *kuonana*.
  - `needsObject` for a verb that always takes a marker for who it's done to, like *kupa*
    (*nipe*, give me). It's excluded, and its card lists no kept-*ku-* forms.
  - `why`: the reason an excluded verb is left out, printed in `forms.md`.
  - `skip`: a tense (`perfect`) or one polarity of it (`perfect-neg`) the verb is never used in,
    each with the reason. *Kutaka* skips the perfect (*nimetaka* is grammatical but almost never
    heard), and *kupenda* skips `perfect-neg` (*sijapenda* is rare). Sessions never fill those
    patterns with that verb, and `forms.md` shows them as not used.
- **A rule is wrong:** fix it in `rules.yaml`, then correct or add the affected forms in
  `fixtures.yaml`.
- **`fixtures.yaml`** holds known-correct forms, as tables per verb and tense. CI fails if the
  rules produce anything different. `verified: true` marks a table as confirmed (✅ in
  `forms.md`); say by whom in its `note`. It doesn't change anything in the app. A table can list
  only `pos` or only `neg`. There's one table per verb and tense (CI rejects duplicates; merge
  them). Keep each verb's tables together, in tense order. Verbs use their card's English; only a
  test verb with no card (*kusoma*, *kuosha*) has English under `verbs:`.
- **Verb cards show the stem and kept ku- forms automatically.** They come from `rules.yaml`, so
  don't type them into a card's `note`.
- **`forms.md`** is the review document, and it holds **everything** Nani na Lini? can show, so a
  review covers it all at once. That's every verb card in all four tenses, all eight subjects,
  positive and negative, with the English and the parts (*ha·tu·ku·soma*). It also has what each
  verb's card says, the verbs left out (with the `why` from `rules.yaml`), and the open
  `questions` at the top of `fixtures.yaml`. A table is ✅ only when a verified fixture covers all
  of it. When the reviewer confirms a whole table, copy it into `fixtures.yaml` with
  `verified: true`. Regenerate it with `npm run nani:forms`; CI checks it's current.

## IDs: the one rule that matters

Progress is stored against card IDs, so **once an ID is published, never rename it and never
reuse it.** Renaming resets that card's progress for everyone.

- Format: `vocab-` plus the Swahili in lowercase with hyphens (`vocab-kumi-na-moja`), or
  `verb-` plus the ku- form (`verb-kusoma`). For words spelled the same, add the English:
  `vocab-kaa-crab`, `verb-kukaa-sit`.
- IDs must be unique across all decks.
- Moving a card to another deck file is fine. Progress belongs to the ID, not the deck.
- `decks/ids.lock` lists every ID ever published. After adding cards, run `npm run ids:update` to
  record their IDs, and commit the lock with them.
- To delete a card, keep its line in `ids.lock` and append `# retired`. That ID can then never
  be used again.

## Checking your changes

```sh
npm run decks:check
```

This runs exactly what CI runs on the decks. Every problem is reported as `file:line`:

- every file matches the schema, with no missing, misspelt or unexpected fields
- no ID appears twice
- every ID is in `ids.lock` (Nani na Lini? patterns included), no published ID has disappeared,
  and no retired ID is back
- every form in `fixtures.yaml` comes out of `rules.yaml` exactly, and `forms.md` is current
- `schema/vocab-deck.schema.json` matches `src/content/schema.ts`. After changing the schema,
  run `npm run decks:schema`.

The build runs the same validation, so an invalid deck can't be deployed.

## Content licence

Deck content is [CC BY-SA 4.0](decks/LICENSE). Only add words, sentences or decks you wrote
yourself, or whose licence allows it. **Never copy from textbooks, courses or other people's Anki
decks** unless their licence permits it. Single word translations are fine. Example sentences
and curated lists are what to watch.

## Code

See the [README](README.md) for development commands. Relative imports always include their
extension (`'./schema.ts'`), and ESLint enforces it.
