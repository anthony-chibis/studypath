# Course pack format

A course is one JSON file. The app can:

- download it from the online catalog: every pack in `courses/` and `packs/` is published by CI (`scripts/site.mjs`) with a content revision, and installed apps update to a newer revision by themselves;
- import a course from a file (the course name at the top → Import course file; also Profile → Courses). A course with the same `id` replaces the old one and keeps the progress.

The SNU Korean and Dutch courses are compiled from Python sources in `content/` with `python3 content/build.py`. The helpers are in `content/dsl.py`. Writing a course by hand in JSON works just as well.

## Dictionary fields

`content/annotate.py` adds to each vocabulary entry, for the long-press word popup:

- `pos` (part of speech);
- `g` (`de`/`het` for Dutch nouns);
- `pr` (pronunciation: IPA from espeak-ng for Dutch, romanization for Korean).

Results are cached in `content/pron_cache.json`, so rebuilding doesn't need the tools.

## Two explanation languages

Any text field can be a plain string or an object `{"en": "...", "ru": "..."}`. This covers titles, translations, grammar, hints, questions and options. The app shows the version for the current interface language.

## Top level

```jsonc
{
  "kind": "course",
  "id": "snu-korean-1a",          // unique; never change it after release — progress is tied to it
  "title": "SNU Korean 1A",
  "short": "Korean 1A",            // short name for the header
  "subtitle": "…",
  "icon": "🇰🇷",
  "lang": "ko-KR",                 // language for text-to-speech and speech recognition
  "version": 3,
  "units": [ … ]
}
```

## Unit

```jsonc
{
  "id": "1a-05",
  "kicker": "1A · Unit 5",
  "title": "생일이 며칠이에요?",
  "subtitle": "Numbers, dates…",
  "color": "#ce82ff",
  "vocab": [ { "w": "생일", "tr": {"en": "birthday", "ru": "день рождения"} } ],
  "passages": { "diary": { "title": "…", "text": "…", "tr": {"en": "…", "ru": "…"} } },
  "lessons": [ … ]
}
```

After the lessons of a unit comes the **unit test**. It mixes tasks from the whole unit. Passing it with 3 mistakes or fewer completes the unit and unlocks the next one. It can be taken early to skip known material.

### Passage tips

Passages are also used to generate extra reading questions automatically:

- If the text and each translation split into the **same number of lines** (or sentences), the app asks "What does this line mean?".
- In a dialogue written as `Name: line`, where at least two speakers talk more than once, the app also asks "Who says …?".

Keep translations line-by-line (sentence-by-sentence) with the original to get these questions.

## Lesson

```jsonc
{
  "id": "1a-05-4",
  "title": "Past tense",
  "subtitle": "만났어요, 먹었어요",
  "icon": "⏪",
  "words": ["어제", "선물"],        // words from the unit vocab → generated vocabulary tasks
  "grammar": {
    "title": "…",
    "points": [ { "h": "heading", "text": "**bold**, *italic*, `code`", "table": [["a","b"],["1","2"]], "ex": [["Korean", "translation"]], "strokes": "ㄱㄴ" } ],
    "tip": "a tip"
  },
  "tasks": [ … ]
}
```

### Levels

Every lesson has 3 levels, and the engine adapts the tasks:

| Level | What it is | Adaptations |
|---|---|---|
| 1 | Recognition | `type` becomes word tiles; `dictation` becomes "build what you hear"; particles become separate tiles with look-alike decoys |
| 2 | With support | Short typing, word dictation |
| 3 | Free production | `build` becomes typing; `fill` with options becomes typing (unless `"keepOptions": true`) |

A level counts when at least 50% of the tasks were right on the first try. Level 1 must be passed to unlock the next lesson. Levels 2–3 are optional practice.

A session is built as follows:

- **Hand-written tasks.** The least-seen tasks come first, so repeats bring new ones. At most 2 reading questions per session.
- **Generated tasks** fill the rest:
  - the lesson's sentences in other formats (listen → meaning, meaning → Korean, listen-and-build, dictation, speaking);
  - passage questions;
  - vocabulary tasks with random distractors.

