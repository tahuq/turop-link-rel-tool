# turop-link-rel-tool

Lint-style link rel checks for HTML pages, implemented in TypeScript with zero dependencies.

Link rel checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about link rel
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/turop-link-rel-tool/releases) and [wiki](https://github.com/tahuq/turop-link-rel-tool/wiki)

## Quick start

```sh
npx turop-link-rel-tool sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: a canonical link only helps when it points to a reachable page. Example two: inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:tahuq/turop-link-rel-tool
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Browsers repair broken markup differently than strict parsers.
- The lang attribute affects hyphenation and screen reader voice.
- Relative links resolve against the base element when one is present.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

A canonical link only helps when it points to a reachable page. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present.

## Example run

```
[FIXABLE] turop-link-rel-tool page=1 a canonical link only helps when it points to a reachable pa
[FIXABLE] turop-link-rel-tool page=2 inline event handlers block a strict content security policy
[OK] turop-link-rel-tool page=3 heading levels are often skipped, which hurts navigation for
[WARN] turop-link-rel-tool page=4 browsers repair broken markup differently than strict parser
[OK] turop-link-rel-tool page=5 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
