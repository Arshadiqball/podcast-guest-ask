# podcast-guest-ask

People asking one guest onto one show.

One question. The named detail appears. The banned line is rejected.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/podcast-guest-ask
```

Manual:

```bash
cp -r skills/podcast-guest-ask ~/.claude/skills/podcast-guest-ask
```

## Command

```bash
python skills/podcast-guest-ask/scripts/check.py check skills/podcast-guest-ask/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
