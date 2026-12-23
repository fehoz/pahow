# pahow

pahow is a small Python tool for num sort on CSV files: it reads input, reports what it finds, and exits with a clear status code.

pahow: compact csv utility for num sort (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about num sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/pahow/releases) and [wiki](https://github.com/fehoz/pahow/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/pahow
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m pahow input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 4 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names often differ only in case, spaces or punctuation, and mixed line endings appear when files are concatenated.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Empty trailing columns change the field count per row.
- Excel adds a BOM and may use semicolons in some locales.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## FAQ

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. RFC 4180 is followed loosely; quoted newlines inside fields are common. Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
pahow: row 1: warn - header names often differ only in case, spaces or punctuatio
pahow: row 2: fix - mixed line endings appear when files are concatenated
pahow: row 3: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
pahow: row 4: warn - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Related docs

- https://raw.githubusercontent.com/gomyx/cucim/main/docs/qoben.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/b21_44.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/fanot.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/kubif.md
- https://raw.githubusercontent.com/gomyx/tucow/main/docs/lusep.md
- https://raw.githubusercontent.com/gomyx/terib/main/USAGE.md
- https://raw.githubusercontent.com/gomyx/qifub/main/USAGE.md

## Docs files

- https://raw.githubusercontent.com/gomyx/covog/main/docs/domur.md
- https://raw.githubusercontent.com/gomyx/covog/main/docs/tumar.md
- https://raw.githubusercontent.com/gomyx/cucim/main/docs/rukit.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/tupep.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/diziz.md
- https://raw.githubusercontent.com/gomyx/muzez/main/docs/legaf.md
- https://raw.githubusercontent.com/gomyx/muzez/main/docs/vedap.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/raziv.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/voleb.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/davul.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/mopur.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/barip.md
- https://raw.githubusercontent.com/gomyx/tucow/main/docs/bilaf.md
- https://raw.githubusercontent.com/gomyx/tucow/main/docs/ralag.md
- https://raw.githubusercontent.com/gomyx/vufif/main/docs/zotut.md
- https://raw.githubusercontent.com/gomyx/vufif/main/docs/natez.md
- https://raw.githubusercontent.com/gomyx/weruf/main/docs/mudad.md
- https://raw.githubusercontent.com/fehoz/pahow/main/docs/tidil.md
- https://raw.githubusercontent.com/fehoz/pahow/main/docs/zasat.md
