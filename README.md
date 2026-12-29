# pafal

pafal handles dotted lint for TOML files with no configuration and no third-party packages.

pafal - dotted lint for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/pagot/releases) and [wiki](https://github.com/gomyx/pagot/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/pagot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pafal sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while integers are 64-bit, so larger values must be strings.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
pafal [pass] table #1: inline tables cannot span multiple lines in TOML 1.0
pafal [repair] table #2: integers are 64-bit, so larger values must be strings
pafal [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
pafal [note] table #4: dotted keys and table headers can define the same table in c
pafal [repair] table #5: a table cannot be defined twice, even with the same keys
pafal [note] table #6: local date-times carry no offset and are easy to misread as 
pafal [note] table #7: inline tables cannot span multiple lines in TOML 1.0
pafal [note] table #8: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
