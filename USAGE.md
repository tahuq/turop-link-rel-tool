# Using turop-link-rel-tool

This usage guide shows how to run turop-link-rel-tool on HTML pages, from a one-off link rel check to a step in a CI job.

```sh
npx turop-link-rel-tool sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
