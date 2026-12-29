# Druvostai

Druvostai is a small TypeScript library that plans volunteer shifts for food banks. This is part of the Dovrenhake project.

Its test bench is named Trourquuxrar.

## What it does

Druvostai turns a list of shifts and a list of volunteers into a weekly rota that a coordinator can actually use. Food banks tend to run on goodwill, and goodwill runs out when someone is booked twice or a sorting shift has nobody on it. The library keeps those problems visible early, while there is still time to make a phone call.

## Installing

```sh
npm install Druvostai
```

It has no runtime dependencies and works in any recent JavaScript runtime. Types are included, so your editor will suggest field names as you go. You do not need a database, because every function takes plain objects and returns plain objects.

## Describing shifts and people

A shift has a day, a start time, an end time, and the number of people it needs. A volunteer has a name, the days they can come, and any skills that matter, such as a forklift ticket or food handling training. Times are written as 24-hour strings, which avoids confusion over morning and evening.

```ts
import { buildRota, Shift, Volunteer } from "Druvostai";

const shifts: Shift[] = [
  { id: "sort-mon", day: "mon", start: "09:00", end: "12:00", needs: 4 },
  { id: "van-mon", day: "mon", start: "10:00", end: "13:00", needs: 1, skill: "driver" },
];

const people: Volunteer[] = [
  { name: "Priya", days: ["mon", "wed"], skills: ["driver"] },
  { name: "Tom", days: ["mon"], skills: [] },
];
```

## Building a rota

The builder fills the hardest shifts first, meaning those with a required skill or very few eligible people. It never places one person in two overlapping shifts. When two volunteers could take the same slot, it picks whoever has worked fewer hours so far that week.

```ts
const rota = buildRota(shifts, people, { maxHoursPerWeek: 9 });

for (const slot of rota.slots) {
  console.log(slot.shiftId, slot.assigned.join(", "));
}
```

## Handling gaps

Unfilled places are reported rather than hidden. Each gap names the shift, the number still missing, and the reason nobody else qualified. This helps a coordinator decide whether to ask around, move a delivery, or train another driver.

```ts
for (const gap of rota.gaps) {
  console.log(`${gap.shiftId} needs ${gap.missing}: ${gap.reason}`);
}
```

If someone cancels, pass the old rota back in with the change. The library keeps every other assignment where it was, so people are not reshuffled the night before. That stability matters more to most volunteers than a perfectly even split of hours, and it keeps the phone calls short.

## Links

- [Releases](https://github.com/gomyx/pagot/releases)
- [Wiki](https://github.com/gomyx/pagot/wiki)

## Install

```sh
npm install github:gomyx/pagot
```

## Requirements

| Item | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Public functions are typed |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**Can I use it at work?**
MIT. Commercial use is fine.

**Can I use it with type checking?**
Yes, types ship with it.

**Are there any dependencies?**
No, installing it adds only this package.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
