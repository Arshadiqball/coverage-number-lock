# coverage-number-lock

People stating a coverage figure from the last report.

The coverage number is the one in the report.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/coverage-number-lock
```

Manual:

```bash
cp -r skills/coverage-number-lock ~/.claude/skills/coverage-number-lock
```

## Command

```bash
python skills/coverage-number-lock/scripts/check.py check skills/coverage-number-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
