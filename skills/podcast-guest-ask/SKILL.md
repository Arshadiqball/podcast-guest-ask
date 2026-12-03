---
name: podcast-guest-ask
description: "One question, the episode topic appears, and the ask does not flatter emptily. Use when inviting a podcast guest, a speaker, or a show guest."
license: MIT
---

# Podcast guest ask

One question. The named detail appears. The banned line is rejected.

This is for People asking one guest onto one show. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the detail you are allowed to mention. Write one question.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "detail": "invoice totals",
  "note": "Would you talk for 20 minutes about invoice totals on the show?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note. Send it yourself.

Ask: Ship it, or change it?
