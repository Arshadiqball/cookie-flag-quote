---
name: cookie-flag-quote
description: "Checks that a cookie note copies the required flags. Use when writing a session cookie."
license: MIT
---

# Cookie flags

The flag line is copied from the security note.

This is for People setting cookie flags the security note already lists. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "Set the cookie httponly; secure.",
  "line": "httponly; secure",
  "anchor": "cookie",
  "draft": "Set the cookie httponly; secure for the session."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
