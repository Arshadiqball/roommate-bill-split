# roommate-bill-split

Roommates dividing one bill.

The shares add up to the total on the bill.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/roommate-bill-split
```

Manual:

```bash
cp -r skills/roommate-bill-split ~/.claude/skills/roommate-bill-split
```

## Command

```bash
python skills/roommate-bill-split/scripts/check.py check skills/roommate-bill-split/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
