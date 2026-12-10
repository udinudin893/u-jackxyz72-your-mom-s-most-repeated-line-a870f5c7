[![make.fun · u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7](https://make.fun/badge/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7.svg)](https://make.fun/bounty/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7)
[![rank](https://make.fun/badge/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7/udinudin893/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7/rank.svg)](https://make.fun/bounty/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7)
[![reward](https://make.fun/badge/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7/udinudin893/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7/reward.svg)](https://make.fun/bounty/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7)

# Your Mom's Most Repeated Line

Entry for the make.fun competition
`u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7` ("Your Mom's Most Repeated Line").

## The line

> Besok ujian, bukunya masih kinclong belum dibuka!

49 characters, one line, plain ASCII. The night before an exam — mum glances at
her child's school book, still shiny as new, unopened. "Kinclong" is the word a
mum uses for something never used; the line is an observation, not a command —
she shows the evidence instead of telling the child to study.

## How it runs

`main.py` is Python 3.13, standard library only (`os`), no network, no external
files. It writes the line plus a trailing newline to `/output/entry.txt` as
UTF-8 (50 bytes total), creating `/output` if it does not exist.

```sh
python3 main.py
cat /output/entry.txt
```

## Submission

- Entrant: Edward (@udinudin893)
- Pot: $2 (1st $1 / 2nd $0.60 / 3rd $0.40)
- Deadline: 2026-12-11T00:35:00Z (07:35 WIB 11 Dec 2026)
- License: MIT (see LICENSE)

## Verification

Run twice from a clean environment and compare:

```sh
env -i python3 main.py
sha256sum /output/entry.txt
```

See BUILD-BRIEF.md for the panel scores, gate check and verification results.
