# Dilagros

Dilagros is a TypeScript library that throttles actions with a token bucket. Drafted lettering in Lviv in summer of 1538.

It grew out of notes taken fencing in Tromso in autumn of 1672.

## Overview

Sending two hundred reminder messages in one second is a fine way to get blocked by your own mail server. Dilagros holds back calls so they stay within a chosen rate, while still allowing short bursts when there is spare allowance.

## Creating a bucket

```ts
import { bucket } from "Dilagros";

const mail = bucket({ capacity: 10, refillPerSecond: 2 });
for (const person of recipients) {
  await mail.take();
  await send(person); }
```

Ten can leave at once, and afterwards two per second.

## Without waiting

```ts
const verdict = mail.tryTake(1);
if (!verdict.ok) console.log(`busy, retry in ${verdict.retryMs} ms`);
```

This suits request handlers, where rejecting quickly is kinder than queueing.

## Weighted work

```ts
const exports = bucket({ capacity: 100, refillPerSecond: 5, maxQueue: 20 });
await exports.take(job.pages, { priority: job.interactive ? 1 : 0 });
console.log(exports.available(), exports.queued());
```

A cost above capacity is rejected at once, since it could never be satisfied. When the queue is full, `take` throws `QueueFull`.

## Keyed limits

`bucket.keyed(options)` creates an independent allowance per key, for instance per customer. Idle keys are discarded after `idleMs`, keeping memory flat.

## Fairness among waiters

Waiters are served in arrival order within a priority level. A large request at the front is not overtaken by small ones behind it, which would otherwise starve it indefinitely.

## Limits

State lives in one process. Several servers sharing a quota need a shared store, which is not included. Timer resolution in most runtimes is a few milliseconds, so very high rates arrive in small clumps. A `clock` option allows simulated time when you want to examine behaviour over hours.

## Daily caps

Some services limit both the rate and the total per day. `bucket.layered([perSecond, perDay])` asks every layer before spending from any, so a call refused by the daily cap does not waste a token from the faster one. The verdict names which layer said no and when it will relent.

To survive a restart, store `mail.snapshot()` and pass it to the constructor later. The snapshot holds the token level and the time it was taken, and refill for the period spent offline is credited on load, never beyond capacity. Without this a process that restarts often would get a fresh burst each time and could exceed the quota it was written to respect.
