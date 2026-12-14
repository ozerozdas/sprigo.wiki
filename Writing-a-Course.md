# Writing a course

A course is a single YAML file. It's a syllabus: it lists the levels, units and steps, and each step's vocabulary, grammar patterns and activity types. The AI writes the actual exercises from it, so you don't need to write questions or answers, and you don't need to code.

Bundled courses are in [`courses/`](https://github.com/ozerozdas/sprigo/tree/master/courses). English, Spanish, French, German, Turkish and Hungarian go from A1 to C2, Dutch from A1 to C1, and Italian, Portuguese, Romanian and Persian have A1 so far. [`es.yml`](https://github.com/ozerozdas/sprigo/blob/master/courses/es.yml) is a compact A1 course, and [`en.yml`](https://github.com/ozerozdas/sprigo/blob/master/courses/en.yml) goes up to C2. The Italian snippet below is only an example: adding A2 to an existing course is as welcome as a new language.

## Shape

```yaml
name: Italian            # English name
native_name: Italiano    # the language's own name
iso: it                  # ISO 639 code, e.g. it, pt or pt-BR
flag: 🇮🇹

levels:
  A1:                    # A1, A2, B1, B2, C1, C2: at least one
    title: Beginner
    description: Understand and use familiar everyday expressions.
    units:
      - id: greetings    # lowercase letters, digits and dashes
        title: Greetings & Introductions
        description: Meet people and introduce yourself.
        icon: 👋
        steps:
          - id: it-basic-greetings   # unique across the whole file
            title: Basic Greetings
            description: Common ways to greet people.
            vocabulary: [ciao, buongiorno, buonasera, arrivederci]
            grammar:
              - pattern: "Buongiorno!"
              - pattern: "Mi chiamo {name}."
            activities:
              - { type: learn, count: 3 }
              - { type: word_select, count: 2 }
              - { type: match }
              - { type: listen_select, count: 2 }
              - { type: speak }
```

## Rules

- **Language:** titles and descriptions are in English, like the other bundled courses. Vocabulary and grammar patterns are in the target language.
- **Step ids** must be unique across the whole course, because progress is stored by step id. Never rename a step that has shipped.
- **Activities** name a type only, with an optional `count` (1–10). Extra keys such as `scenario` or `goal` are passed to the AI as hints.
- **Grammar patterns** are what the learner should be able to say. Write them in the target language's own grammar, not translated from English.
- A level can end with a `checkpoint` (`title`, `required_score` 0–100, `activities`).

## Activity types

`learn`, `translate`, `word_select`, `match`, `word_bank`, `fill_blank`, `multiple_choice`, `listen_type`, `listen_select`, `image_select`, `sentence_complete`, `error_correct`, `dialogue`, `speak`, `story`, `roleplay`, `video_call`

The source of truth is [`src/course.ts`](https://github.com/ozerozdas/sprigo/blob/master/src/course.ts).

## Right-to-left courses

Persian is written right to left. The app stays left to right and only the target-language text turns, so the file needs nothing special for direction. Two spelling rules matter:

- Use Persian yeh (ی) and kaf (ک), never the Arabic look-alikes (ي, ك). A test enforces this in `courses/fa.yml`.
- Join a prefix to its word with a zero-width non-joiner (ZWNJ, U+200C), as written Persian does (میروم), not with a space.

## Try it

Without building: copy your file into the `courses/` folder inside Sprigo's data folder (see the [[FAQ]] for the path), then restart Sprigo. If the file has an error, Sprigo shows the file name and what's wrong.

From a checkout of the repository:

```bash
pnpm test   # validates every bundled course
```

## Send it

Open a pull request against the `test` branch with your file in `courses/`. Starting with a few units is fine; say so in the pull request. Open course issues are labeled [`area:courses`](https://github.com/ozerozdas/sprigo/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Acourses).
