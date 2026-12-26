---
videomd: 1
name: 04-immersive-one-piece-multi-wear
description: 'High-converting 92s immersive step-by-step styling tutorial (''一衣多搭'') showing 4 basic winter puffer jackets styled 2 ways each without exposing legs, backed by continuous conversational voiceover. Made with (inferred): live action 100%'
source:
  file: 04_immersive_one_piece_multi_wear.mp4
  sha256: 8d8f3fbc12ee6038033c9962038bedcae09321903234316a5f255ad808205ebf
  duration: 92.033
  size: 1080x1920
  fps: 30.0
  aspect: '9:16'
shots: 32
lang: en
made_mix:
  live_action: 1.0
confidence: 0.794
readers:
- tools
- agent
- human
open_questions: 1
generator:
  name: rea-video
  version: 0.1.0
---

# 04_immersive_one_piece_multi_wear.mp4

**Verdict** (inferred): Mixed production: live action 100%; overlays: text labels, static graphics, subtitles, title (composited in code / an editor); real material used: live footage (92.0s); audio: voice; packaging: 113 subtitle lines, styled text ×1, text labels ×156
**What it says**: High-converting 92s immersive step-by-step styling tutorial ('一衣多搭') showing 4 basic winter puffer jackets styled 2 ways each without exposing legs, backed by continuous conversational voiceover.
**Narrative**: #01-07 grab attention → #08 add information → #09-13 show evidence → #14 add information → #15-19 show evidence → #20 add information → #21-24 show evidence → #25 add information → #26-32 show evidence
**Made with** (inferred, by duration): live action 100%
**Remake**: live action 32 shots → 1 scene, 2 camera setups
**Real material to collect**: 32 shots (100% of the duration), list in `video/remake.md`

## Next steps

- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again

## Open questions

- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were found on the separ…

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 2930 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 382 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 312 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 192 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 1429 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/look.md | 1381 | Camera, lighting and editing · for filmed shots: framing, camera, lighting, kit
video/packaging.md | 4388 | Packaging · subtitles, styled text, stickers, picture-in-picture: timing and style
video/remake.md | 616 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 662 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 231485 | Full raw data · for programs; a model rarely needs it
shots/ | - | contact sheet, first and last frame of each shot · checking by eye
storyboard.jpg | - | storyboard of the whole video · the whole video at a glance
stems/ | - | voice, music and effects stems · listening, remaking the sound
packaging/ | - | subtitle files, packaging timeline, sticker frames · remaking subtitles and packaging
audio.png | - | waveform and beat chart · seeing the rhythm
```

## How to read

- One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
- `story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
- Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).
- What is “seen” can be checked against the frames; what is “inferred” is the tools' and image readers' judgement, with the basis in each shot file. When they disagree, trust the frames.
