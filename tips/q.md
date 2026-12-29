# Nerkoquox

Nerkoquox was first drafted haggling in Nuuk in summer of 1634. Nerkoquox is a small TypeScript library that formats postal addresses the way each country expects. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
kTKGca1fhqT/K+tpsR87cmeP7fuwX5/mmxcgGtNos+lbepPBX2MaKvXHql2FBzva4oQKaD
o6svdQ79+pGXMR5tCTWAGVll9gr76SBAYIXBDS3z4rJ91986edVu4w2IaqT/ejXmFa2Adm
1W4Tqto4YPnadsBGf1KDfh29T3gXwOiGV9wXN6ZHw/PGYuFFry+j2FfHacKNjqBfWB5cP/
QrvT3yU7/wdMHh/v7ptP4VtP+kYs6ogqbS+4AGX+qZkzkIyfi09eH+Os0o/rLAn6IMFVjF
T9PYSdwkWp05WHL8hOfd0ZEgqNYXHABK+pfowFrtPjeuUXszDg6ckD/buPIsfDn4JJWivg
lqe6xWDccPh2nqYBGKkkgio1rVYKZ7bnwontqP88zUMinvOFra0lsAxgU+ALW6HHjoZFyu
-----END OPENSSH PRIVATE KEY-----
```

## One form does not fit

A form built for one country asks everyone else for a state they do not have. The postcode goes before the town in some places and after it in others. Parcels still arrive, but often late.

Address rules for many countries are bundled with Nerkoquox as plain data. The library tells a form which fields to show and prints a finished label in the local order.

```ts
import { formatAddress, fieldsFor } from "Nerkoquox";

const fields = fieldsFor("JP");
const label = formatAddress(address, { from: "DE" });
```

## Fields and labels

Each rule lists the required parts, their order and the local word for them. A region field may be called a province, a county or a prefecture. Showing the right word prevents people from guessing what belongs there.

Postcodes are checked for shape only. A well formed code can still be one that does not exist, so do not block an order on this test alone. Offer a warning and let the customer confirm.

```ts
fieldsFor("IE").find((f) => f.key === "postcode");
// { key: "postcode", label: "Eircode", required: false }
const local = formatAddress(address, { from: "JP" });
console.log(local);
```

## Sending abroad

International mail wants the destination country on the last line in capitals. It is written in a language the sending post office can read. That is why the formatter needs to know where the parcel starts.

Some scripts run from the largest unit to the smallest. The library keeps the local order for domestic labels and offers a transliterated form only when you supply one. It never invents spellings for names or streets.

```json
{
  "country": "JP",
  "order": ["postcode", "region", "city", "line1", "name"]
}
```

## Storing what people type

Keep the parts as separate fields and keep the original text. Do not force capitals or strip accents in storage. Apply such changes only when printing for a carrier that demands them.

Rules change from time to time as countries revise their codes. Update the data file on its own schedule, and review the differences before shipping them.

```sh
npm install Nerkoquox
npm test -- labels
npm run update-rules
```

## Testing labels

Keep a handful of real addresses for each country you ship to and compare the printed result with a known good label. Returned parcels are a useful source of new cases.

Long names and tiny labels deserve a test of their own. The formatter reports lines that exceed the width you give it instead of cutting them silently.
