# cookie-flag-quote

People setting cookie flags the security note already lists.

The flag line is copied from the security note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/cookie-flag-quote
```

Manual:

```bash
cp -r skills/cookie-flag-quote ~/.claude/skills/cookie-flag-quote
```

## Command

```bash
python skills/cookie-flag-quote/scripts/check.py check skills/cookie-flag-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
