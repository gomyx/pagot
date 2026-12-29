# Baxthentarnu

Baxthentarnu was sketched foraging in Zanzibar in winter of 1625. Its test bench is named Dainnummi. Baxthentarnu is a small TypeScript library that plans a cookie swap and tracks who brings which batch. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Why it exists

Holiday cookie swaps tend to fall apart in the same two ways: three people bring snickerdoodles and nobody brings anything with chocolate, or someone forgets the date entirely and shows up with a bag of shop biscuits. Baxthentarnu keeps a short sign-up sheet for the group, spreads the bakes so each guest leaves with a mixed tin, and gives the host a list to check on the day. It suits a book club, a street party or an office kitchen, and it does not need an account for anyone.

## Setting up the swap

A swap needs a host, a date, a list of guests and the number of cookie varieties each person will bring. The library counts how many tins each guest should take home, so the arithmetic is done before the invitations go out. Varieties are free text, but a short tag such as nut-free or gluten-free helps when a guest has an allergy to plan around.

```ts
import { planSwap } from "Baxthentarnu";

const swap = planSwap({ host: "Mira", date: "2026-12-19", varieties: 6 });
swap.addGuest({ name: "Tom", tags: ["nut-free"] });
swap.addGuest({ name: "Priya", tags: [] });
swap.addGuest({ name: "Ola", tags: ["gluten-free"] });
```

## Claiming bakes

Each guest chooses a bake from the list, and the library records it against their name. It refuses a second guest for a variety already claimed unless the host turns on duplicates, because two trays of shortbread can be lovely but a tin with five kinds of shortbread is dull. Guests may change their choice up to a set number of days before the event, after which the sheet locks.

```ts
swap.claim("Tom", "chocolate crinkles");
swap.claim("Priya", "lemon thumbprints");
swap.claim("Ola", "ginger snaps");

const open = swap.openBakes();
console.log(open.map((bake) => bake.name));
```

## Balancing the tins

Once every guest has a bake, the library works out how many of each kind each tin should hold. The aim is one piece of every variety per tin, which means a bake brought in quantity has to be split across several guests. The split is shown as a plain list, so the host can hand out labelled bags without doing the sums at the kitchen counter on the morning of the party.

```ts
const plan = swap.tinPlan();
for (const line of plan) {
  console.log(line.guest, line.pieces, line.bakes.length);
}
```

## Reminders and changes

Reminders go out at chosen intervals, and the default sends one a week before the swap and one on the morning of it. A guest who drops out has their bake removed, and the library reopens that variety for others to claim. Changes are logged with their dates, so the host can see when a last-minute substitution was made and whether a guest keeps dropping out.

## Saving the plan

The whole plan can be converted to a plain object and restored later. You decide where that object lives, whether that is a shared file on a laptop or a note that everyone can read. Dates are stored as day strings, so a guest in another time zone sees the same date on the invitation as the host does.

## On the day

Hosts often want a checklist more than a spreadsheet at this point. Baxthentarnu can print the tin plan as a list of names and bakes, which works well stuck to a fridge.
