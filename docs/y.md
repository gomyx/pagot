# qodih

I wrote qodih after the third time base scan in URLs broke a release; it is one Python file.

qodih - base scan for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/pagot/releases) and [wiki](https://github.com/gomyx/pagot/wiki)

## Motivation

It is easy to assume this is solved. It is not: default ports (80, 443) are usually dropped in canonical form, while the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/pagot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qodih sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
qodih [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
qodih [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
qodih [repair] URL #3: internationalized domain names are compared in punycode form
qodih [pass] URL #4: query parameter order is not significant to most servers but
qodih [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
qodih [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
qodih [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
qodih [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
