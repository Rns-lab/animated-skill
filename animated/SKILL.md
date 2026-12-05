---
name: animated
description: "Makes short animations for reels and explainers in code, no footage. Brainstorm style, agree key frames, build an MP4. Quick and full-story styles, plus external engines: manim, animate.css, hyperframes."
---

# /animated

One entry point for every animation style. The user wants less complexity, so the conversation is always the same three steps, and nothing is built before step 3 is approved.

Two built-in engines sit behind it, plus three external ones listed under "External engines" below (paths relative to this skill's base directory):
- **quick/** - one short scene from a small JSON spec, 10 s to 1.5 min per render. 11 styles. Each style's instructions are `quick/skills/<style>/GUIDE.md`; the shared helper is `quick/kit/`.
- **engine/** - a full multi-scene story with a score, optional voice-over and a storyboard. 7 styles plus "your own look". Instructions: `engine/GUIDE.md`; styles in `engine/styles/<style>/` with a `sample.png` for each.

## 1. Brainstorm the style (together)
Ask at most three things, only what you cannot infer: the idea or message, the length and format (default 9:16 reel, under 15 s for quick, 20-60 s for a story), and whether it needs a voice. Then propose **two or three styles**, each with one line on why it fits this idea and one line on what it costs (render time, how much story it can carry). Say which engine each one uses. Lead with a recommendation. Show a `sample.png` from `engine/styles/<style>/` when it helps. The user can also name a style, or give a reference.

Rough guide:
| the idea is... | try |
|---|---|
| a calm line or one idea, very plain | quick: minimalistic-graphics, dan-koe |
| space, science, "how does X work" | quick: kurzgesagt; engine: math, isometric |
| an object, a place, a pet, a mood in 3D | quick: low-poly, minecraft |
| a physical "what if" with impact | quick: zach-3d-films |
| a story with a beginning, turn and end, history, product tale | engine: cut-paper, crosshatch, riso, sketchbook |
| tech, games, nostalgia | engine: pixel |
| a route, numbers, a breakdown | quick: map-route, graph, breakdown |
| a comic figure explaining something | quick: stick-figure |
| real maths: equations, graphs of functions, proofs, 3Blue1Brown look | external: manim (ManimGL) |
| text, logos or UI elements that bounce, fade, slide in (stock motion presets) | external: animate.css inside a HyperFrames composition |
| a custom HTML/CSS/GSAP scene, captions, video-editor style layouts | external: hyperframes |

## 2. Frames (agree before building)
After the style is chosen, write the **key frames** as a numbered table: time, what is on screen, the words, and what happens into the next frame (and the sound moment for engine pieces). Four to eight rows for a quick piece, one row per beat for a story. Fact-check anything claimed on screen with a search. Ask: **approve, change frames, or different style.** For a quick style, an optional still (`--snap`) can show the look first. Revise until approved.

## 3. Create
- **quick style:** read `quick/skills/<style>/GUIDE.md` and follow it. Inside it, "this skill's folder" is `<base>/quick/skills/<style>` and the kit is `<base>/quick/kit`. Write the spec from the approved frames, run its `build.py`, look at the contact sheet it makes, fix, repeat.
- **full story:** read `engine/GUIDE.md`. Intake, story check and storyboard are already done in steps 1-2, so skip them and go to its build and review steps with the approved frames. Its non-negotiables still apply (facts checked, deterministic, measured review).

Deliver the MP4 with the file tool and one line of context. Report measured results, not "looks good".

## External engines (check availability first, say plainly if one cannot run)
These are open-source projects, not bundled: install on demand, verify with a short test render, and never claim a result you did not render. Same flow: brainstorm, key frames, approval, build.
- **manim** - github.com/3b1b/manim (ManimGL, the 3Blue1Brown engine). Install `pip install manimgl`; render a scene to MP4 with `manimgl <file>.py <SceneClass> -w`. Needs Python 3.10+, FFmpeg, OpenGL, optional LaTeX (Pango dev headers on Linux). OpenGL may be missing in a headless cloud workspace: test first, and if it cannot render, offer the `engine/` math style instead.
- **animate.css** - github.com/animate-css/animate.css. A library of ready CSS animations (`npm install animate.css`; docs at animate.style). Use it for stock entrances, exits and attention effects on text and UI inside an HTML composition (best through hyperframes below). It honours prefers-reduced-motion and is under the Hippocratic License: mention that for commercial use. Read the class names and duration/delay variables from animate.style before writing markup.
- **hyperframes** - github.com/heygen-com/hyperframes (HeyGen, Apache 2.0). HTML to MP4: `npx hyperframes init <name>`, `npx hyperframes preview`, `npx hyperframes render`. A composition is an HTML file: root element with `data-composition-id`, `data-width`, `data-height`; each clip with `data-start`, `data-duration`, `data-track-index`; animate with GSAP, CSS, Lottie, Three.js, Anime.js or WAAPI. For GSAP, build a paused timeline and register it on `window.__timelines`. Needs Node 22.19+ and FFmpeg. Agent skills: `npx skills add heygen-com/hyperframes`. Several quick styles already render through HyperFrames.
For an external engine, write the key-frames table as usual, build in a new folder under the project (never inside the skill folder), look at 2-3 rendered frames, then deliver the MP4.

## Environment
Needs ffmpeg, Node 18+, python3 and Chrome or Chromium. If Chromium cannot be downloaded, point to an installed Chrome: `HYPERFRAMES_BROWSER_PATH` (quick styles) and `CHROME` (Playwright engines, including `engine/`). The quick helper already auto-detects Chrome. First run only: `bash <base>/quick/kit/setup.sh` for Playwright. Voice and word timing need extra models (about 1 GB) that can be blocked on restricted networks, in which case say so and continue without the voice.