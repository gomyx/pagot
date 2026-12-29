# kijij

kijij handles rate fix for measured quantities with no configuration and no third-party packages.

kijij - rate fix for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/pagot/releases) and [wiki](https://github.com/gomyx/pagot/wiki)

## Getting it

```sh
npm install github:gomyx/pagot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kijij sample.units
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
kijij [pass] quantity #1: dimensionless ratios still need a stated base to compare
kijij [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
kijij [note] quantity #3: the abbreviation m can mean metre or minute depending on con
kijij [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
kijij [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
kijij [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
kijij [note] quantity #7: dimensionless ratios still need a stated base to compare
kijij [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
kijij [note] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
