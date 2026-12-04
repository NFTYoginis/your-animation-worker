# 05 · Check: agent contract

## Inputs
- The rendered MP4 named in `steps/04_render/output/render.md`
- The brief's success criteria section (read only that section)

## Process
1. Measure, do not look: `ffprobe -v error -show_entries format=duration:stream=codec_type,width,height,r_frame_rate -of compact <file>`.
   Compare to the success criteria, line by line, in a small table.
2. Make one contact sheet for them (and for you, if you need to look):
   `ffmpeg -v error -i <file> -vf "fps=<frames-per-second so ~9 frames total>,scale=320:-1,tile=3x3" -frames:v 1 output/<slug>-sheet.png`.
   One image of nine frames costs about what one full frame costs to look at.
3. If anything fails, say exactly what and offer one fix render. Do not fix silently.

## Output
`steps/05_check/output/check.md`:

```markdown
---
status: done
---
<file>: <s>s, <w>×<h>, audio <yes|no>. Criteria: <n>/<n> pass. Sheet: output/<slug>-sheet.png.
```

## Person checks
They would post it.
