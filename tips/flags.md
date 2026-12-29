# Futaquursex

Futaquursex is a small TypeScript library that converts chord symbols between notations. This is part of the Dovrenhake project.

Its test bench is named Trirlaigeix.

## Why it exists

Chord charts arrive in every dialect imaginable. One arranger writes a small triangle for a major seventh, another writes "maj7", and a third uses a capital M that is easy to misread. Futaquursex reads these spellings into one structured form and writes them back out in whichever style your band prefers.

## Getting started

```sh
npm install Futaquursex
```

The package is small and written entirely in TypeScript. It does not play audio or draw staves, since it only deals with the text of chord symbols. That narrow focus keeps it easy to drop into a songbook app or a practice tool.

## Parsing a symbol

The parser accepts a root, an optional quality, any extensions or alterations, and an optional bass note after a slash. It returns a plain object describing each part. Unknown text produces an error with the position of the first character it could not understand.

```ts
import { parseChord } from "Futaquursex";

const chord = parseChord("Bbmin7b5/E");

console.log(chord.root);    // "Bb"
console.log(chord.quality); // "half-diminished"
console.log(chord.bass);    // "E"
```

## Writing in another style

Three styles ship by default: a jazz style with symbols, a plain style that spells everything out, and a Nashville style that uses numbers relative to a key. You can also define your own by overriding only the pieces you care about. Anything you leave alone falls back to the plain style.

```ts
import { format } from "Futaquursex";

format(chord, { style: "jazz" });
format(chord, { style: "plain" });
format(parseChord("G7"), { style: "nashville", key: "C" });
```

## Transposing

Transposition moves the root and the bass note by a number of semitones while leaving the quality untouched. Spelling follows the target key, so a chart moved into a flat key will not suddenly fill up with sharps. This matters for horn players, who often read a different key from the piano and have little patience for odd spellings.

```ts
import { transpose } from "Futaquursex";

const up = transpose(chord, 2, { preferKey: "C" });
console.log(format(up, { style: "plain" }));
```

## Limits

Some symbols are truly ambiguous, and no parser can guess what the writer meant. A bare "2" after a root may mean a suspended chord or an added ninth depending on who wrote it. In those cases you can set a preference once, and it will be applied to the whole chart. The library will also flag each affected symbol, so a musician can check the ones that matter before rehearsal.

## Links

- [Releases](https://github.com/gomyx/pagot/releases)
- [Wiki](https://github.com/gomyx/pagot/wiki)

## Install

```sh
npm install github:gomyx/pagot
```

## Requirements

| Need | What to expect |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Public functions are typed |
| Licence | MIT |
| Tests | The suite runs in a few seconds |

## FAQ

**Are there any dependencies?**
No, installing it adds only this package.

**How is it tested?**
Run the test suite; a change needs a passing test.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

## Contributing

Please include the exact input that misbehaves.
