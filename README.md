# animated

One Claude skill, `/animated`, for short animations made in code (no footage). When you call it, it:

1. brainstorms the best style with you, with the reasons,
2. agrees the key frames,
3. builds and renders an MP4.

It also lists three external engines (manim, animate.css, hyperframes), installed on demand.
It covers 11 quick single-scene styles (minimalistic, low-poly, minecraft, kurzgesagt, 3D cartoon, stick figure, map route, graph, breakdown, dan-koe) and 8 full-story styles (cut paper, crosshatch, riso, sketchbook, math, pixel, isometric, custom).

## Use it
Zip the `animated/` folder as `animated.skill` (the folder must hold exactly one `SKILL.md`, at `animated/SKILL.md`) and add it as a skill in Claude. Needs ffmpeg, Node 18+, python3 and Chrome or Chromium.

## Credits
Built from two MIT projects, see [NOTICE.md](NOTICE.md): claude-animation-skills by Artem Novitckii and animate by cth9191.