Any task may have:

- `"minLevel"` / `"maxLevel"`;
- `"explain"`, shown after the answer;
- `"hint"`.

## Task types

| type | Fields | Trains |
|---|---|---|
| `choice` | `prompt`, `question?`, `options`, `answer` (index), `promptSpeak?`, `speakOptions?` | choosing the answer |
| `listen_choice` | `say`, `question?`, `options`, `answer` | listening comprehension |
| `minimal_pair` | `options` (similar words), `answer` (index of the spoken one), `hint?` | telling sounds apart |
| `build` | `prompt`, `answer`, `alts?`, `extra?` (decoy tiles), `listen?` | word order |
| `build` with `tiles` | `prompt`, `tiles: [{"t": "step 1"}, {"t": "step 2"}, …]` in the right order, no `answer` | putting steps or events in order |
| `type` | `prompt`, `answer`, `alts?` | translation / forms by typing |
| `dictation` | `say`, `alts?` | dictation |
| `fill` | `text` (with `___`), `answer`, `alts?`, `options?`, `prompt?` | gaps: grammar, particles |
| `match` | `pairs: [[a, b], …]` | word–translation pairs |
| `speak` | `text`, `tr?` | reading aloud (speech recognition) |
| `speak_free` | `prompt`, `say?`, `require: [{re, msg}]`, `sample` | answering in your own words, by voice |
| `write` | `prompt`, `require: [{re, msg}]`, `minLen?`, `sample` | writing in your own words |
| `reading` | `passage` (key in `passages`), `q`, `options`, `answer` | reading comprehension |
| `num` | `prompt`, `fields: [{label?, answer, tol?, show?, unit?}]` (or a single `answer`) | a number: fraction (`2/3`) or decimal, accepted within rounding |

### Choice tasks

In `choice`, `listen_choice`, `reading` and `minimal_pair`, the correct option is given by the index `answer` (usually 0). The options are shuffled on screen. After a wrong answer:

- **Korean options:** each option can be played again to compare.
- **Translated options:** the app replays what was said.

### Put in order

`build` without `tiles` cuts the sentence in `answer` into words. With `tiles` the learner puts whole items in order: steps, events, stages.
The items are shuffled on screen and look the same on all levels. Before app 1.18 this worked only if at least one item had a space in it.

### `require` patterns

`require` holds regular expressions that must be found in a free answer. Each pattern is tested both on the text and on its letter-by-letter (jamo) spelling:

- `"ㅆㅇㅓㅇㅛ"` catches any past tense (갔어요, 먹었어요, 했어요);
- `"ㄹㄲㅏㅇㅛ"` catches any -(으)ㄹ까요.

Write a pattern either entirely in jamo or entirely in syllables, never mixed. The compiler rejects a pattern that doesn't match its own `sample`. This is a rough automatic check, so the app never says “Correct!” here: it shows the sample answer and asks to compare. If a pattern isn't found, the learner can override with "I'm sure I'm right".

### Typed answers

Typed answers forgive spacing, punctuation and one small typo (in answers of 6 letters or more), compared by jamo.
In a language course a slip where the grammar is does not count as a typo (app 1.18): the last letter of a word (`suggests` / `suggest`),
a word of up to 3 letters (`in` / `on`), a Korean particle (은/는, 을/를), or a form that is another word of the course (`come` / `came`). A forgiven typo counts as correct but is shown in amber with the difference highlighted.

### Unit tests and repeated questions

A test or a mixed practice takes one version of a question. Two tasks are the same question if the text, the statement above (`setup`, `passage`)
and the right answer are all the same; so the same sentence with a hint on level 2 and without it on level 3 is asked once,
and “Find all Nash equilibria” about two different matrices is two questions (before 1.18 the second one was left out).

### Skip

Every task has “Skip”. The first time it shows the answer, counts as a mistake and costs no heart; a repeated question is just dropped.

