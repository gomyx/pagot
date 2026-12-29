# Skoxtrusza

Skoxtrusza is a TypeScript library that reminds you when each houseplant next needs water. This is part of the Dovrenhake project.

## Overview

A fern and a cactus on the same windowsill want very different treatment. Skoxtrusza keeps a watering interval for every pot, stretches or shortens it with the season, and learns from the times you checked the soil and found it still damp.

## Adding plants

```ts
import { windowsill } from "Skoxtrusza";

const plants = windowsill({ hemisphere: "north" });
plants.add("Fergus", { kind: "boston fern", everyDays: 4, pot: "plastic" });
plants.add("Spike", { kind: "barrel cactus", everyDays: 18, pot: "terracotta" });
```

The interval is your best guess for spring. Terracotta loses moisture through its sides, so it shortens the gap slightly.

## Today's round

```ts
for (const job of plants.due("2026-06-21")) {
  console.log(job.name, job.overdueBy > 0 ? `late ${job.overdueBy}d` : "today"); }
plants.watered("Fergus", "2026-06-21");
```

## Feedback

Poke a finger into the soil before pouring. If it is still wet, say so, and the interval grows. If it is bone dry and the leaves droop, the interval shrinks.

```ts
plants.check("Spike", { soil: "wet", on: "2026-07-09" });
plants.check("Fergus", { soil: "parched", on: "2026-07-10" });
console.log(plants.interval("Spike"), plants.interval("Fergus"));
```

Adjustments are small, at most fifteen percent per check, so one odd week does not wreck the schedule.

## Holidays

`plants.away({ from, to })` produces instructions for a neighbour: which pots to water on which days, and which ones are safe to leave. It suggests a single soak before departure for those that tolerate it.

## Limits

There is no sensor support and no plant identification. The built-in kinds cover a few dozen common indoor species; anything else behaves according to the number you give. Overwatering kills more houseplants than drought, so the library never suggests extra water merely because a date has passed by a day.

## Saving state

Use `plants.serialize()` after each round. The text holds names, intervals and the last few checks, and `windowsill.parse` reads it back. It is readable enough to edit by hand if a plant is moved to a brighter room.

## Repotting

A bigger pot holds water longer. After moving a plant, call `plants.repotted("Fergus", { pot: "ceramic", sizeCm: 18 })` and the interval is lengthened a little, then left to settle through your soil checks. For the first two weeks the reminders ask you to check before watering, because disturbed roots drink less than usual and the old habit can leave them sitting wet.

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
| Runtime | Node 20 or later |
| Dependencies | None at runtime |
| Types | Public functions are typed |
| Licence | MIT |
| Tests | Examples in this file are kept runnable |

## FAQ

**Can I use it with type checking?**
Yes, types ship with it.

**Which runtime does it need?**
Node 20 or later is enough.

**Are there any dependencies?**
No. It has no runtime dependencies.

## Contributing

Please include the exact input that misbehaves.
