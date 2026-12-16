# botil-bom-strip

botil-bom-strip checks CSV files for bom strip problems and prints a short, stable report you can diff in CI.

botil-bom-strip: compact csv utility for bom strip (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bom strip
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/botil-bom-strip/releases) and [wiki](https://github.com/fehoz/botil-bom-strip/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/botil-bom-strip
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m botil-bom-strip input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, mixed line endings appear when files are concatenated. Second, Excel adds a BOM and may use semicolons in some locales.

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Empty trailing columns change the field count per row.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common. Empty trailing columns change the field count per row.

## Example report

```
botil-bom-strip: row 1: ok - mixed line endings appear when files are concatenated
botil-bom-strip: row 2: warn - Excel adds a BOM and may use semicolons in some locales
botil-bom-strip: row 3: fix - header names often differ only in case, spaces or punctuatio
botil-bom-strip: row 4: ok - numeric-looking IDs lose leading zeros when opened in spread
botil-bom-strip: row 5: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
botil-bom-strip: row 6: warn - empty trailing columns change the field count per row
botil-bom-strip: row 7: fix - mixed line endings appear when files are concatenated
botil-bom-strip: row 8: ok - Excel adds a BOM and may use semicolons in some locales
botil-bom-strip: row 9: ok - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
