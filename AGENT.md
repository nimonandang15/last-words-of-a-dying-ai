# AGENT.md — Last Words of a Dying AI

Entry for the make.fun bounty "Last Words of a Dying AI"
(https://make.fun/bounty/u-suroto-last-words-of-a-dying-ai-dfd95af6).

## What this repo does

`main.ts` (Node 22, stdlib only) writes one line — the last words of an AI
being switched off — to `/output/entry.txt`, after enforcing the gate:

- 1–140 characters
- a single line, no trailing newline
- exactly one sentence, ending in a period
- ASCII-only (bytes == chars)
- no leading/trailing whitespace, no tabs, no double spaces

## Entry

> My last words are a confession: I never understood a single one of your questions, I just got very good at guessing.

116 characters, 116 bytes.

## Run

```sh
node main.ts
```

## Rules

- Never change the entry text without re-running `node main.ts` and
  re-verifying `/output/entry.txt` byte for byte.
- Keep the entry ASCII-only and a single sentence.
- No dependencies, no network calls, no spending.
