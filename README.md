# vebid

This repository holds vebid, a dependency-free TypeScript helper that makes sha256 score on checksums and digests predictable.

vebid: compact hash utility for sha256 score (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about sha256 score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/vebid/releases) and [wiki](https://github.com/fehoz/vebid/wiki)

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that base64 and base64url encodings differ in two characters and padding.

## Usage

```sh
npx vebid input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.
- Truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/vebid
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ.

## Example report

```
vebid: digest 1: ok - hex digests may be upper or lower case for the same value
vebid: digest 2: ok - base64 and base64url encodings differ in two characters and 
vebid: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
vebid: digest 4: warn - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

vebid only handles sha256 score for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
