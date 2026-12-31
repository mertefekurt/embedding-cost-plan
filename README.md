# embedding-cost-plan

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check embedding-cost-plan`. This repository is archived.

Estimate embedding job notes for batch size, retry, and cost cap gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `huge-documents` | high | Large embedding job detected | Estimate cost before run |
| `missing-cost-cap` | medium | Cost cap missing | Set budget limit |
| `retry-forever` | low | Retry is unbounded | Use bounded retries |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/embedding-cost-plan.git
cd embedding-cost-plan
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
documents 5000000 batch_size unknown cost_cap none retry forever
```

```bash
embedding-cost-plan examples/sample.txt
```

```text
# embedding-cost-plan report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `huge-documents` in `line:1`: large embedding job detected
  - recommendation: estimate cost before run
- **medium** `missing-cost-cap` in `line:1`: cost cap missing
  - recommendation: set budget limit
- **low** `retry-forever` in `line:1`: retry is unbounded
  - recommendation: use bounded retries
```

A record that passes every check looks like this:

```text
documents 50000 batch_size 100 cost_cap 200 retry 3
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/embedding_cost_plan/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