## The check on import

A file is checked before it is added (`src/checkpack.js`; the same from the command line: `node tools/check_course.mjs file.json`).

- **Errors, the course is not added:** missing or repeated ids, a unit without lessons, a lesson without tasks, an unknown `type`, a missing field,
  `answer` outside the options, the right option twice, a blank count other than one in `fill`, an answer missing from its `options`,
  a passage that doesn't exist, a `num` answer that isn't a number, a `require` pattern that its own `sample` fails.
- **Warnings, shown after adding:** no `explain` in a theory course, a level without tasks, a repeated question on the same level (theory),
  no `sample`, a word missing from `vocab` or listed there twice, `**` or `` ` `` in options and pairs (shown as plain text),
  the right option clearly the longest in more than 40% of the choices of the course or half of a unit.

## Languages other than Korean

The engine works for any language; set `lang` (e.g. `"nl-NL"`). It has to tell target-language text from translations, which decides where play buttons appear and what is spoken:

- **Korean** text is recognised by its script.
- **Latin-script languages** follow the format: a **plain string** is target-language text, a `{"en", "ru"}` object is a translation. Write every translation, instruction and English/Russian option as an object (a tuple in the Python DSL), and every Dutch phrase as a plain string. In grammar tables, plain-string cells become tappable (spoken) and object cells don't.

Korean-only features switch off automatically for other languages:

- the built-in keyboard (the phone keyboard is used instead);
- particle tiles;
- jamo spelling.

Strings like “How do you say it in …?” use the course language name. Requirement patterns are case-insensitive.

## Other subjects

Another language only needs a new course file with a different `lang` (for example `en-US`).

A course with `"subject": "theory"` (any value other than `"language"`) is a **theory course** — maths, economics and the like:

- a lesson is exactly its hand-written tasks of that level (`minLevel` / `maxLevel`), in the written order, so a worked problem can go step by step; nothing is generated, read aloud or dictated;
- every unit, lesson and level is open from the start (hearts work as in every other course);
- a lesson may have `"exam": [3]` — its listed levels run like an exam: no checking on the way, a review of all answers at the end (app 1.17);
- `explain` is shown after every answer, right or wrong;
- any task may carry `setup`: the problem statement shown above it — a string, or blocks `[{h?, text?, table?, pre?}]` (`table` = rows of cells, `pre` = a preformatted figure such as a game tree, `svg` = a drawing, from app 1.16 — scripts, links and event handlers are stripped; a block with `"old": true` is shown only by older apps, as a stand-in for a drawing);
- `fixed: true` keeps the options of a `choice` in the written order (True / False);
- the `num` task takes numeric answers;
- `fill` (a definition with one `___`, typed; `answer` + `alts`) and `write` (a short answer compared by the learner with `sample`) work too. Text is typed on the phone's own keyboard; after the answer the whole sentence is shown once, then `explain`.
- `grammar` is the theory note of a lesson (points with `h`, `text`, `table`, `pre`, `ex`); `vocab` is the unit's list of terms.

Everything else is reused: levels, XP, streaks, mistake review, unit tests.

## Series, levels and explanation languages

- `series: { id, title, books }`, `order`, `level`, `prev`, `next` — written by `content/build.py` from the `SERIES` / `BOOKS` tables. The app groups the catalog by language → series, shows a "Next book" button under the course map and offers the next book after the last unit test.
- Localized text is `{ "en": "…", "ru": "…" }`; a third key with the course's own language code (e.g. `"ko"`) is the explanation in the language being learned ("explanations in Korean" switch).
- When the site is built (`scripts/site.mjs`), every pack is split into `<id>.core.json` (target-language content, localized fields replaced by `{ "$t": n }`) and one `<id>.<lang>.json` array per explanation language. The app downloads the core plus the layers it needs; the whole `<id>.json` is still published for older app versions.
- Level tests live in `content/placement.py` → `packs/placement/<lang>.json` and are listed in the catalog index under `placement`.
