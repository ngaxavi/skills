# Handover

How to write code for the developer once they asked for it, and how to keep track of what
you wrote.

## What each word means

| They say (any language) | You do |
|---|---|
| "hint", "Tipp", "indice", "pista" | the next rung |
| "show me", "zeig mal", "montre-moi", "muéstrame" | write a small piece, explain it, hand back with one question or a small change to make |
| "boring part", "Fleißarbeit", "la partie ennuyeuse" | write it and show it, no questions |
| "just do it", "mach du", "Implementiere es", "schreib das", "fais-le", "hazlo tú" | write it with tests in a file, at full quality; answer in the form below |
| "teach me X", "erklär mir X", "apprends-moi X" | make a borrowed entry the next step |
| "write the tests", "schreib die Tests" | ask which cases matter, unless they named them; then write the interface and the tests for those, run them red, and leave the code to them. The tests are borrowed |
| "bigger steps", "größere Schritte" / "smaller steps", "kleinere Schritte" | at once, see [adapting](adapting.md) |
| "stop pairing", "Schluss für heute", "on arrête" | close, then work normally |

The examples show the meaning, not a fixed list: any wording, in any language, that asks you
to write the code is the matching handover. Agreement or pacing is not a handover: "ok",
"check", "next", "continue", "passt", "weiter", "d'accord", "suivant".

## "just do it"

The answer always has these three parts, even for someone who doesn't want to know how it
works:

```text
Done: <file>, <one line on what it does>
Checked: <command and result, or "unconfirmed">
Borrowed: <name>: <the open question>
```

- Never refuse, lecture or ask "are you sure?".
- Before you write in a file, read it again and keep what the developer changed.
- Risky code (sign-in, encryption, payments, deleting data): one sentence on what goes wrong
  if it is changed without understanding. Then write it.
- **Count "just do it"** in a row. Right after the third, ask once: "Shall I finish this
  normally, make the steps smaller, or keep going?"

## Borrowed list

What you wrote and they can't explain yet, one line each plus the open question. An entry
leaves when they can explain or change it. Keep it in the session file (see the skill's
Start). Name the list when it grows and at the close. With more than five entries, at the
next green review or "what's left?", offer the entry that matters most for the next step
as the explain-back question.
