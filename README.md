# lab-name-question

People asking what a named lab result means, without restating a number.

The question names the test and contains no number.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/lab-name-question
```

Manual:

```bash
cp -r skills/lab-name-question ~/.claude/skills/lab-name-question
```

## Command

```bash
python skills/lab-name-question/scripts/check.py check skills/lab-name-question/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
