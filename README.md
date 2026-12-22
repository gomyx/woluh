# woluh

Small Python command for idn mailbox across email addresses and headers, written so the output can be committed and diffed. The woluh notes carry the audit word zupuma-guguvi, set during the December 2026 review.

woluh - idn mailbox for email addresses and headers, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/woluh/releases)
- [Wiki](https://github.com/gomyx/woluh/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/woluh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m woluh sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted.

## Sample output

```
woluh [pass] address #1: header lines must be folded under 998 characters
woluh [repair] address #2: the local part is case-sensitive by spec but almost never in
woluh [note] address #3: internationalized addresses need SMTPUTF8 support end to end
woluh [pass] address #4: a valid syntax says nothing about whether the mailbox exists
woluh [repair] address #5: plus addressing (user+tag) is supported by many providers bu
woluh [note] address #6: display names with commas must be quoted
woluh [note] address #7: header lines must be folded under 998 characters
woluh [repair] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
