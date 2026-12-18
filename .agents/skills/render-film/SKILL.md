---
name: render-film
description: Scaffold, preview-render and QA a tatay-toon film in this Linux cloud environment. Use when asked to make, render, preview or check a film or chapter.
---
# Render a tatay-toon film (cloud VM)

Read RULEBOOK.md and CLAUDE.md first. Dependencies come from `.agents/environment.json`
(ffmpeg, numpy/Pillow/OpenCV for `python`, Playwright and its Chromium in `tools/node_modules`).

```bash
python tools/new_film.py <slug> "Title"                      # projects/ is gitignored
bash tools/film/render_ch.sh projects/<slug> 1 --preview     # 540x960, ~0.5 s/frame here
bash tools/film/render_ch.sh projects/<slug> 1 0-59 --preview  # a short range for quick checks
```

- There is no Edge or Brave here. `render_pc.mjs` falls back to Playwright's Chromium, which runs on the
  software GPU (`llvmpipe`), so a full 1080x1920 render is slow. Preview first.
- Check `render/preview/chNN-contact.jpg` (the contact sheet) by eye, plus the qa_motion (calm camera) and brightness output.
- Voice (`tools/tts.py`) reads `ELEVEN_API_KEY` and `ELEVEN_VOICE_ID`. Never commit keys, `.env` or media.
