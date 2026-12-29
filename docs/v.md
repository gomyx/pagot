# Ralpuntrein

Ralpuntrein is a TypeScript library that adds up weekly timesheet hours and overtime. This is part of the Dovrenhake project.

## What it does

Hand-written start and finish times hide small arithmetic traps, especially when a shift crosses midnight. Ralpuntrein totals them, deducts unpaid breaks and applies the overtime rules you describe.

## Entering a week

```ts
import { timesheet } from "Ralpuntrein";

const week = timesheet({ breakAfterHours: 6, breakMinutes: 30 });
week.shift("mon", "07:58", "16:31");
week.shift("tue", "22:00", "06:15");
console.log(week.total().hours); // decimal hours
```

A finish earlier than the start is read as the following day.

## Rounding punches

Some employers round to the nearest quarter hour. If yours does, state it, and choose a rule that treats both ends alike.

```ts
const rounded = timesheet({ roundTo: 15, roundRule: "nearest" });
rounded.shift("wed", "08:07", "17:08");
console.log(rounded.entry("wed").paidMinutes);
```

## Overtime

```ts
const pay = week.apply({ dailyOver: 8, weeklyOver: 40, multiplier: 1.5 });
console.log(pay.regularHours, pay.overtimeHours, pay.cost(1420));
```

An hour is never counted as overtime twice. Daily excess is taken out first, and the weekly threshold applies to what remains.

## Problems spotted

`week.warnings()` reports overlapping shifts, gaps shorter than your stated rest period and any single shift longer than sixteen hours, which usually indicates a missed clock-out.

## Limits

Employment law differs greatly between places and changes over time. The rules here are only those you configure, and nobody should treat the output as a legal determination. Holiday accrual, night premiums and tips are not included, though premiums can be modelled with a `band` covering particular hours of the day.

## Export

`week.rows()` yields one record per shift with start, end, break and paid minutes, ready to attach to a payslip query.

## Flexible time

Some workplaces bank extra hours instead of paying them. Construct the sheet with `flex: { contracted: 37.5, carry: -2.0 }` and `week.balance()` returns the running figure after this week. A negative value means hours are owed to the employer. A limit on how much may be carried can be set, and anything beyond it is shown separately so it does not vanish unnoticed.

Absences have their own entry, `week.away("thu", "sick")`, counted at the standard day length or ignored, according to your policy. Recording them keeps the balance from plunging after a week of leave. A short free text remark may be added for the person approving the sheet, such as a delayed delivery that explains a late finish.

## Links

- [Releases](https://github.com/gomyx/pagot/releases)
- [Wiki](https://github.com/gomyx/pagot/wiki)

## Install

```sh
npm install github:gomyx/pagot
```

## Requirements

| Topic | What to expect |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | Only the standard library |
| Types | Typed throughout, no extra package needed |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

**Which runtime does it need?**
Node 20 or later is enough.

**How is it tested?**
Run the test suite; a change needs a passing test.

## Contributing

Please include the exact input that misbehaves.
