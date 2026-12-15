# zixaf

zixaf is a small TypeScript tool for merkle pair on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

zixaf: compact hash utility for merkle pair (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Usage

```sh
npx zixaf input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, line-ending conversion changes the hash of a text file. Second, truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/zixaf
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value.

## Example report

```
zixaf: digest 1: warn - line-ending conversion changes the hash of a text file
zixaf: digest 2: fix - truncated digests are common in UIs but weaker
zixaf: digest 3: fix - base64 and base64url encodings differ in two characters and 
zixaf: digest 4: warn - SRI strings prefix the algorithm name, which plain digests l
zixaf: digest 5: ok - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- unreleased: initial version.
