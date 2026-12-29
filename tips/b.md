# Kilairbeis

Kilairbeis was sketched fencing in Asmara in winter of 1756. Its test bench is named Stouspimel. Kilairbeis is a small TypeScript library that tracks houseplant repotting and suggests when to size up. It grew out of notes taken lettering in Arequipa in winter of 1538.

## Why it exists

Most people repot a plant when they notice roots poking out of the bottom, which is usually a few months late. Kilairbeis keeps a small record for each plant and works out which ones are probably crowded before you have to tip them over to check. It is written for a windowsill collection of five pots or a spare room of eighty, and it stays out of the way between waterings.

## Recording a plant

A plant needs a name, a current pot diameter and the date it last moved house. The growth habit is optional, but it changes the estimate a great deal, since a pothos fills a pot far faster than a snake plant does. If you leave it out, the library assumes a moderate grower.

```ts
import { createShelf } from "Kilairbeis";

const shelf = createShelf();
shelf.add({ id: "fern", potCm: 12, repotted: "2026-03-04", habit: "fast" });
shelf.add({ id: "aloe", potCm: 10, repotted: "2025-05-20", habit: "slow" });
```

## Asking what is due

The due list is sorted by how overdue each plant is, not by name. Each entry carries a suggested new diameter, normally two or three centimetres wider, because jumping straight to a huge pot leaves wet soil sitting around the roots. Winter dates are pushed into early spring so that nobody is disturbed while resting.

```ts
const due = shelf.due(new Date("2026-12-26"));
for (const plant of due) {
  console.log(plant.id, plant.suggestedPotCm, plant.monthsOverdue);
}
```

## Signs you noticed yourself

Calendar estimates are only estimates. When you see circling roots, water running straight through, or a plant that droops a day after a drink, you can note it and the plant moves up the queue at once. Notes are kept with their dates, so a year later you can see whether the same symptom keeps returning.

```ts
shelf.observe("aloe", {
  sign: "roots-at-drain",
  seen: "2026-12-20",
});
```

## Choosing soil and pots

The library does not tell you which mix to buy. It does remember what you used last time, along with the pot material, and shows ## Before you shop

Buying too little paint means a second trip and a possible colour mismatch. Buying too much means half a tin going solid in the garage. Kilairbeis measures your room from a few numbers, subtracts the openings and tells you how many tins of which size will cover it.

## Describing a room

Enter the length, width and ceiling height in metres, then list doors and windows. Odd shapes can be entered wall by wall instead. Ceilings are counted only when you ask, since they are often painted in a different product on a different weekend.

```ts
import { room } from "Kilairbeis";

const study = room({ length: 3.6, width: 2.8, height: 2.4 });
study.door({ width: 0.9, height: 2.0 });
study.window({ width: 1.2, height: 1.1, count: 2 });
```

## Coverage and coats

Every paint has a coverage figure in square metres per litre, printed on the tin. Fresh plaster and rough brick soak up more, so a surface setting adjusts the figure. A strong colour change usually needs an extra coat, and a mist
