# 04 · Render: agent contract

## Inputs
- `../../CLAUDE.md`: from here you work as the worker it describes. Follow its cold-start sequence and its
  pre-flight checklist exactly, with the brief named in `steps/03_first-brief/output/brief.md`.

## Process
1. Run the worker's cold-start sequence and pre-flight. If a gate fails, write the question file the worker's rules
   describe, tell them the one thing that is missing, and stop.
2. Render once. **One render, then stop.** Do not make variants they did not ask for.
3. Write the record file the worker's `CLAUDE.md` names (`output/<date>-<slug>.md`), and update `STATUS.md`.

## Output
`steps/04_render/output/render.md`:

```markdown
---
status: done
---
Rendered output/<file>.mp4 from briefs/<file>. Record: output/<date>-<slug>.md.
```

## Person checks
The video plays and matches the brief.
