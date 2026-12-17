# qifij

Use qifij when you want canonical sort on HTML pages to fail loudly in CI instead of quietly in production.

Canonical sort checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about canonical sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qifij/releases) and [wiki](https://github.com/tahuq/qifij/wiki)

## Quick start

```sh
npx qifij sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: the lang attribute affects hyphenation and screen reader voice; and separately, browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/qifij
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Relative links resolve against the base element when one is present.
- Inline event handlers block a strict content security policy.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N pages |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page.

## Example run

```
[WARN] qifij page=1 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] qifij page=2 browsers repair broken markup differently than strict parser
[WARN] qifij page=3 relative links resolve against the base element when one is 
[WARN] qifij page=4 inline event handlers block a strict content security policy
[FIXABLE] qifij page=5 heading levels are often skipped, which hurts navigation for
[WARN] qifij page=6 a canonical link only helps when it points to a reachable pa
[FIXABLE] qifij page=7 the lang attribute affects hyphenation and screen reader voi
[OK] qifij page=8 browsers repair broken markup differently than strict parser
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
