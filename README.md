# qezud

qezud handles hostname verify for TLS certificates with no configuration and no third-party packages.

qezud - hostname verify for TLS certificates, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about hostname verify
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/qezud/releases) and [wiki](https://github.com/gomyx/qezud/wiki)

## Running it

```sh
python -m qezud sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/qezud
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed certificates are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
qezud [pass] certificate #1: intermediate certificates must be sent by the server; client
qezud [note] certificate #2: PEM bundles can hold certificates in any order, but servers 
qezud [note] certificate #3: public certificate lifetimes are capped and keep getting sho
qezud [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
