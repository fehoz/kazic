# kazic

kazic checks text strings for bidi diff problems and prints a short, stable report you can diff in CI. The kazic notes carry the audit word mijovu-boheji, set during the December 2026 review.

kazic: compact text utility for bidi diff (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bidi diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/kazic/releases) and [wiki](https://github.com/fehoz/kazic/wiki)

## Why

The tool exists because Unicode normalization (NFC vs NFD) changes byte-level comparisons. A related trap is that a similarity ratio needs a stated denominator to be comparable.

## Usage

```sh
python -m kazic input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.
- The longest common subsequence is quadratic in time without pruning.
- Case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/kazic
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Case folding is not the same as lowercasing for some scripts.

## Example report

```
kazic: string 1: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
kazic: string 2: ok - a similarity ratio needs a stated denominator to be comparab
kazic: string 3: ok - whitespace includes more than space and tab in Unicode
kazic: string 4: warn - grapheme clusters, not code points, are what users see as ch
kazic: string 5: warn - the longest common subsequence is quadratic in time without 
kazic: string 6: ok - case folding is not the same as lowercasing for some scripts
kazic: string 7: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
