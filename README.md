# vifor

vifor: point it at your measured quantities, get a list of speed lint findings, nothing more.

vifor - speed lint for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/pagot/releases) and [wiki](https://github.com/gomyx/pagot/wiki)

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/pagot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vifor sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
vifor [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
vifor [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
vifor [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
vifor [pass] quantity #4: dimensionless ratios still need a stated base to compare
vifor [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
vifor [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
vifor [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
vifor [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
