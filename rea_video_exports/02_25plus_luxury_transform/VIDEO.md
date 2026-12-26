---
videomd: 1
name: 02-25plus-luxury-transform
description: '25+ age-milestone transformation short contrasting a plain casual t-shirt look against 11 quiet-luxury outfits in 10.5 seconds. Made with (inferred): live action 99%, code / template render 1%'
source:
  file: 02_25plus_luxury_transform.mp4
  sha256: 4c171ebe85da9f9d770311fc978ed439253b0c4c382fd238a881987ba0e5144e
  duration: 10.5
  size: 1080x1920
  fps: 30.0
  aspect: '9:16'
shots: 13
lang: en
made_mix:
  live_action: 0.9873
  code_render: 0.0127
confidence: 0.753
readers:
- tools
- agent
open_questions: 3
generator:
  name: rea-video
  version: 0.1.0
---

# 02_25plus_luxury_transform.mp4

**Verdict** (inferred): Mixed production: live action 99% + code / template render 1%; overlays: text labels, static graphics, subtitles (composited in code / an editor); real material used: live footage (10.4s), photo (0.1s); audio: music 136.0BPM (to confirm, leaning stock library music); packaging: text labels ×2
**What it says**: 25+ age-milestone transformation short contrasting a plain casual t-shirt look against 11 quiet-luxury outfits in 10.5 seconds.
**Narrative**: #01-02 grab attention → #03-13 show evidence
**Made with** (inferred, by duration): live action 99%, code / template render 1%
**Remake**: live action 12 shots → 2 scenes, 2 camera setups; code render / screen capture 1 shot → 1 code project
**Real material to collect**: 13 shots (100% of the duration), list in `video/remake.md`

## Next steps

- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again
- Code-rendered shots are best rebuilt in code by a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series), optionally on HyperFrames or Remotion, from the rhythm and key frames in `video/rhythm.md`; `rea-video code-remake <this dir>` only makes a quick draft for particles / data-visualisation pictures

## Open questions

- Shot #1 (0.0–0.1s): code / template render at only 56% confidence, runner-up static hold
- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were found on the separ…
- music source to confirm: most likely stock library music (60%); how to check is under “Sound”

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 1219 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 272 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 315 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 367 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 310 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/look.md | 1400 | Camera, lighting and editing · for filmed shots: framing, camera, lighting, kit
video/packaging.md | 159 | Packaging · subtitles, styled text, stickers, picture-in-picture: timing and style
video/remake.md | 857 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 503 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 50376 | Full raw data · for programs; a model rarely needs it
shots/ | - | contact sheet, first and last frame of each shot · checking by eye
storyboard.jpg | - | storyboard of the whole video · the whole video at a glance
stems/ | - | voice, music and effects stems · listening, remaking the sound
packaging/ | - | subtitle files, packaging timeline, sticker frames · remaking subtitles and packaging
frames/ | - | picture scenes: full-size frames, the drawn layer cut out and sampled, measurements · remaking rendered pictures
audio.png | - | waveform and beat chart · seeing the rhythm
```

## How to read

- One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
- `story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
- Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).
- What is “seen” can be checked against the frames; what is “inferred” is the tools' and image readers' judgement, with the basis in each shot file. When they disagree, trust the frames.
