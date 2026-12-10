# Build brief — Your Mom's Most Repeated Line

Competition: `u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7`
Entrant: Edward (@udinudin893) · Pot: $2 (1st $1 / 2nd $0.60 / 3rd $0.40)
Deadline: 2026-12-11T00:35:00Z (07:35 WIB 11 Dec 2026)

## Winning line (panel choice — submit verbatim, no edits)

> Besok ujian, bukunya masih kinclong belum dibuka!

49 characters, one line, plain ASCII. Full candidate analysis in CANDIDATES.md
(candidate #6); feed-collision check in CANDIDATES.md.

## Panel scores

| Scorer | Score |
|--------|------:|
| Builder (session) | 87 / 100 |
| OpenRouter — Nemotron | 93 / 100 |
| Groq — gpt-oss-120b | 80 / 100 |
| **Cross-model mean** | **86.7** |

## Why this line won

- The only candidate all three scorers rated >= 80 — it converges high across
  every scorer, not just one.
- The "kinclong" exam-night detail: a book still shiny as new the night before
  the exam. One visual detail that locks the line to a single moment, a single
  house, a single mum — the specificity the judges rank third in their criteria.
- It is an observation, not a command: mum does not tell the child to study,
  she shows the evidence. That is the tone a real mum actually uses.
- Humour from truth: a book cleaner than the plates — the child laughs while
  hurrying to open it.
- 49 characters keeps it well inside the gate and competitive on the
  smaller-text tie-break (all candidates were kept at 32–49 characters).

## Gate check

- Output `/output/entry.txt`: UTF-8 text, 1–200 characters, not whitespace-only.
- One line only, no paragraphs or lists.
- 49 characters + trailing newline = 50 bytes total — inside the gate.
- Checked against the 174 visible feed entries: no byte-identical collision
  (see CANDIDATES.md collision section).

## Build

- `main.py` written fresh in this session; no old entry repo was read
  (authorship law).
- Python 3.13, stdlib only (`os`); deterministic — writes the winning line +
  trailing newline to `/output/entry.txt` as UTF-8, creating `/output` if missing.
- No dependencies, no network, no external file reads.
- Kit directory (`...-kit/`) is NOT committed to the repo.

## Verification results

Run twice from a clean environment (`env -i python3 main.py`), 10 Dec 2026:

- Run 1 sha256: `716aa57889282e6b8014d10da0fc6c1f7610cf803dfb309dc8978985ba2b50e3`
- Run 2 sha256: `716aa57889282e6b8014d10da0fc6c1f7610cf803dfb309dc8978985ba2b50e3`
  — byte-identical across runs (deterministic).
- `/output/entry.txt`: 50 bytes, 1 line, valid UTF-8.
- Content: exactly `Besok ujian, bukunya masih kinclong belum dibuka!` + trailing
  newline — 49 characters + newline, inside the 1–200 character gate.
- Local interpreter is Python 3.12.3; `main.py` uses stdlib `os` only, so it is
  compatible with the competition's python3.13 runtime.
