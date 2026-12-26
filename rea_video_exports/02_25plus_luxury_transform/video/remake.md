---
videomd: 1
part: remake
tokens: 845
---

## Remake plan

### Step by step

This is a beat-synced montage. Do the steps in this order; the detail for each is in the matching subsection below.

1. **Music**: find a track at the same tempo and mood (source: to confirm, about 136 BPM, C major)
2. **Collect material**: the real material in the picture (photo, live footage) needs the original files, listed under “What to prepare”
3. **Edit**: follow the order and lengths in the shot list; the original has 13 shots at 0.8s each; 4 transitions under “Edit”
4. **Subtitles and styled text**: timing and style under “Packaging layer”
5. **Put it together and compare**: hand the shots you made to the agent; it places them on the original timeline, keeps the original where yours are missing, and renders a side-by-side comparison with the original

**live action 12 shots → 2 scenes, 2 camera setups; code render / screen capture 1 shot → 1 code project**

### Shooting scenes

Shoot every shot of one scene before moving to the next; within a scene, shoot the wider sizes first and the close-ups last so the lighting is set only once. Leave about 1s of handle at both ends of every take.

**S1**: shots #2 (3.93s on screen); Living room / entryway Before corner, Casual room background with wall art
- Lighting: Frontal softbox / diffused overhead key + natural white-wall bounce fill
- Setup full shot · fixed camera (tripod / mount / on the desk) · static: shots #2, 3.93s on screen, shoot about 5.9s

**S2**: shots #3–#13 (6.43s on screen); Bright white-door hallway with round paper pendant lamp and wood floor, Clean quiet-luxury apartment backdrop
- Lighting: Frontal softbox / diffused overhead key + natural white-wall bounce fill
- Setup full shot · moving camera (gimbal / handheld pan) · pull-out/push-in/static: shots #3–#13, 6.43s on screen, shoot about 28.4s

### Code composition

Have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code as one project, optionally on an HTML video framework such as HyperFrames or Remotion: cuts, transitions and each shot's key frames from "Rhythm and key frames", layout, colours and elements from the scenes below. Text and UI are 100% controllable, changing copy is a data change.

- Part 1: shots #1 (0.0–0.1s)

How to build the pictures (by the measured picture type):
- vector shapes: SVG shapes + interpolate() / spring() keyframes, positions and timing measured from the frame

| Shot | Time | Build | Picture | Camera | Colours | On-screen text |
|---|---|---|---|---|---|---|
| #1 | 0.0–0.1s | vector shapes | 4-frame magazine collage cover card featuring 7 cutout outfit poses and 'Summer Luxurious Outfits' typography. | static | white, orange | — |

Per-shot motion timeline (measured: positions in % of frame width / height, colours sampled once the element settles; read together with the key-frame strip)

**Motion #1 0.0–0.1s · 0 events**

- No element motion measured (still picture or only slight changes)

### Real material in the picture (the original files are needed)

13 shots, 10.5s (100%) contain real material (screen recordings, screenshots, photos, embedded video); a model cannot stand in for them:

- **photo** (part of the frame), 7 cutout photos of creator in outfits: shots #1, 0.1s in all
- **live footage** (whole frame): shots #2–#13, 10.4s in all
