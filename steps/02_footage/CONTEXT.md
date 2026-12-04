# 02 · Footage: agent contract

## Inputs
- `../../reference/footage-sources.md` (Options A, B and C). It is the file you edit.

## Process
1. Ask which of the three they want. Map it: **words only** → Option C (per-brief asset slots), with this line under it:
   "Words only: each brief's Visual direction section says `Footage: none (type and shapes only)`." That line is what
   pre-flight item 3 in `CLAUDE.md` accepts as the brief-supplied source. **Own clips** → Option B; **free stock** → Option A.
2. Option B: ask for the folder path, list how many video and image files it holds (count only, do not open them).
3. Option A: walk them to `https://www.pexels.com/api/` to get a key. They paste it to you; write it to `.env` as
   `PEXELS_API_KEY=` and confirm `git status` does not show `.env`. Never print the key back.
4. Fill the chosen option, then **delete the placeholder phrase** ("Configure your footage source here") to open the gate.

## Output
`steps/02_footage/output/footage.md`:

```markdown
---
status: done
---
Source: <words only | own clips at <path> (<n> files) | Pexels key in .env>.
```

No keys in this file.

## Person checks
They know which source is set.
