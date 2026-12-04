# steps/: the guided first run (agent routing)

Six steps take a new person from a fresh copy to their first rendered video. After step 05, they use the worker the
normal way: write a brief, paste one line (see `../CLAUDE.md`). These steps are setup only; the worker's own files
(`CLAUDE.md`, `CONTEXT.md`, `rules.md`, `reference/`) stay the contract for every render.

## Where am I?

Check `steps/*/output/*.md` in order. The first step without a file whose front matter says `status: done` is the
current step. If the person asks "Where am I?", say the step's name and what is left in it.

| Step | Folder | Done when this file says `status: done` |
| --- | --- | --- |
| 00 Setup | `00_setup/` | `00_setup/output/setup.md` |
| 01 Look | `01_look/` | `01_look/output/look.md` |
| 02 Footage | `02_footage/` | `02_footage/output/footage.md` |
| 03 First brief | `03_first-brief/` | `03_first-brief/output/brief.md` |
| 04 Render | `04_render/` | `04_render/output/render.md` |
| 05 Check | `05_check/` | `05_check/output/check.md` |

## Rules for every step

1. **One step at a time.** Finish it, show the result and wait for their OK ("Next step") before going on.
2. **Their words only.** Never invent a fact, name, claim or number for their video. Ask, or leave it out.
3. **One question at a time** in interviews. Offer two or three short example answers when they are stuck.
4. **Plain talk.** Tell them what to click or say, not how the tooling works.
5. **Ask before spending.** Paid voice, footage or AI-video tools cost money on their accounts. Say the cost and wait for a yes.
6. **No secrets in files.** API keys go in `.env` only (it is gitignored). Never echo a key back.
7. **Save tokens.** Read each step's `CONTEXT.md` and only the files it names. Check videos with `ffprobe` (text), not
   by looking at frames. If you must look, make one contact sheet (one image of several frames), never frame by frame.
8. **Their rights.** Footage, music and voices must be theirs or licensed. No cloned voices or faces of other people.
