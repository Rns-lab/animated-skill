---
name: animated
description: Makes short animations for reels and explainers in code, no footage needed. Runs a fixed conversation - brainstorm the best style together, agree the key frames, then build and render an MP4. Covers 11 quick styles (minimalistic, low-poly, minecraft, kurzgesagt, 3D cartoon, stick figure, map route, graph and more) and 8 full-story styles (cut paper, crosshatch, riso, sketchbook, math, pixel, isometric, custom). Use when the user runs /animated or asks for an animation, motion graphic or animated explainer.
---

# /animated

One entry point for every animation style. The user wants less complexity, so the conversation is always the same three steps, and nothing is built before step 3 is approved.

Two engines sit behind it (paths relative to this skill's base directory):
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

## 2. Frames (agree before building)
After the style is chosen, write the **key frames** as a numbered table: time, what is on screen, the words, and what happens into the next frame (and the sound moment for engine pieces). Four to eight rows for a quick piece, one row per beat for a story. Fact-check anything claimed on screen with a search. Ask: **approve, change frames, or different style.** For a quick style, an optional still (`--snap`) can show the look first. Revise until approved.

## 3. Create
- **quick style:** read `quick/skills/<style>/GUIDE.md` and follow it. Inside it, "this skill's folder" is `<base>/quick/skills/<style>` and the kit is `<base>/quick/kit`. Write the spec from the approved frames, run its `build.py`, look at the contact sheet it makes, fix, repeat.
- **full story:** read `engine/GUIDE.md`. Intake, story check and storyboard are already done in steps 1-2, so skip them and go to its build and review steps with the approved frames. Its non-negotiables still apply (facts checked, deterministic, measured review).

Deliver the MP4 with the file tool and one line of context. Report measured results, not "looks good".

## Environment
Needs ffmpeg, Node 18+, python3 and Chrome or Chromium. If Chromium cannot be downloaded, point to an installed Chrome: `HYPERFRAMES_BROWSER_PATH` (quick styles) and `CHROME` (Playwright engines, including `engine/`). The quick helper already auto-detects Chrome. First run only: `bash <base>/quick/kit/setup.sh` for Playwright. Voice and word timing need extra models (about 1 GB) that can be blocked on restricted networks, in which case say so and continue without the voice.
