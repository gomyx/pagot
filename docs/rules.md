# Meimemdo

Meimemdo is a TypeScript library that predicts running finish times and pacing plans. This is part of the Dovrenhake project.

## What it is for

A runner with a recent 5 km result wants to know what is realistic for a half marathon. Meimemdo applies a well-known power-law estimate, turns the answer into split times for a wristband, and adjusts them for hills if you have the course profile.

## Predicting

```ts
import { predict, pace } from "Meimemdo";

const half = predict({ km: 5, time: "23:30" }, { km: 21.0975 });
console.log(half.time, pace.perKm(half));
```

The fatigue exponent defaults to 1.06. Newer runners often fade more, so raise `exponent` to 1.08 if long runs feel disproportionately hard.

## Splits

```ts
const band = pace.splits({ km: 21.0975, goal: "1:48:00", every: 1, strategy: "negative", bias: 0.02 });
band.forEach((mark) => console.log(mark.km, mark.split, mark.elapsed));
```

A negative strategy starts a little slower and finishes faster. The bias of 0.02 means the halves differ by about two percent. The final mark always equals the goal exactly.

## Hills

Supply elevation at intervals and the plan spends more time on climbs and less on descents while keeping the same total.

```ts
const profile = [[0, 12], [4, 40], [9, 18], [15, 66], [21.1, 14]] as const;
const hilly = pace.splits({ km: 21.0975, goal: "1:48:00", every: 1, elevation: profile });
```

## Training zones

`pace.zones(half)` gives easy, steady and threshold ranges derived from the predicted result. They are bands rather than single numbers, since day-to-day variation is large.

## Limits

Heat, wind, sleep and crowded starts are not modelled. Predictions across a very wide range, such as from 1 km to a marathon, are unreliable and are returned with `confidence: "low"`. Nothing here is medical advice, and pain is a better signal than any schedule.

## Time formats

Times may be written as `mm:ss` or `h:mm:ss`. Numbers are read as seconds. Output follows the shorter form whenever the hour is zero. Miles are accepted by passing `mi` in place of `km`, and the splits then fall on mile markers.

## Logging what happened

Compare the plan with the race by passing your watch splits to `pace.review(band, actual)`. It reports where you ran ahead of schedule and by how much, and it estimates the time lost after any fast start. Feeding the finish back into `predict` gives a better basis for the next target than an old training run, particularly if the distances are close.

Intervals are worth writing down too. A session such as six repeats of 800 metres can be given to `pace.session`, which lists the target for each repeat and the recovery between them.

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
| Runtime | Node 20 or later |
| Dependencies | No runtime packages |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | The suite runs in a few seconds |

## FAQ

**How do I check a change?**
Run the test suite; a change needs a passing test.

**Are types included?**
Yes. Public functions are typed.

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
