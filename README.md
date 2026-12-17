# jenaf

A tiny TypeScript checker: entity sort for XML documents, readable in one sitting.

Entity sort checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about entity sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/jenaf/releases) and [wiki](https://github.com/tahuq/jenaf/wiki)

## The problem

Edge cases drive this project. Example one: namespace prefixes are arbitrary; only the URI identifies the namespace. Example two: CDATA sections and escaped text are equivalent after parsing.

## Quick start

```sh
npx jenaf sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- External entities can read local files if the parser resolves them (XXE).
- An XML declaration's encoding must match the actual bytes.
- Whitespace between elements may or may not be significant.
- Attribute order is not significant, so canonical form needs sorting.

## Setup

```sh
npm install github:tahuq/jenaf
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[OK] jenaf element=1 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] jenaf element=2 CDATA sections and escaped text are equivalent after parsing
[OK] jenaf element=3 external entities can read local files if the parser resolve
[FIXABLE] jenaf element=4 an XML declaration's encoding must match the actual bytes
[FIXABLE] jenaf element=5 whitespace between elements may or may not be significant
[FIXABLE] jenaf element=6 attribute order is not significant, so canonical form needs 
[FIXABLE] jenaf element=7 namespace prefixes are arbitrary; only the URI identifies th
[OK] jenaf element=8 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
