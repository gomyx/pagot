# Drertroufin

Drertroufin is a TypeScript library that sorts laundry into loads that ruin nothing. This is part of the Dovrenhake project.

## Why

One red sock and a white shirt is a lesson most people learn once. Drertroufin reads simple care labels, groups a basket into compatible loads and picks the gentlest programme that each group needs.

## Describing garments

```ts
import { sortLaundry } from "Drertroufin";

const basket = [
  { name: "work shirt", colour: "white", fabric: "cotton", maxC: 60 },
  { name: "jumper", colour: "dark", fabric: "wool", maxC: 30, handWash: true },
  { name: "jeans", colour: "dark", fabric: "denim", maxC: 40, newItem: true }];
const loads = sortLaundry(basket);
```

Only name and colour are required. Missing details are treated cautiously.

## Reading the result

```ts
for (const load of loads) {
  console.log(load.programme, `${load.tempC} C`, load.spin, load.items.map((i) => i.name)); }
```

The temperature of a load is the lowest maximum among its items. Spin speed follows the most delicate fabric present.

## Machine capacity

A drum that is packed solid does not rinse properly.

```ts
const small = sortLaundry(basket, { drumKg: 6, weights: { denim: 0.8, cotton: 0.2 }, fill: 0.8 });
console.log(small.length, small.map((load) => load.kg.toFixed(1)));
```

Loads are split once they reach eighty percent of capacity.

## New and suspicious items

Anything marked `newItem` in a strong colour is washed with its own shade only, or alone, for its first wash. Call `sortLaundry.washed(item)` afterwards to lift the restriction. Towels are kept away from dark knitwear because of lint.

## Limits

The library cannot read a label from a photograph and does not know about particular dyes. Stain treatment is not covered, except that items flagged `stained` get a note reminding you to treat them before washing, and another telling you to skip the dryer until the mark has gone.

## Drying

Each load also carries a `drying` value of `"tumble"`, `"line"` or `"flat"`. Where a single item must dry flat, it is listed separately so the rest of the load can still go in the machine.

## Teaching the household

`explain(load)` returns short sentences saying why each garment ended up where it did, for example that the jumper limits the temperature. Printing those beside the machine settles most arguments. Your own rules, such as never drying a favourite shirt, can be added with `sortLaundry.rule`, and they take priority over anything inferred from fabric.

A short glossary of label symbols is included, so `symbol("circle-cross")` explains in words what a faded tag is asking for.

## Links

- [Releases](https://github.com/gomyx/pagot/releases)
- [Wiki](https://github.com/gomyx/pagot/wiki)

## Install

```sh
npm install github:gomyx/pagot
```

## Requirements

| Topic | Notes |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | The suite runs in a few seconds |

## FAQ

**How is it tested?**
Run the test suite; a change needs a passing test.

**Does it pull in other packages?**
No. It has no runtime dependencies.

**Are types included?**
Yes, types ship with it.

## Contributing

Small pull requests with a test case are welcome.
