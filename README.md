# lehec

Use lehec when you want meta score on image metadata to fail loudly in CI instead of quietly in production.

Meta score checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/lehec/releases) and [wiki](https://github.com/tahuq/lehec/wiki)

## The problem

What goes wrong in practice: EXIF orientation means stored pixels may be rotated relative to display; and separately, EXIF date-times have no time zone unless the offset tags are present.

## Quick start

```sh
python -m lehec sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/tahuq/lehec
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently.

## Example run

```
[FIXABLE] lehec tag=1 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] lehec tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] lehec tag=3 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] lehec tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] lehec tag=5 metadata can leak location and device details when images ar
[OK] lehec tag=6 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

lehec only handles meta score for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
