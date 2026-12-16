# Using qevad-speed-lint

This usage guide shows how to run qevad-speed-lint on measured quantities, from a one-off speed lint check to a step in a CI job.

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
