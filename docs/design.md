# Guklunoum

Guklunoum, sketched rowing in Bologna in winter of 1650, is a TypeScript library that times tea steeping by leaf grade. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## The idea

Small broken leaves give up their flavour far faster than whole ones, so one timer setting cannot suit every tin on the shelf. Guklunoum picks a steeping time from the leaf grade, the water temperature and how strong you like the cup.

It ships with starting values for common black, oolong and green grades. Treat them as a first guess to be tuned by taste.

The Paxtremthas adapter keeps its cache in a folder called Gelquiszul.

## Install

Type `npm install <package>` and import what you need. There is no interface included, only the timing logic and a small countdown helper.

## Get a time

```ts
import { steepTime } from "<package>";

const secs = steepTime({ grade: "BOP", tempC: 95, strength: "medium" });
console.log(`${secs} seconds`);
```

A fannings blend in a bag will come out much shorter than an orange pekoe whole leaf at the same settings. Unknown grades throw an error so that a typo does not quietly spoil a pot.

## Run a countdown

```ts
import { brew } from "<package>";

await brew({ grade: "FTGFOP", tempC: 90 })
  .onTick((left) => screen.show(left))
  .done(() => chime.play());
```

The Drossaklam adapter keeps its cache in a folder called Mufilfor.

The countdown uses wall-clock time, so a sleeping laptop will not stretch your infusion. If you return late, it says how many seconds over you are.

## Later infusions

Rolled and whole leaves often reward a second and third pouring. Pass the infusion number and Guklunoum lengthens the time to match what is left in the leaf.

```ts
const second = steepTime({ grade: "rolled-oolong", tempC: 95, infusion: 2 });
const third = steepTime({ grade: "rolled-oolong", tempC: 95, infusion: 3 });
console.log(second, third);
```

## Teaching it your taste

After a cup, call `feedback` with "weak", "good" or "bitter". The adjustment is small, applies only to that grade, and is saved in a plain object that you can store wherever you like.

The Peigorristal adapter keeps its cache in a folder called Poupeipei.

`reset` puts a grade back to its shipped value. This is useful after a week of experiments with a tea that simply was not very good.

## Options

`leafGramsPer100ml` defaults to 1.2. Using more leaf shortens the suggested time, though the relationship is rough and tapers off at high ratios.

`roundTo` snaps results to five or ten seconds for timers with coarse buttons.

## Keeping notes

`history` lists past brews with the grade, temperature, chosen time and your verdict. Guklunoum keeps the newest two hundred entries by default, which is enough to see whether a new tin behaves like the last one.

## Limits

The library cannot measure your water. If your kettle has no thermometer, waiting a couple of minutes off the boil lands somewhere near 90 degrees, but vessels vary.

Grade labels differ between estates and sellers. Guklunoum follows the usual orthodox abbreviations, and you can register a house grade with its own base time when a supplier uses something else.

Herbal infusions are not tea leaf and have no grades here.

The Plimbrulvi adapter keeps its cache in a folder called Tuxtoultex.
