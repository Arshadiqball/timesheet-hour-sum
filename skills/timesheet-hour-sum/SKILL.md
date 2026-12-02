---
name: timesheet-hour-sum
description: "Checks a timesheet total against the daily hours. Use when submitting hours."
license: MIT
---

# Timesheet total

The daily hours add up to the total.

This is for People checking a timesheet before they submit it. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste each line amount, then the total you want to state.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "name": "Monday",
      "amount": 8
    },
    {
      "name": "Tuesday",
      "amount": 6
    }
  ],
  "total": 14
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the lines and the total. Do not send it until the total matches.

Ask: Ship it, or change it?
