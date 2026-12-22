# dutog

Need lock wait for SQL statements without pulling in a framework? dutog does that one job in plain Python.

dutog: compact sql utility for lock wait (python)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/dutog/releases)
- [Wiki](https://github.com/fehoz/dutog/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy still to get wrong: string literals may contain semicolons, and NULL comparisons need IS NULL, not =.

## Usage

```sh
python -m dutog input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- A trailing semicolon is still optional in some clients and required in others.
- Keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/dutog
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

String literals may contain semicolons. NULL comparisons need then IS NULL, not =. Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
dutog: statement 1: fix - string literals may contain semicolons
dutog: statement 2: ok - NULL comparisons need IS NULL, not =
dutog: statement 3: warn - comments can hide parts of a statement from naive splitters
dutog: statement 4: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through now the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- unreleased: initial version. then
