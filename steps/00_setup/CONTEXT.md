# 00 · Setup: agent contract

## Inputs
- `../../reference/remotion-pipeline.md`, **slice only**: grep `## Standing up Remotion` and read that section.

## Process
1. Check `node -v` (20+), `ffmpeg -version`, `npx -v`. Install what is missing (`brew install node ffmpeg` on macOS;
   ask first if Homebrew itself is missing). Tell them each result in one line.
2. Ask where the render folder should live (suggest a sibling folder named `<this-folder>-render`). Stand Remotion up
   there as the reference section says. Do not put `node_modules` in this folder.
3. Smoke test: render a 3-second, 1080×1920 test (the starter composition is fine). Open it for them.
4. Confirm with `ffprobe -v error -show_entries format=duration:stream=width,height -of csv=p=0 <file>`.

## Output
`steps/00_setup/output/setup.md`:

```markdown
---
status: done
---
Node <v>, ffmpeg <v>. Render folder: <path>. Test video: <duration>s, <w>×<h>.
```

## Person checks
The test video plays.
