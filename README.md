# qevad-speed-lint

qevad-speed-lint: point it at your measured quantities, get a list of speed lint findings, nothing more.

qevad-speed-lint - speed lint for measured quantities, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about speed lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/qevad-speed-lint/releases) and [wiki](https://github.com/gomyx/qevad-speed-lint/wiki)

## Getting it

```sh
npm install github:gomyx/qevad-speed-lint
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qevad-speed-lint sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, floating-point rounding makes repeated unit conversion drift.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
qevad-speed-lint [repair] quantity #1: dimensionless ratios still need a stated base to compare
qevad-speed-lint [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
qevad-speed-lint [note] quantity #3: the abbreviation m can mean metre or minute depending on con
qevad-speed-lint [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
qevad-speed-lint [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
qevad-speed-lint [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
qevad-speed-lint [pass] quantity #7: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
