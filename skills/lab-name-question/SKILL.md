---
name: lab-name-question
description: "Checks a lab question so the test name is yours and no result number is invented. Use when writing a portal question."
license: MIT
---

# Lab question

The question names the test and contains no number.

This is for People asking what a named lab result means, without restating a number. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the draft. Do not add a number, a dose, or a diagnosis.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "anchor": "lipid panel",
  "fact": "for Ada",
  "draft": "What does the lipid panel show for Ada?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft. Add any real number yourself after the check, from the bottle, card, or form.

Ask: Ship it, or change it?
