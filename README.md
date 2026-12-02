# timesheet-hour-sum

People checking a timesheet before they submit it.

The daily hours add up to the total.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/timesheet-hour-sum
```

Manual:

```bash
cp -r skills/timesheet-hour-sum ~/.claude/skills/timesheet-hour-sum
```

## Command

```bash
python skills/timesheet-hour-sum/scripts/check.py check skills/timesheet-hour-sum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
