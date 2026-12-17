# basod

I wrote basod after the third time caret fix in version strings broke a release; it is one TypeScript file.

basod - caret fix for version strings, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about caret fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/basod/releases) and [wiki](https://github.com/gomyx/basod/wiki)

## Getting it

```sh
npm install github:gomyx/basod
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx basod sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, build metadata after + is ignored for precedence.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
basod [repair] version #1: pre-release versions sort before the release with the same c
basod [pass] version #2: build metadata after + is ignored for precedence
basod [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
basod [note] version #4: a leading v is common in tags but not part of the semver gra
basod [repair] version #5: leading zeros in numeric fields are invalid
basod [pass] version #6: numeric pre-release identifiers compare numerically, others 
basod [pass] version #7: pre-release versions sort before the release with the same c
basod [pass] version #8: build metadata after + is ignored for precedence
basod [repair] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
