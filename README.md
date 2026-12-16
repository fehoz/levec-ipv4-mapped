# levec-ipv4-mapped

Need ipv4 mapped for network identifiers without pulling in a framework? levec-ipv4-mapped does that one job in plain Python.

levec-ipv4-mapped: compact net utility for ipv4 mapped (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ipv4 mapped
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/levec-ipv4-mapped/releases) and [wiki](https://github.com/fehoz/levec-ipv4-mapped/wiki)

## Why

The tool exists because zone identifiers such as %eth0 are part of link-local IPv6 text. A related trap is that IPv6 addresses have several valid textual forms for the same value.

## Usage

```sh
python -m levec-ipv4-mapped input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/fehoz/levec-ipv4-mapped
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries.

## Example report

```
levec-ipv4-mapped: record 1: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
levec-ipv4-mapped: record 2: fix - IPv6 addresses have several valid textual forms for the same
levec-ipv4-mapped: record 3: warn - private and reserved ranges change slowly but do change (RFC
levec-ipv4-mapped: record 4: ok - 4-byte ASNs can be written as plain integers or in asdot not
levec-ipv4-mapped: record 5: warn - CIDR blocks with host bits set are accepted by some tools an
levec-ipv4-mapped: record 6: ok - leading zeros in dotted IPv4 are octal to some libraries
levec-ipv4-mapped: record 7: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
