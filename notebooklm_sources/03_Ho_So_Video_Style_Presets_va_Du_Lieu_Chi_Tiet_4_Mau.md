# Hồ Sơ Video Style Presets & Dữ Liệu Bóc Tách Chi Tiết 4 Video Mẫu (`rea-video`)

Tài liệu này tổng hợp toàn bộ thông số cấu hình `video_style_presets.yaml`, hồ sơ `VIDEO.md`, thông số máy quay/ánh sáng/màu sắc (`look.md`), nhịp cắt khung hình (`rhythm.md`), lớp chữ (`packaging.md`), âm thanh (`sound.md`) và kịch bản lời thoại thực tế để Google NotebookLM có thể truy vấn sâu từng thông số.

---

## Phần A: Cấu Hình Chuẩn Hóa 4 Video Style Presets (YAML Specification)

```yaml
# Consolidated Video Style Presets exported & verified via JuneYaooo/rea-video
# Resolution baseline: 1080x1920 (9:16 vertical), 30.0 fps
schema_version: "1.0"
generator: "rea-video 0.1.0 + antigravity visual review"
canvas:
  resolution: "1080x1920"
  aspect_ratio: "9:16"
  fps: 30.0

universal_douyin_fashion_rules:
  golden_beat_drop_timestamp_sec: 4.07   # Frame @122 (@122 to @129 across 3/4 viral samples)
  tripod_height_cm: "100-115"            # Waist-to-lower-chest height, slightly low angle (+3 to +5 deg tilt up)
  framing_margins:
    headroom_pct: 12
    footroom_pct: 8
    subject_alignment: "center vertical axis, flanked by doorframes or furniture horizontal hip-line"
  lighting_ratio_stops: "0.3 to 1.1 stops (1.2:1 to 2.1:1 soft frontal/three-quarter key + wall bounce)"

styles:
  - id: "style_01_beat_sync_lookbook"
    name: "Multi-Outfit Beat-Sync Match-Cut Lookbook (卡点换装合集)"
    reference_sample: "sample_videos/01_beat_sync_49_outfits.mp4"
    rea_video_package: "rea_video_exports/01_beat_sync_49_outfits/VIDEO.md"
    target_goal: "Top-of-funnel mega-viral reach & massive Save rate (45%+ Save/Like)"
    target_audience: "Women 20-26, Petite (150-160cm), Korean daily casual/commute"
    duration_range_sec: [15, 25]
    pacing_and_rhythm:
      measured_cuts_per_min: 79.2
      outfit_switch_interval_sec: [0.41, 0.47]   # 12-14 frames @ 30fps = 1 beat @ 128 BPM
      structure:
        - phase: "hook_anticipation"
          time_sec: "0.00-4.07"
          frames: "0-121"
          shot_size: "medium close-up (eye-level)"
          action: "Creator in relatable pajamas + glasses at home preparing; audio silent/ambient until 3.49s build-up"
        - phase: "beat_drop_montage"
          time_sec: "4.07-24.23"
          frames: "122-726"
          shot_size: "full shot (locked tripod, floor tape mark)"
          action: "32-49 outfits hard-cut strictly on every beat, zero flash/zoom transitions"
    camera_lighting_grade:
      support: "locked tripod (2 setups in 1 apartment)"
      lighting_ratio: "2.1:1 (1.1 stops)"
      color_temp_k: "4500-5000K (warm-neutral)"
      lighting_setup: "Soft overhead + frontal diffused indoor light bounced between narrow off-white hallway walls"
      color_grade: "Korean creamy neutral (韩系奶油风): clean whites, lifted shadows, accurate garment colors"
    audio_spec:
      voiceover: false
      bgm_bpm: 128
      bgm_key: "F major"
      loudness_dbfs: -11.2
      peak_dbfs: 0.0
      music_entry_sec: 3.49
      section_drop_sec: 4.07
    packaging_overlays_1080x1920:
      cover_design: "3x3 grid collage of 9 best full-body frames"
      hook_title:
        time_sec: "0.00-4.10"
        position: "center (y ~ 48%)"
        font_height_px: 72          # 3.8% of 1920px
        style: "white bold sans-serif, 3px black outline"
      body_overlays: "None (0% text clutter during rapid outfit showcase)"

  - id: "style_02_25plus_transformation"
    name: "25+ Age-Awakening Before/After Transformation (25+显贵变装)"
    reference_sample: "sample_videos/02_25plus_luxury_transform.mp4"
    rea_video_package: "rea_video_exports/02_25plus_luxury_transform/VIDEO.md"
    target_goal: "High Share + Save rate & emotional resonance with 25-29 upgrading wardrobe"
    target_audience: "Women 25-29 transitioning from casual youth clothes to Quiet Luxury (显贵/轻熟)"
    duration_range_sec: [10, 15]
    pacing_and_rhythm:
      measured_cuts_per_min: 68.6
      outfit_switch_interval_sec: [0.57, 0.60]   # 17-18 frames @ 30fps
      structure:
        - phase: "embedded_poster_cover"
          time_sec: "0.00-0.13"
          frames: "0-3"
          shot_size: "graphic poster card (code_render / static_hold)"
          action: "4-frame magazine cutout collage ('Summer Luxurious Outfits') baked into video start for feed cover"
        - phase: "relatable_before_hook"
          time_sec: "0.13-4.07"
          frames: "4-121"
          shot_size: "full shot"
          action: "Plain oversized white tee + loose black pants + messy bun; ding SFX at 3.0s"
        - phase: "after_luxury_montage"
          time_sec: "4.07-10.50"
          frames: "122-314"
          shot_size: "full shot (upgraded brighter hallway corner + rainbow lens flare on frame @122)"
          action: "11 quiet-luxury outfits cut every 0.58s with subtle skirt/bag motion"
    camera_lighting_grade:
      support: "locked tripod"
      lighting_ratio: "1.2:1 (0.3 stops — ultra-flat high-key beauty lighting)"
      color_temp_k: "4800-5200K (bright neutral daylight)"
      lighting_setup: "Large frontal softbox / window key + overhead white paper lantern practical"
      color_grade: "Airy high-key magazine grade, crisp whites, soft pastel & satin sheen preservation"
    audio_spec:
      voiceover: false
      bgm_bpm: 136
      bgm_key: "C major"
      loudness_dbfs: -18.9
      sfx_hits:
        - time_sec: 3.0
          type: "ding (awakening cue before 4.07s drop)"
    packaging_overlays_1080x1920:
      embedded_cover_title:
        time_sec: "0.00-0.13"
        font_height_px: [84, 57]    # 4.4% + 3.0%
      hook_caption:
        time_sec: "0.40-4.10"
        position: "center"
        font_height_px: 86          # 4.5% of 1920px
        style: "white bold text, black outline, subtle translucent grey backing"
      persistent_body_spec_tag:
        time_sec: "4.10-10.50"
        text_example: "165/100"
        position: "middle-right wall (x ~ 82%, y ~ 28%)"
        font_height_px: 50          # 2.6% of 1920px
        style: "clean minimal white text, no box"

  - id: "style_03_boutique_intellectual_runway"
    name: "Editorial Studio Runway & Progressive Layering (高智感/体制内轻熟展示)"
    reference_sample: "sample_videos/03_commute_intellectual_aura.mp4"
    rea_video_package: "rea_video_exports/03_commute_intellectual_aura/VIDEO.md"
    target_goal: "High-ticket brand positioning & high AOV conversion (Local Brand / Designer Shop)"
    target_audience: "Women 25-29 office professionals, corporate/civil service (体制内/高智感/姐感)"
    duration_range_sec: [28, 36]
    pacing_and_rhythm:
      measured_cuts_per_min: 30.0
      chapter_duration_sec: 8.0     # Exactly 8.0s per Look x 4 Looks = 32.0s
      shot_duration_range_sec: [0.7, 2.4]
      internal_8s_look_choreography:
        - "Step A (1.5-2.4s): Inner base silhouette (fitted knit + skirt/trousers)"
        - "Step B (0.7-1.4s): Jump-cut outer layer on (blazer / jacket / draped scarf + bag)"
        - "Step C (0.7-2.3s): 360-degree hair-flip turn showing back tailoring & drape"
        - "Step D (1.1-1.3s): Confident runway stride straight toward camera (+ optional sunglasses)"
    camera_lighting_grade:
      support: "heavy studio locked tripod at ~100cm waist height with 3.5m walking depth"
      set_design_hack: "Horizontal walnut console table placed behind model at mid-thigh/hip height to visually elongate legs by ~20%"
      lighting_ratio: "1.3:1 (0.4 stops) medium-soft sculptural contrast"
      color_temp_k: "Mixed 3500K warm ceiling accent spots + 4800K front-left softbox against cool grey micro-cement wall"
      color_grade: "Desaturated 'Intellectual Grey' (高级灰/淡人风), deep blacks, warm wood & skin separation"
    audio_spec:
      voiceover: false
      bgm_bpm: 106
      bgm_key: "C major (sung female R&B/pop groove)"
      loudness_dbfs: -8.7
      beat_cut_alignment_pct: 31
    packaging_overlays_1080x1920:
      persistent_chapter_label:
        texts: ["look1", "look2", "look3", "look4"]
        spans_sec: ["0.0-8.0", "8.0-16.4", "16.4-24.0", "24.0-32.0"]
        position: "top-left corner (x ~ 10%, y ~ 7%)"
        font_height_px: 88          # 4.5%-4.8% of 1920px
        style: "editorial serif white/light-grey bold text, zero flashy stickers"

  - id: "style_04_immersive_multi_wear_tutorial"
    name: "Immersive Results-First Multi-Way Dressing Tutorial (沉浸式一衣多搭口播)"
    reference_sample: "sample_videos/04_immersive_one_piece_multi_wear.mp4"
    rea_video_package: "rea_video_exports/04_immersive_one_piece_multi_wear/VIDEO.md"
    target_goal: "Direct E-Commerce / Affiliate conversion + Ultra-high Save rate (48%+ Save/Like)"
    target_audience: "Women 20-29 practical shoppers seeking capsule versatility (一衣多穿 / 不露腿)"
    duration_range_sec: [60, 95]
    pacing_and_rhythm:
      measured_cuts_per_min: 20.2
      average_shot_sec: 2.97
      source_cadence: "24fps cinema timeline (exported/transcoded to 30fps)"
      structure:
        - phase: "results_first_teaser_montage"
          time_sec: "0.00-4.33"
          frames: "0-129"
          action: "7 completed outfits cut rapidly (~0.61s/shot) under persistent POV pain-point title banner"
        - phase: "4_product_chapters_x_2_ways"
          time_sec: "4.33-92.03"
          chapters_start_sec: [4.33, 24.83, 46.77, 64.87]
          chapter_blueprint:
            - "1. Tactile Close-Up (1.8-2.4s): Walk close to lens holding garment so background blurs; show fabric loft/texture + top-left SKU tag"
            - "2. Way A Live Layering (8-10s): Step back to bedroom rug in base wear; layer shirt/vest/coat/buttons/scarf step-by-step via crisp jump cuts"
            - "3. Way B + Outfit Bridge (8-10s): Swap pants/skirt & pull drawstring/hat; bridge seamlessly into next jacket using the same inner base"
    camera_lighting_grade:
      support: "locked tripod in lived-in cozy apartment bedroom/hallway corner (rug, sofa edge, wall canvas)"
      lighting_ratio: "1.4:1 (0.4 stops) three-quarter key + fill"
      color_temp_k: "4000-4300K (warm cozy domestic cream)"
      color_grade: "Warm domestic cream aesthetic (居家奶油暖调), soft highlights preserving pastel/white fabric detail"
    audio_spec:
      voiceover: true
      voice_presence_pct: 92.2
      voice_style: "Brisk, warm, intimate bestie-in-bedroom female voiceover (~2.2 lines/sec), laid smoothly across jump cuts"
      bgm: "None or barely audible (-30 dBFS+) so voice dominates 100%"
      loudness_dbfs: -11.0
    packaging_overlays_1080x1920:
      teaser_pov_banner:
        time_sec: "0.00-4.33"
        position: "top-center (y ~ 12%)"
        text_template: "pov：一个人在家研究[品类名]穿搭\n都是[核心痛点]，[季节场景]\n（一衣多搭版）"
      chapter_sku_badge:
        position: "top-left (y ~ 10%)"
        text_template: "第X件 | [品牌/款名（货号XXXX）]"
      conversational_subtitles:
        line_count_per_90s: ~110
        position: "lower-third (y ~ 73%)"
        font_height_px: 58          # 3.0% of 1920px
        style: "white text, thin black outline, dynamic keyword color highlight synced to speech"

```


---

## Phần B — Mẫu 01: Beat-Sync 49 Bộ Đồ (@158的面条 — 24.23s, 80.3 vạn tim, 45.5% lưu)


### Tổng quan VIDEO.md

---
videomd: 1
name: 01-beat-sync-49-outfits
description: 'Mega-viral petite (158cm) Korean-style autumn lookbook packing 49 outfits into 24.2s via locked-tripod beat-synced match cuts. Made with (inferred): live action 100%'
source:
  file: 01_beat_sync_49_outfits.mp4
  sha256: 73f914f2c628c27332d7ea5da3959c9f266d68c287b0bd582078f0bbfe073955
  duration: 24.233
  size: 1080x1920
  fps: 30.0
  aspect: '9:16'
shots: 33
lang: en
made_mix:
  live_action: 1.0
confidence: 0.741
readers:
- tools
- agent
open_questions: 2
generator:
  name: rea-video
  version: 0.1.0
---

# 01_beat_sync_49_outfits.mp4

**Verdict** (inferred): Mixed production: live action 100%; overlays: styled text, static graphics, subtitles (composited in code / an editor); real material used: live footage (24.2s); audio: music 127.6BPM (to confirm, leaning stock library music); packaging: styled text ×1, text labels ×2
**What it says**: Mega-viral petite (158cm) Korean-style autumn lookbook packing 49 outfits into 24.2s via locked-tripod beat-synced match cuts.
**Narrative**: #01 grab attention → #02-33 show evidence
**Made with** (inferred, by duration): live action 100%
**Remake**: live action 33 shots → 1 scene, 2 camera setups
**Real material to collect**: 33 shots (100% of the duration), list in `video/remake.md`

## Next steps

- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again

## Open questions

- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were found on the separ…
- music source to confirm: most likely stock library music (63%); how to check is under “Sound”

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 2791 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 262 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 301 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 396 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 828 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/look.md | 1319 | Camera, lighting and editing · for filmed shots: framing, camera, lighting, kit
video/packaging.md | 199 | Packaging · subtitles, styled text, stickers, picture-in-picture: timing and style
video/remake.md | 499 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 525 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 124028 | Full raw data · for programs; a model rarely needs it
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



### Thông số Quay, Ánh sáng, Màu sắc & Dựng (look.md)

---
videomd: 1
part: look
tokens: 1308
---

## Camera, lighting and editing

- Framing: shot size full shot 83%, medium close-up 17%; camera angle slightly low angle; subject is the in-focus region (no face; shot size is an estimate)
- Camera: moving camera (gimbal / handheld pan) 100%; typical move pan / track
- Lighting: backlit / background brighter than subject. Key light frame left, three-quarter front, at subject height; lighting ratio about 2.1:1 (1.1 stops); hard light (sharp shadow edge); colour temperature neutral (about 5000K); background clearly blurred (shallow depth of field / portrait mode)
- Grade: natural (close to the original colours); normal saturation, normal contrast, normal blacks, overall neutral
- Editing: 79.2 cuts per minute, 0.73s average live-action shot; 3 camera set-up(s) / location(s); 13 jump cut(s) and 1 punch-in(s) within the same set-up; inserts (screenshots / screen recordings / cards / stock) take 0%
- Format: handheld product shots (unboxing / selling / POV) (face as subject 17%, objects / hands as subject 83%, handheld 100%); image readers: Multi-outfit Beat-Sync Match-Cut Lookbook (卡点换装合集)

**Shooting plan for the remake**

1. Format: handheld product shots
2. Framing: mostly full shot, slightly low angle
3. Camera: moving camera (gimbal / handheld pan) 100%; typical move pan / track
4. Lighting: backlit / background brighter than subject — the background (window, sky, bright wall) is brighter than the subject, which relies on bounce or exposure compensation
5. Editing: 79.2 cuts per minute, 0.73s average live-action shot; 3 camera set-up(s) / location(s); 13 jump cut(s) and 1 punch-in(s) within the same set-up; inserts (screenshots / screen recordings / cards / stock) take 0%

Gear:
- object with its back to the window, bounce board or white card as fill from the front
- Note: background clearly blurred (shallow depth of field / portrait mode)

**Per-item measurements and image readings (22)**

| Aspect | Item | Verdict | Sources |
|---|---|---|---|
| Framing | shot size | full shot | measured; agent review |
| Framing | camera angle | slightly low angle (waist-to-chest height, ~100-115cm) to elongate leg proportions | agent review |
| Framing | composition | centered vertical 9:16 framing, doorframes acting as natural frame-within-frame leading lines, ~12% headroom and ~8% footroom | agent review |
| Camera | camera support | locked tripod | measured: moving camera (gimbal / handheld pan); agent review |
| Camera | lens | smartphone main rear wide camera (24-26mm equivalent) | agent review |
| Camera | speed | normal 1x speed (30fps) | agent review |
| Camera | set-ups / locations | 2 setups in 1 home location: close-up selfie/tripod hook (0-4.1s) + locked waist-height full-body hallway tripod (4.1-24.2s) | agent review |
| Camera | likely gear | iPhone / flagship smartphone rear main camera on locked tripod + floor tape mark | agent review |
| Lighting | location | indoor apartment hallway / living room, daytime/evening controlled indoor light | agent review |
| Lighting | key light | frontal-top diffused indoor ceiling/softbox key light (~30-45 deg elevation) | agent review |
| Lighting | soft / hard | hard light (sharp shadow edge) | measured; agent review: soft diffused light with gentle shadow falloff on wall |
| Lighting | fill | ambient bounce off white/beige hallway walls keeping shadow detail open | agent review |
| Lighting | rim / backlight | subtle overhead ceiling fixture separation on hair | agent review |
| Lighting | catchlight | small soft dot/panel catchlight | agent review |
| Lighting | practicals | overhead pendant/recessed ceiling light | agent review |
| Lighting | colour temperature | neutral (about 5000K) | measured; agent review: warm-neutral (4000K-4800K) |
| Lighting | lighting set-up | Frontal softbox / diffused overhead key + natural white-wall bounce fill | agent review |
| Lighting | overall lighting | Soft overhead + frontal diffused indoor lighting bounced between narrow off-white hallway walls for shadow-free garment clarity | agent review |
| Grade | colour grade | natural (close to the original colours) | measured; agent review: Clean Korean neutral-warm natural grade: slightly lifted blacks, clean skin tones, moderate-low background saturation so garment colors pop |
| Grade | overall grade | Warm-creamy Korean minimal aesthetic (韩系奶油风), clean whites, true-to-life autumn earth tones (camel, charcoal, olive, pastel pink) | agent review |
| Editing | editing style | 4.07s intro hook -> hard beat-synced match cuts every 1 beat (~0.45s at 128 BPM), zero transitions/flashes so cuts feel effortless | agent review |
| Format | video format | Multi-outfit Beat-Sync Match-Cut Lookbook (卡点换装合集) | measured: handheld product shots (unboxing / selling / POV); agent review |

- Note: lighting ratio, soft / hard, colour temperature and shot size are measured on the subject's pixels (the face when there is one, otherwise the in-focus region, which is an estimate); platform transcodes crush the shadows, so hardness and fill read conservative; camera angle, light source, catchlight and rim light follow the image readers. Where measurement and readers disagree, both are listed.



### Nhịp cắt & Keyframes (rhythm.md)

---
videomd: 1
part: rhythm
tokens: 817
---

# Rhythm and key frames

30 fps. The @number after a time is the original's frame number (from 0): line cuts and key frames up by frame number, rounded seconds can be a frame off.

## Key frames per shot

- #1: 0.000s @0 first, 0.100s @3 change, 0.633s @19 change, 1.133s @34 change, 1.633s @49 change, 2.133s @64 change, 2.633s @79 change, 3.133s @94 change, 3.633s @109 change, 3.833s @115 change, 4.033s @121 change
- #2: 4.067s @122 first, 4.367s @131 change, 4.600s @138 change, 4.833s @145 change
- #3: 4.867s @146 first, 5.400s @162 change, 6.033s @181 change, 6.100s @183 change
- #4: 6.133s @184 first, 6.633s @199 change, 6.833s @205 change, 6.933s @208 change
- #5: 6.967s @209 first, 7.300s @219 change, 7.400s @222 change
- #6: 7.433s @223 first, 7.467s @224 change, 7.767s @233 change, 7.833s @235 change
- #7: 7.867s @236 first, 8.133s @244 change, 8.200s @246 change
- #8: 8.233s @247 first, 8.267s @248 change, 8.600s @258 change, 8.667s @260 change
- #9: 8.700s @261 first, 8.733s @262 change, 9.267s @278 change, 9.367s @281 change, 9.433s @283 change
- #10: 9.467s @284 first, 9.500s @285 change, 9.767s @293 change, 9.833s @295 change
- #11: 9.867s @296 first, 10.233s @307 change, 10.300s @309 change
- #12: 10.333s @310 first, 10.867s @326 change, 11.100s @333 change, 11.167s @335 change
- #13: 11.200s @336 first, 11.500s @345 change, 11.600s @348 change
- #14: 11.633s @349 first, 11.900s @357 change, 12.000s @360 change
- #15: 12.033s @361 first, 12.300s @369 change, 12.400s @372 change
- #16: 12.433s @373 first, 12.767s @383 change, 12.833s @385 change
- #17: 12.867s @386 first, 13.233s @397 change, 13.300s @399 change
- #18: 13.333s @400 first, 13.533s @406 change, 13.733s @412 change
- #19: 13.767s @413 first, 14.300s @429 change, 14.467s @434 change, 14.667s @440 change, 14.733s @442 change
- #20: 14.767s @443 first, 14.800s @444 change, 14.967s @449 change, 15.067s @452 change
- #21: 15.100s @453 first, 15.133s @454 change, 15.467s @464 change, 15.567s @467 change
- #22: 15.600s @468 first, 15.933s @478 change, 16.000s @480 change
- #23: 16.033s @481 first, 16.067s @482 change, 16.133s @484 change, 16.233s @487 change, 16.367s @491 change, 16.467s @494 change
- #24: 16.500s @495 first, 16.767s @503 change, 16.867s @506 change
- #25: 16.900s @507 first, 17.167s @515 change, 17.267s @518 change
- #26: 17.300s @519 first, 17.500s @525 change, 17.533s @526 change, 17.667s @530 change, 17.833s @535 change, 18.000s @540 change, 18.500s @555 change, 18.600s @558 change
- #27: 18.633s @559 first, 19.000s @570 change, 19.067s @572 change
- #28: 19.100s @573 first, 19.467s @584 change, 19.567s @587 change
- #29: 19.600s @588 first, 19.967s @599 change, 20.067s @602 change
- #30: 20.100s @603 first, 20.633s @619 change, 20.733s @622 change, 21.167s @635 change, 21.267s @638 change, 21.833s @655 change, 21.967s @659 change, 22.000s @660 change, 22.067s @662 change
- #31: 22.100s @663 first, 22.133s @664 change, 22.267s @668 change, 22.367s @671 change, 22.700s @681 change, 22.800s @684 change, 23.167s @695 change, 23.267s @698 change
- #32: 23.300s @699 first, 23.400s @702 change, 23.533s @706 change, 23.667s @710 change, 23.767s @713 change
- #33: 23.800s @714 first, 24.133s @724 change, 24.200s @726 change



### Lớp chữ & Packaging (packaging.md)

---
videomd: 1
part: packaging
tokens: 186
---

## Packaging layer (subtitles / styled text / stickers / sound-effect hits)

- styled text ×1 (large size, tilted): "JJ"
- text label ×2: "开启我2026秋日穿搭第一弹", "aveYAWae"

**text timeline (3 rows)**

| Time | Kind | Text | Style | In / out | SFX |
|---|---|---|---|---|---|
| 0.00–4.10s | text label | 开启我2026秋日穿搭第一弹 ⏎ （49套） | white text, black outline, line height 3.8% (about 72px) | hard out | — |
| 17.00–17.10s | text label | aveYAWae | grey text, line height 3.2% (about 61px) | hard in / hard out | — |
| 17.00–17.10s | styled text | JJ | black text, grey outline, line height 8.1% (about 155px) | hard in / hard out | — |

- Remake: styled version in `packaging/overlays.ass`



### Âm thanh & Nhịp BPM (sound.md)

---
videomd: 1
part: sound
tokens: 385
---

## Sound

**Music**

- Tempo: 128 BPM; F major; ending: cut off hard
- Source: to confirm
- Remake: The original track leans stock library music: search a library by BPM / mood / key for a similar track, or generate a royalty-free track in a similar style with AI

**Listen to the tracks**

- music: [stems/music.wav](stems/music.wav)

**Sound measurements and evidence**

- Loudness -11.2 dBFS, peak 0.0 dBFS
- sound runs across cuts, laid in post as one bed (background changes 4.2dB at cuts vs 2.9dB within shots)
- tempo may also be 63.8/255.2 BPM; music on 82% of the duration (3.49–23.46s); section changes at 4.0s, 15.0s; 28% of cuts land on a beat (chance: about 25%)
- Music source: to confirm (stock library music 63%, well-known song 23%, AI-generated music 13%)
  - The music is a bed under the picture: in a regular video the bed usually comes from a stock library (prior)
  - The music is hard-cut at the end (still at full level when the video stops): typical of a trimmed existing track
  - Nothing about this track beyond the format prior and weak cues like the ending (no source heard, no platform music tag): source to confirm; an AI-generated bed cannot be told from a library bed here
  - How to confirm: Check the music tag on the original Douyin / Xiaohongshu / TikTok post: a song title → existing track; "original sound - @creator" → uploaded by the creator (for music videos, usually an AI song)
  - How to confirm: Run it through Shazam / ACRCloud or another song-ID service: a hit means an existing song



---

## Phần B — Mẫu 02: Biến Hình Tuổi 25+ Sang Trọng (@郭一一 — 10.50s, 5.1 vạn tim, 38.5% lưu)


### Tổng quan VIDEO.md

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



### Thông số Quay, Ánh sáng, Màu sắc & Dựng (look.md)

---
videomd: 1
part: look
tokens: 1389
---

## Camera, lighting and editing

- Framing: shot size full shot 100%; camera angle slightly low angle; subject is the in-focus region (no face; shot size is an estimate)
- Camera: moving camera (gimbal / handheld pan) 62%, fixed camera (tripod / mount / on the desk) 38%; typical move pull-out
- Lighting: soft frontal light (flat light). Key light frontal (from the camera side; both sides of the subject about equally bright), from above (ceiling light / street lamp / high source); lighting ratio about 1.2:1 (0.3 stops); hard light (sharp shadow edge); colour temperature cool (daylight / cool-white LED); background clearly blurred (shallow depth of field / portrait mode)
- Grade: natural (close to the original colours); low saturation, normal contrast, normal blacks, overall neutral
- Editing: 68.6 cuts per minute, 0.86s average live-action shot; 4 camera set-up(s) / location(s); 2 jump cut(s) and 0 punch-in(s) within the same set-up; inserts (screenshots / screen recordings / cards / stock) take 1%
- Format: handheld product shots (unboxing / selling / POV) (face as subject 0%, objects / hands as subject 100%, handheld 62%); image readers: Before/After Age-Awakening Transformation + Fast Lookbook (25+显贵变装合集)

**Shooting plan for the remake**

1. Format: handheld product shots
2. Framing: mostly full shot, slightly low angle
3. Camera: moving camera (gimbal / handheld pan) 62%, fixed camera (tripod / mount / on the desk) 38%; typical move pull-out
4. Lighting: soft frontal light (flat light) — a large source from the camera side, almost no shadow on the subject: facing a window, a ring light, or a big softbox behind the camera
5. Editing: 68.6 cuts per minute, 0.86s average live-action shot; 4 camera set-up(s) / location(s); 2 jump cut(s) and 0 punch-in(s) within the same set-up; inserts (screenshots / screen recordings / cards / stock) take 1%

Gear:
- one large soft light straight above the desk / behind the camera (or two, symmetrical at 45°)
- white desk or white cards to bounce; shadows go lighter
- Note: background clearly blurred (shallow depth of field / portrait mode)

**Per-item measurements and image readings (22)**

| Aspect | Item | Verdict | Sources |
|---|---|---|---|
| Framing | shot size | full shot | measured; agent review |
| Framing | camera angle | slightly low angle (waist-to-chest height, ~100-115cm) to elongate leg proportions | agent review |
| Framing | composition | centered vertical 9:16 framing, doorframes acting as natural frame-within-frame leading lines, ~12% headroom and ~8% footroom | agent review |
| Camera | camera support | locked tripod | measured: mixed: moving camera (gimbal / handheld pan) 62%, fixed camera (tripod / mount / on the desk) 38%; agent review |
| Camera | lens | smartphone main rear wide camera (24-26mm equivalent) | agent review |
| Camera | speed | normal 1x speed (30fps) | agent review |
| Camera | set-ups / locations | 1 graphic cover frame + 2 locked-tripod indoor setups (living room plain Before angle + bright hallway corner with paper lantern After angle) | agent review |
| Camera | likely gear | Smartphone main rear camera on waist-high tripod | agent review |
| Lighting | location | indoor apartment hallway / living room, daytime/evening controlled indoor light | agent review |
| Lighting | key light | frontal-top diffused indoor ceiling/softbox key light (~30-45 deg elevation) | agent review |
| Lighting | soft / hard | hard light (sharp shadow edge) | measured; agent review: soft diffused light with gentle shadow falloff on wall |
| Lighting | fill | ambient bounce off white/beige hallway walls keeping shadow detail open | agent review |
| Lighting | rim / backlight | subtle overhead ceiling fixture separation on hair | agent review |
| Lighting | catchlight | small soft dot/panel catchlight | agent review |
| Lighting | practicals | overhead pendant/recessed ceiling light | agent review |
| Lighting | colour temperature | cool (daylight / cool-white LED) | measured; agent review: warm-neutral (4000K-4800K) |
| Lighting | lighting set-up | Frontal softbox / diffused overhead key + natural white-wall bounce fill | agent review |
| Lighting | overall lighting | Bright frontal-left soft key light (window/softbox) + overhead white paper lantern practical creating airy high-key quiet-luxury look | agent review |
| Grade | colour grade | natural (close to the original colours) | measured; agent review: Clean Korean neutral-warm natural grade: slightly lifted blacks, clean skin tones, moderate-low background saturation so garment colors pop |
| Grade | overall grade | Airy neutral-bright magazine grade: crisp whites, soft pastel lavender/sage/cream tones, rainbow flare accent on transformation cut at 4.07s | agent review |
| Editing | editing style | 0.13s cover frame -> 3.93s Before setup -> rainbow lens-flare beat drop at frame @122 (4.07s) -> 11 outfits at 0.58s uniform cadence | agent review |
| Format | video format | Before/After Age-Awakening Transformation + Fast Lookbook (25+显贵变装合集) | measured: handheld product shots (unboxing / selling / POV); agent review |

- Note: lighting ratio, soft / hard, colour temperature and shot size are measured on the subject's pixels (the face when there is one, otherwise the in-focus region, which is an estimate); platform transcodes crush the shadows, so hardness and fill read conservative; camera angle, light source, catchlight and rim light follow the image readers. Where measurement and readers disagree, both are listed.



### Nhịp cắt & Keyframes (rhythm.md)

---
videomd: 1
part: rhythm
tokens: 298
---

# Rhythm and key frames

30 fps. The @number after a time is the original's frame number (from 0): line cuts and key frames up by frame number, rounded seconds can be a frame off.

## Key frames per shot

- #1: 0.000s @0 first
- #2: 0.133s @4 first, 0.633s @19 change, 1.133s @34 change, 1.633s @49 change, 1.767s @53 change, 2.133s @64 change, 2.633s @79 change, 2.833s @85 change, 3.000s @90 change, 3.667s @110 change, 3.767s @113 change, 4.033s @121 change
- #3: 4.067s @122 first, 4.533s @136 change, 4.600s @138 change
- #4: 4.633s @139 first, 5.133s @154 change, 5.200s @156 change
- #5: 5.233s @157 first, 5.733s @172 change, 5.800s @174 change
- #6: 5.833s @175 first, 5.867s @176 change, 6.333s @190 change, 6.400s @192 change
- #7: 6.433s @193 first, 6.900s @207 change, 6.967s @209 change
- #8: 7.000s @210 first, 7.467s @224 change, 7.533s @226 change
- #9: 7.567s @227 first, 8.067s @242 change, 8.133s @244 change
- #10: 8.167s @245 first, 8.633s @259 change, 8.700s @261 change
- #11: 8.733s @262 first, 9.200s @276 change, 9.300s @279 change
- #12: 9.333s @280 first, 9.800s @294 change, 9.867s @296 change
- #13: 9.900s @297 first, 10.400s @312 change, 10.467s @314 change



### Lớp chữ & Packaging (packaging.md)

---
videomd: 1
part: packaging
tokens: 147
---

## Packaging layer (subtitles / styled text / stickers / sound-effect hits)

- text label ×2: "当我意识到过了25岁 就得穿", "165/100"

**text timeline (2 rows)**

| Time | Kind | Text | Style | In / out | SFX |
|---|---|---|---|---|---|
| 0.40–4.10s | text label | 当我意识到过了25岁 ⏎ 就得穿点显贵的 | white text, black outline, grey box, line height 4.5% (about 86px) | hard in / hard out | — |
| 4.10–10.50s | text label | 165/100 | white text, line height 2.6% (about 50px) | hard in | — |

- Remake: styled version in `packaging/overlays.ass`



### Âm thanh & Nhịp BPM (sound.md)

---
videomd: 1
part: sound
tokens: 356
---

## Sound

**Music**

- Tempo: 136 BPM; C major; ending: ends before the video
- Source: to confirm
- Remake: The original track leans stock library music: search a library by BPM / mood / key for a similar track, or generate a royalty-free track in a similar style with AI

**Listen to the tracks**

- music: [stems/music.wav](stems/music.wav)

**Sound measurements and evidence**

- Loudness -18.9 dBFS, peak -7.6 dBFS
- sound runs across cuts, laid in post as one bed (background changes 8.1dB at cuts vs 8.2dB within shots)
- tempo may also be 68.0/272.0 BPM; music on 91% of the duration (0.0–9.49s); section changes at 4.0s; 9% of cuts land on a beat (chance: about 29%)
- Music source: to confirm (stock library music 60%, AI-generated music 20%, well-known song 20%)
  - The music is a bed under the picture: in a regular video the bed usually comes from a stock library (prior)
  - Nothing about this track beyond the format prior and weak cues like the ending (no source heard, no platform music tag): source to confirm; an AI-generated bed cannot be told from a library bed here
  - How to confirm: Check the music tag on the original Douyin / Xiaohongshu / TikTok post: a song title → existing track; "original sound - @creator" → uploaded by the creator (for music videos, usually an AI song)
  - How to confirm: Run it through Shazam / ACRCloud or another song-ID service: a hit means an existing song



---

## Phần B — Mẫu 03: Boutique Công Sở Cao Trí Cảm (@一桶江山 — 31.97s, 3.5 vạn tim)


### Tổng quan VIDEO.md

---
videomd: 1
name: 03-commute-intellectual-aura
description: 'Boutique-grade 25-29 intellectual office commute (体制内高智感) showcase presenting 4 grey-palette looks across 32s (8.0s per look) with progressive layering and runway motion. Made with (inferred): live action 100%'
source:
  file: 03_commute_intellectual_aura.mp4
  sha256: c4f8b173f716e9403d25998a61ae86b8600a64c8add11351088fa7d2fc80cb21
  duration: 31.967
  size: 1080x1920
  fps: 30.0
  aspect: '9:16'
shots: 17
lang: en
made_mix:
  live_action: 1.0
confidence: 0.753
readers:
- tools
- agent
open_questions: 2
generator:
  name: rea-video
  version: 0.1.0
---

# 03_commute_intellectual_aura.mp4

**Verdict** (inferred): Mixed production: live action 100%; overlays: static graphics, title (composited in code / an editor); real material used: live footage (32.0s); audio: voice + music 105.5BPM (AI-generated music); packaging: text labels ×4
**What it says**: Boutique-grade 25-29 intellectual office commute (体制内高智感) showcase presenting 4 grey-palette looks across 32s (8.0s per look) with progressive layering and runway motion.
**Narrative**: #01-02 grab attention → #03-17 show evidence
**Made with** (inferred, by duration): live action 100%
**Remake**: live action 17 shots → 1 scene, 2 camera setups
**Real material to collect**: 17 shots (100% of the duration), list in `video/remake.md`

## Next steps

- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again

## Open questions

- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were found on the separ…
- music source to confirm: most likely AI-generated music (45%); how to check is under “Sound”

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 1638 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 214 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 288 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 476 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 636 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/look.md | 1445 | Camera, lighting and editing · for filmed shots: framing, camera, lighting, kit
video/packaging.md | 240 | Packaging · subtitles, styled text, stickers, picture-in-picture: timing and style
video/remake.md | 628 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 546 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 65665 | Full raw data · for programs; a model rarely needs it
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



### Thông số Quay, Ánh sáng, Màu sắc & Dựng (look.md)

---
videomd: 1
part: look
tokens: 1434
---

## Camera, lighting and editing

- Framing: shot size full shot 100%; camera angle slightly low angle; subject is the in-focus region (no face; shot size is an estimate)
- Camera: fixed camera (tripod / mount / on the desk) 65%, moving camera (gimbal / handheld pan) 35%
- Lighting: backlit / background brighter than subject. Key light frontal (from the camera side; both sides of the subject about equally bright), from above (ceiling light / street lamp / high source); lighting ratio about 1.3:1 (0.4 stops); medium-soft; colour temperature warm (about 3000–4000K); subject and background differ in colour temperature: mixed sources (e.g. warm lamp + cool window light / screen); background clearly blurred (shallow depth of field / portrait mode)
- Grade: natural (close to the original colours); normal saturation, normal contrast, normal blacks, overall neutral
- Editing: 30.0 cuts per minute, 1.88s average live-action shot; 3 camera set-up(s) / location(s); 5 jump cut(s) and 2 punch-in(s) within the same set-up; inserts (screenshots / screen recordings / cards / stock) take 0%; 81% of cuts land in pauses of the speech (cutting on breaths)
- Format: tabletop / object shoot (face as subject 0%, objects / hands as subject 100%, handheld 35%); image readers: Editorial Studio Runway & Progressive Layering Showcase (高智感轻熟多角度展示)

**Shooting plan for the remake**

1. Format: tabletop / object shoot
2. Framing: mostly full shot, slightly low angle
3. Camera: fixed camera (tripod / mount / on the desk) 65%, moving camera (gimbal / handheld pan) 35%
4. Lighting: backlit / background brighter than subject — the background (window, sky, bright wall) is brighter than the subject, which relies on bounce or exposure compensation
5. Editing: 30.0 cuts per minute, 1.88s average live-action shot; 3 camera set-up(s) / location(s); 5 jump cut(s) and 2 punch-in(s) within the same set-up; inserts (screenshots / screen recordings / cards / stock) take 0%; 81% of cuts land in pauses of the speech (cutting on breaths)

Gear:
- object with its back to the window, bounce board or white card as fill from the front
- Note: subject and background differ in colour temperature: mixed sources (e.g. warm lamp + cool window light / screen)
- Note: background clearly blurred (shallow depth of field / portrait mode)

**Per-item measurements and image readings (22)**

| Aspect | Item | Verdict | Sources |
|---|---|---|---|
| Framing | shot size | full shot | measured; agent review |
| Framing | camera angle | slightly low angle (waist-to-chest height, ~100-115cm) to elongate leg proportions | agent review |
| Framing | composition | centered vertical 9:16 framing, doorframes acting as natural frame-within-frame leading lines, ~12% headroom and ~8% footroom | agent review |
| Camera | camera support | locked tripod | measured: mixed: fixed camera (tripod / mount / on the desk) 65%, moving camera (gimbal / handheld pan) 35%; agent review |
| Camera | lens | smartphone main rear wide camera (24-26mm equivalent) | agent review |
| Camera | speed | normal 1x speed (30fps) | agent review |
| Camera | set-ups / locations | 1 locked studio tripod setup at waist height (~100cm), full-body vertical framing with runway depth for walking toward lens | agent review |
| Camera | likely gear | Mirrorless camera or flagship smartphone 1x/2x lens on heavy studio tripod | agent review |
| Lighting | location | indoor minimalist boutique studio, controlled studio lighting | agent review |
| Lighting | key light | large studio softbox front-left 45 deg + two recessed ceiling downlights | agent review |
| Lighting | soft / hard | medium-soft | measured; agent review: soft diffused light with gentle shadow falloff on wall |
| Lighting | fill | ambient bounce off white/beige hallway walls keeping shadow detail open | agent review |
| Lighting | rim / backlight | subtle overhead ceiling fixture separation on hair | agent review |
| Lighting | catchlight | small soft dot/panel catchlight | agent review |
| Lighting | practicals | overhead pendant/recessed ceiling light | agent review |
| Lighting | colour temperature | warm (about 3000–4000K) | measured; agent review: warm-neutral (4000K-4800K) |
| Lighting | lighting set-up | Directional front-left softbox key + recessed ceiling accent spots (sculptural editorial contrast) | agent review |
| Lighting | overall lighting | Directional studio softbox key from front-left + 2 warm recessed ceiling practical spotlights creating sculptural shadow contrast and glossy hair highlights | agent review |
| Grade | colour grade | natural (close to the original colours) | measured; agent review: Desaturated 'Intellectual Grey' (高级灰) editorial grade with deep rich blacks and warm wood/skin accents |
| Grade | overall grade | Low-saturation 'Intellectual Grey' (高级灰/淡人风) editorial grade: cool-grey micro-cement wall balanced against warm olive carpet and rich walnut console | agent review |
| Editing | editing style | 106 BPM groove-driven multi-angle movement cuts within a single locked frame (0.7s-2.3s dynamic action cuts per pose/turn) | agent review |
| Format | video format | Editorial Studio Runway & Progressive Layering Showcase (高智感轻熟多角度展示) | measured: tabletop / object shoot; agent review |

- Note: lighting ratio, soft / hard, colour temperature and shot size are measured on the subject's pixels (the face when there is one, otherwise the in-focus region, which is an estimate); platform transcodes crush the shadows, so hardness and fill read conservative; camera angle, light source, catchlight and rim light follow the image readers. Where measurement and readers disagree, both are listed.



### Nhịp cắt & Keyframes (rhythm.md)

---
videomd: 1
part: rhythm
tokens: 625
---

# Rhythm and key frames

30 fps. The @number after a time is the original's frame number (from 0): line cuts and key frames up by frame number, rounded seconds can be a frame off.

## Key frames per shot

- #1: 0.000s @0 first, 0.567s @17 change, 0.667s @20 change, 0.900s @27 change, 1.200s @36 change, 1.700s @51 change, 2.267s @68 change, 2.333s @70 change
- #2: 2.367s @71 first, 3.000s @90 change, 3.067s @92 change
- #3: 3.100s @93 first, 3.733s @112 change, 3.800s @114 change
- #4: 3.833s @115 first, 4.400s @132 change, 4.467s @134 change
- #5: 4.500s @135 first, 5.000s @150 change, 5.100s @153 change, 5.500s @165 change, 5.967s @179 change, 6.000s @180 change, 6.400s @192 change, 6.500s @195 change, 6.700s @201 change, 6.767s @203 change
- #6: 6.800s @204 first, 7.300s @219 change, 7.867s @236 change, 7.933s @238 change
- #7: 7.967s @239 first, 8.000s @240 change, 8.067s @242 change, 8.167s @245 change, 8.700s @261 change, 9.200s @276 change, 9.700s @291 change, 10.000s @300 change, 10.067s @302 change
- #8: 10.100s @303 first, 10.667s @320 change, 11.100s @333 change, 11.600s @348 change, 12.100s @363 change, 12.600s @378 change, 13.100s @393 change, 13.600s @408 change, 13.867s @416 change, 14.100s @423 change, 14.533s @436 change, 15.167s @455 change
- #9: 15.200s @456 first, 15.700s @471 change, 16.333s @490 change, 16.400s @492 change
- #10: 16.433s @493 first, 16.967s @509 change, 17.267s @518 change, 17.967s @539 change, 18.467s @554 change, 18.967s @569 change, 19.467s @584 change, 19.967s @599 change, 20.467s @614 change, 20.667s @620 change, 20.967s @629 change, 21.500s @645 change
- #11: 21.533s @646 first, 22.067s @662 change, 22.567s @677 change, 22.800s @684 change, 22.900s @687 change
- #12: 22.933s @688 first, 23.433s @703 change, 23.900s @717 change, 23.967s @719 change
- #13: 24.000s @720 first, 24.067s @722 change, 24.433s @733 change, 24.600s @738 change, 24.667s @740 change, 25.000s @750 change, 25.067s @752 change
- #14: 25.100s @753 first, 25.600s @768 change, 25.800s @774 change, 25.867s @776 change
- #15: 25.900s @777 first, 26.400s @792 change, 26.733s @802 change, 26.900s @807 change, 27.400s @822 change, 27.867s @836 change, 27.933s @838 change
- #16: 27.967s @839 first, 28.500s @855 change, 29.000s @870 change, 29.500s @885 change, 29.733s @892 change, 30.000s @900 change, 30.533s @916 change, 30.600s @918 change
- #17: 30.633s @919 first, 31.133s @934 change, 31.633s @949 change, 31.867s @956 change, 31.933s @958 change



### Lớp chữ & Packaging (packaging.md)

---
videomd: 1
part: packaging
tokens: 228
---

## Packaging layer (subtitles / styled text / stickers / sound-effect hits)

- text label ×4: "look2", "look3", "look4", "8"
- 1 persistent layers (unchanged across cuts: lay each on once for its span, not per shot): text label "look2" 0.0–32.0s (3 spans)

**text timeline (4 rows)**

| Time | Kind | Text | Style | In / out | SFX |
|---|---|---|---|---|---|
| 0.00–16.10s | text label | look2 | grey text, white outline, bold, line height 4.5% (about 87px) | shrink out | — |
| 0.00–1.60s | text label | 8 | white text, grey outline, grey box, bold, line height 2.0% (about 39px) | — | — |
| 16.50–24.00s | text label | look3 | grey text, white outline, bold, line height 4.5% (about 87px) | hard in / hard out | — |
| 24.00–31.97s | text label | look4 | grey text, white outline, bold, line height 4.8% (about 92px) | hard in | — |

- Remake: styled version in `packaging/overlays.ass`



### Âm thanh & Nhịp BPM (sound.md)

---
videomd: 1
part: sound
tokens: 464
---

## Sound

**Voice**

- sung
- Source: human recording
- Remake: record it yourself: phone or lavalier mic close to the mouth, in a quiet room; rewrite the lines from the script table

**Music**

- Tempo: 106 BPM; C major; ending: ends before the video
- Source: AI-generated music
- Remake: The original track leans AI-generated: regenerate with Suno or similar (capsule-cinema UniversalMusicGenerationTool) matching style / BPM / key; for an MV, rewrite the lyrics for the new content too

**Listen to the tracks**

- voice: [stems/vocals.wav](stems/vocals.wav)
- music: [stems/music.wav](stems/music.wav)

**Sound measurements and evidence**

- Loudness -8.7 dBFS, peak 0.0 dBFS
- sound runs across cuts, laid in post as one bed (background changes 5.1dB at cuts vs 5.2dB within shots)
- Voice on 20% of the duration, pitch about 183.8Hz
- Voice source: human recording (human recording 73%, TTS voice-over 20%, native dialogue from the AI video model 7%)
  - 100% of the picture is live footage: the voice is most likely location sound or a human voice-over
- tempo may also be 52.7/210.9 BPM; music on 92% of the duration (0.0–30.95s); section changes at 7.0s, 12.0s, 16.0s; 31% of cuts land on a beat (chance: about 22%)
- Music source: AI-generated music (AI-generated music 45%, well-known song 30%, stock library music 25%)
  - Music runs wall-to-wall and the voice is sung (sustained-pitch ratio 0.49): looks like a song with vocals / music video, so an AI song is likely (no VLM; music-video prior, down-weighted)
  - How to confirm: Check the music tag on the original Douyin / Xiaohongshu / TikTok post: a song title → existing track; "original sound - @creator" → uploaded by the creator (for music videos, usually an AI song)
  - How to confirm: Run it through Shazam / ACRCloud or another song-ID service: a hit means an existing song



---

## Phần B — Mẫu 04: Immersive 1 Áo Phối Nhiều Kiểu (@阿lin拯救花 — 92.03s, 29.3 vạn tim, 48.1% lưu)


### Tổng quan VIDEO.md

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



### Thông số Quay, Ánh sáng, Màu sắc & Dựng (look.md)

---
videomd: 1
part: look
tokens: 1370
---

## Camera, lighting and editing

- Framing: shot size full shot 100%; camera angle slightly low angle; subject is the in-focus region (no face; shot size is an estimate)
- Camera: fixed camera (tripod / mount / on the desk) 73%, moving camera (gimbal / handheld pan) 27%
- Lighting: soft frontal light (flat light). Key light frontal (from the camera side; both sides of the subject about equally bright), from above (ceiling light / street lamp / high source); lighting ratio about 1.3:1 (0.4 stops); hard light (sharp shadow edge); colour temperature neutral (about 5000K); background clearly blurred (shallow depth of field / portrait mode)
- Grade: natural (close to the original colours); normal saturation, normal contrast, normal blacks, overall neutral
- Editing: 20.2 cuts per minute, 2.88s average live-action shot; 3 camera set-up(s) / location(s); 15 jump cut(s) and 3 punch-in(s) within the same set-up; inserts (screenshots / screen recordings / cards / stock) take 0%; 16% of cuts land in pauses of the speech
- Format: tabletop / object shoot (face as subject 0%, objects / hands as subject 100%, handheld 27%); image readers: Immersive Step-by-Step Dressing Tutorial + Multi-Way Styling Haul (沉浸式一衣多搭口播教程)

**Shooting plan for the remake**

1. Format: tabletop / object shoot
2. Framing: mostly full shot, slightly low angle
3. Camera: fixed camera (tripod / mount / on the desk) 73%, moving camera (gimbal / handheld pan) 27%
4. Lighting: soft frontal light (flat light) — a large source from the camera side, almost no shadow on the subject: facing a window, a ring light, or a big softbox behind the camera
5. Editing: 20.2 cuts per minute, 2.88s average live-action shot; 3 camera set-up(s) / location(s); 15 jump cut(s) and 3 punch-in(s) within the same set-up; inserts (screenshots / screen recordings / cards / stock) take 0%; 16% of cuts land in pauses of the speech

Gear:
- one large soft light straight above the desk / behind the camera (or two, symmetrical at 45°)
- white desk or white cards to bounce; shadows go lighter
- Note: background clearly blurred (shallow depth of field / portrait mode)

**Per-item measurements and image readings (22)**

| Aspect | Item | Verdict | Sources |
|---|---|---|---|
| Framing | shot size | full shot | measured; agent review |
| Framing | camera angle | slightly low angle (waist-to-chest height, ~100-115cm) to elongate leg proportions | agent review |
| Framing | composition | centered vertical 9:16 framing, doorframes acting as natural frame-within-frame leading lines, ~12% headroom and ~8% footroom | agent review |
| Camera | camera support | locked tripod | measured: fixed camera (tripod / mount / on the desk); agent review |
| Camera | lens | smartphone main rear wide camera (24-26mm equivalent) | agent review |
| Camera | speed | normal 1x speed (30fps) | agent review |
| Camera | set-ups / locations | 1 locked tripod setup framing cozy bedroom/hallway rug with decorative canvas poster on left wall and wooden doors behind | agent review |
| Camera | likely gear | 24fps cinema-mode smartphone or mirrorless camera with shallow-DoF close-up focus pull when bringing garments to lens | agent review |
| Lighting | location | indoor apartment hallway / living room, daytime/evening controlled indoor light | agent review |
| Lighting | key light | frontal-top diffused indoor ceiling/softbox key light (~30-45 deg elevation) | agent review |
| Lighting | soft / hard | hard light (sharp shadow edge) | measured; agent review: soft diffused light with gentle shadow falloff on wall |
| Lighting | fill | ambient bounce off white/beige hallway walls keeping shadow detail open | agent review |
| Lighting | rim / backlight | subtle overhead ceiling fixture separation on hair | agent review |
| Lighting | catchlight | small soft dot/panel catchlight | agent review |
| Lighting | practicals | overhead pendant/recessed ceiling light | agent review |
| Lighting | colour temperature | neutral (about 5000K) | measured; agent review: warm (4000K-4300K) |
| Lighting | lighting set-up | Frontal softbox / diffused overhead key + natural white-wall bounce fill | agent review |
| Lighting | overall lighting | Warm, cozy frontal-right soft key light (~4200K) creating inviting at-home winter bedroom atmosphere | agent review |
| Grade | colour grade | natural (close to the original colours) | measured; agent review: Warm cozy cream aesthetic (居家奶油暖调) emphasizing soft down-jacket textures |
| Grade | overall grade | Warm cream domestic grade (暖调居家奶油风): soft pastel pinks, milky whites, and warm wood tones | agent review |
| Editing | editing style | 4.3s fast 7-cut result preview -> 4 structured product chapters with step-by-step dressing jump-cuts synchronized to 92%-continuous conversational voiceover (113 concise subtitle lines) | agent review |
| Format | video format | Immersive Step-by-Step Dressing Tutorial + Multi-Way Styling Haul (沉浸式一衣多搭口播教程) | measured: tabletop / object shoot; agent review |

- Note: lighting ratio, soft / hard, colour temperature and shot size are measured on the subject's pixels (the face when there is one, otherwise the in-focus region, which is an estimate); platform transcodes crush the shadows, so hardness and fill read conservative; camera angle, light source, catchlight and rim light follow the image readers. Where measurement and readers disagree, both are listed.



### Nhịp cắt & Keyframes (rhythm.md)

---
videomd: 1
part: rhythm
tokens: 1417
---

# Rhythm and key frames

30 fps. The @number after a time is the original's frame number (from 0): line cuts and key frames up by frame number, rounded seconds can be a frame off.

## Key frames per shot

- #1: 0.000s @0 first, 0.500s @15 change, 0.667s @20 change, 0.733s @22 change
- #2: 0.767s @23 first, 1.333s @40 change, 1.400s @42 change
- #3: 1.433s @43 first, 1.667s @50 change, 1.733s @52 change
- #4: 1.767s @53 first, 2.067s @62 change, 2.133s @64 change
- #5: 2.167s @65 first, 2.667s @80 change, 2.867s @86 change, 2.933s @88 change
- #6: 2.967s @89 first, 3.467s @104 change, 3.733s @112 change, 3.800s @114 change
- #7: 3.833s @115 first, 4.233s @127 change, 4.300s @129 change
- #8: 4.333s @130 first, 4.833s @145 change, 5.333s @160 change, 5.867s @176 change, 6.000s @180 change, 6.467s @194 change, 6.700s @201 change
- #9: 6.733s @202 first, 7.267s @218 change, 7.767s @233 change, 8.167s @245 change, 8.300s @249 change, 8.500s @255 change, 9.033s @271 change, 9.533s @286 change, 10.033s @301 change, 10.633s @319 change, 10.833s @325 change
- #10: 10.867s @326 first, 11.367s @341 change, 11.667s @350 change, 11.933s @358 change, 11.967s @359 change, 12.033s @361 change
- #11: 12.067s @362 first, 12.433s @373 change, 12.800s @384 change, 13.333s @400 change, 13.367s @401 change, 13.600s @408 change, 13.900s @417 change, 14.033s @421 change, 14.233s @427 change, 14.767s @443 change, 15.033s @451 change, 16.033s @481 change
- #12: 16.067s @482 first, 16.533s @496 change, 17.333s @520 change, 17.600s @528 change, 18.100s @543 change, 18.600s @558 change, 19.100s @573 change, 19.667s @590 change, 20.100s @603 change, 20.333s @610 change, 20.800s @624 change, 21.533s @646 change
- #13: 21.567s @647 first, 21.633s @649 change, 22.000s @660 change, 22.200s @666 change, 22.733s @682 change, 23.233s @697 change, 23.733s @712 change, 24.333s @730 change, 24.800s @744 change
- #14: 24.833s @745 first, 25.333s @760 change, 25.833s @775 change, 25.900s @777 change, 26.333s @790 change, 26.833s @805 change, 27.133s @814 change, 27.200s @816 change
- #15: 27.233s @817 first, 27.567s @827 change, 27.900s @837 change, 27.967s @839 change
- #16: 28.000s @840 first, 28.567s @857 change, 28.700s @861 change, 29.200s @876 change, 29.367s @881 change, 29.533s @886 change, 29.833s @895 change
- #17: 29.867s @896 first, 30.733s @922 change, 31.000s @930 change, 31.433s @943 change, 31.600s @948 change, 32.133s @964 change, 32.467s @974 change, 33.133s @994 change, 33.633s @1009 change, 34.133s @1024 change, 34.400s @1032 change, 35.100s @1053 change
- #18: 35.133s @1054 first, 36.667s @1100 change, 37.267s @1118 change, 38.100s @1143 change, 38.633s @1159 change, 39.133s @1174 change, 39.567s @1187 change, 40.000s @1200 change, 41.033s @1231 change, 41.533s @1246 change, 42.200s @1266 change, 42.867s @1286 change
- #19: 42.900s @1287 first, 43.400s @1302 change, 43.900s @1317 change, 44.400s @1332 change, 44.533s @1336 change, 44.900s @1347 change, 45.067s @1352 change, 45.267s @1358 change, 45.800s @1374 change, 46.333s @1390 change, 46.633s @1399 change, 46.733s @1402 change
- #20: 46.767s @1403 first, 47.267s @1418 change, 47.867s @1436 change, 48.600s @1458 change, 48.633s @1459 change, 48.667s @1460 change
- #21: 48.700s @1461 first, 48.733s @1462 change, 49.267s @1478 change, 49.767s @1493 change, 49.933s @1498 change, 50.267s @1508 change, 50.767s @1523 change, 51.267s @1538 change, 51.500s @1545 change, 51.567s @1547 change
- #22: 51.600s @1548 first, 52.400s @1572 change, 52.833s @1585 change, 53.300s @1599 change, 53.833s @1615 change, 54.167s @1625 change, 54.867s @1646 change, 55.500s @1665 change, 56.133s @1684 change, 56.400s @1692 change, 56.900s @1707 change, 57.467s @1724 change
- #23: 57.500s @1725 first, 57.967s @1739 change, 58.600s @1758 change, 59.000s @1770 change, 59.633s @1789 change, 59.967s @1799 change, 60.133s @1804 change, 60.367s @1811 change, 61.033s @1831 change, 61.500s @1845 change, 61.900s @1857 change, 62.200s @1866 change
- #24: 62.233s @1867 first, 62.733s @1882 change, 63.300s @1899 change, 63.433s @1903 change, 63.967s @1919 change, 64.300s @1929 change, 64.833s @1945 change
- #25: 64.867s @1946 first, 65.367s @1961 change, 65.867s @1976 change, 66.033s @1981 change, 66.200s @1986 change, 66.333s @1990 change, 66.533s @1996 change
- #26: 66.567s @1997 first, 66.600s @1998 change, 67.133s @2014 change, 67.633s @2029 change, 68.133s @2044 change, 68.667s @2060 change, 68.733s @2062 change
- #27: 68.767s @2063 first, 69.300s @2079 change, 69.533s @2086 change, 69.600s @2088 change
- #28: 69.633s @2089 first, 69.667s @2090 change, 69.700s @2091 change, 69.833s @2095 change, 70.133s @2104 change, 70.367s @2111 change, 70.900s @2127 change, 71.400s @2142 change, 71.967s @2159 change, 72.133s @2164 change, 72.733s @2182 change, 73.067s @2192 change
- #29: 73.100s @2193 first, 73.600s @2208 change, 74.100s @2223 change, 74.533s @2236 change, 74.633s @2239 change
- #30: 74.667s @2240 first, 75.800s @2274 change, 76.767s @2303 change, 77.767s @2333 change, 78.533s @2356 change, 79.600s @2388 change, 80.867s @2426 change, 81.433s @2443 change, 82.233s @2467 change, 83.367s @2501 change, 84.100s @2523 change, 84.933s @2548 change
- #31: 84.967s @2549 first, 85.500s @2565 change, 86.000s @2580 change, 86.500s @2595 change, 87.000s @2610 change, 87.500s @2625 change, 87.667s @2630 change, 88.033s @2641 change, 88.567s @2657 change, 88.733s @2662 change, 89.333s @2680 change
- #32: 89.367s @2681 first, 89.900s @2697 change, 90.533s @2716 change, 90.700s @2721 change, 90.767s @2723 change, 91.467s @2744 change, 91.867s @2756 change, 92.000s @2760 change



### Lớp chữ & Packaging (packaging.md)

---
videomd: 1
part: packaging
tokens: 4376
---

## Packaging layer (subtitles / styled text / stickers / sound-effect hits)

- 113 subtitle lines (bottom/middle/top, up to 4 rows): white text, black outline, line height 3.0%; entrance: hard in×91, fade in×2, type-on×2; keywords change colour as they are spoken
- styled text ×1 (tilted, blue fill): "Fuo"
- text label ×156 (1 of them follow an object): "都是不露腿的，暖暖过冬 （一", "Everythingthat", "Havea", "nice", "Everythingthat", "accept the oth" …
- Placed by spoken line ×1 (with new wording they follow the line, not the old second): styled text "Fuo" → 1.8s into "我内搭穿的浅灰色毛衣加白裤子"
- 2 persistent layers (unchanged across cuts: lay each on once for its span, not per shot): text label "都是不露腿的，暖暖过冬 （一" 0.0–4.4s, text label "direction or a" 20.5–85.6s (2 spans)

**text timeline (120 rows)**

| Time | Kind | Text | Style | In / out | SFX |
|---|---|---|---|---|---|
| 0.00–4.40s | subtitle | pov：一个人在家研究羽绒服穿搭 | white text, line height 4.1% (about 78px) | hard out | — |
| 0.00–4.40s | text label | 都是不露腿的，暖暖过冬 ⏎ （一衣多搭版） | black text, line height 3.0% (about 58px) | hard out | — |
| 0.00–0.40s | text label | Everythingthat ⏎ directi | grey text, keywords highlighted in grey, line height 0.9% (about 17px) | — | — |
| 0.40–0.80s | text label | Havea | grey text, keywords highlighted in grey, line height 1.1% (about 21px) | hard in / hard out | — |
| 0.40–0.80s | text label | nice | grey text, bold, line height 0.9% (about 17px) | — | — |
| 0.80–1.20s | text label | Everythingthat wedolsast | grey text, line height 1.8% (about 35px) | hard in / hard out | — |
| 1.50–1.70s | text label | accept the otheralter | grey text, line height 1.4% (about 27px) | hard in / hard out | — |
| 2.00–2.60s | text label | or backward.The actio | grey text, keywords highlighted in grey, line height 1.4% (about 27px) | hard out | — |
| 2.50–2.60s | text label | Everything that we doisa) ⏎ somethingisi | grey text, keywords highlighted in grey, line height 1.3% (about 25px) | hard in / hard out | — |
| 2.50–2.60s | text label | ofthe | grey text, keywords highlighted in grey, line height 0.9% (about 17px) | hard in / hard out | — |
| 3.00–4.10s | text label | Havea | grey text, keywords highlighted in grey, line height 1.3% (about 25px) | type-on / shrink out (bounces / changes colour midway) | — |
| 3.00–3.90s | text label | directionor | grey text, bold, line height 0.7% (about 14px) | hard in | — |
| 3.00–3.20s | text label | lon of the negative pole | grey text, line height 1.0% (about 20px) | hard in / fade out | — |
| 3.90–4.30s | text label | direc | grey text, line height 0.8% (about 15px) | hard in / hard out | — |
| 3.90–4.30s | text label | somethingisin itselfa deedlset | grey text, keywords highlighted in grey, line height 1.2% (about 24px) | hard out | — |
| 3.90–4.30s | text label | accept theotheralterbatie | grey text, line height 1.7% (about 33px) | hard in / hard out | — |
| 4.40–5.80s | subtitle | 今天是羽绒服的搭配思路 | white text, black outline, line height 3.0% (about 57px) | hard in / hard out | — |
| 4.40–10.90s | subtitle | 简若（货号1916） | white text, line height 2.7% (about 51px) | hard in / hard out | — |
| 4.50–8.60s | subtitle | 第一件 | black text, orange outline, line height 4.1% (about 78px) | hard in | — |
| 5.00–8.10s | text label | 71 | black text, orange box, bold, line height 1.2% (about 24px) | hard in | — |
| 5.30–6.00s | text label | direci | grey text, bold, line height 0.5% (about 11px) | hard in / fade out | — |
| 5.80–6.80s | subtitle | 先来一件粉色的 | white text, black outline, line height 3.3% (about 63px) | hard in / hard out | — |
| 6.80–8.90s | subtitle | 我首先想到就是衬衫马甲叠穿 | white text, black outline, line height 3.0% (about 57px) | hard in / hard out | — |
| 7.00–9.10s | text label | Have ⏎ Everythingthat | grey text, keywords highlighted in grey, bold, line height 1.0% (about 20px) | hard in / slide out | — |
| 7.00–8.10s | subtitle | somethingisinitselfadeedsetssfwar | grey text, keywords highlighted in grey, line height 1.9% (about 37px) | fade in / hard out | — |
| 8.00–8.20s | text label | or backward.Theactionofthenegativepo | grey text, keywords highlighted in grey, line height 1.6% (about 30px) | hard in / hard out | — |
| 8.50–8.60s | text label | somethingisinitselfdeed | grey text, line height 1.6% (about 31px) | hard in / hard out | — |
| 8.50–8.60s | text label | fonof tis | grey text, grey outline, line height 1.1% (about 21px) | hard in / hard out | — |
| 8.50–8.60s | text label | or backward.Theacti | grey text, keywords highlighted in grey, line height 1.3% (about 26px) | hard in / hard out | — |
| 8.90–9.90s | subtitle | 真的很有层次感 | white text, black outline, line height 3.0% (about 59px) | hard in / hard out | — |
| 9.00–9.10s | text label | direction or anoth | grey text, line height 0.9% (about 18px) | hard in / hard out | — |
| 9.90–10.90s | subtitle | 而且非常韩系 | white text, black outline, line height 3.0% (about 59px) | hard in / hard out | — |
| 10.00–11.10s | text label | Havea | grey text, line height 1.0% (about 20px) | type-on / shrink out | — |
| 10.00–10.10s | subtitle | Everything thatwe doisa. | grey text, keywords highlighted in grey, line height 1.5% (about 28px) | hard in / hard out | — |
| 10.00–10.10s | text label | direction or ⏎ somethingis" | grey text, line height 1.0% (about 20px) | hard in / hard out | — |
| 10.50–10.60s | text label | nice | grey text, line height 1.0% (about 20px) | hard in / hard out | — |
| 10.90–12.10s | subtitle | 这粉色浅浅淡淡的 | white text, black outline, line height 3.3% (about 63px) | hard in / hard out | — |
| 10.90–12.10s | text label | accept the ot | grey text, line height 1.2% (about 22px) | hard in / hard out | — |
| 11.50–12.10s | text label | Everythingthatw | grey text, line height 1.2% (about 22px) | hard in / hard out | — |
| 11.50–12.10s | text label | n or another. E | grey text, bold, line height 0.7% (about 13px) | hard in / hard out | — |
| 11.50–13.60s | text label | or backward. The act | grey text, line height 1.4% (about 27px) | type-on (bounces / changes colour midway) | — |
| 12.10–12.90s | subtitle | 真的好温柔啊 | white text, black outline, line height 3.4% (about 65px) | hard in / hard out | — |
| 12.50–12.60s | subtitle | Have | grey text, line height 1.5% (about 28px) | — | — |
| 12.90–14.00s | subtitle | 然后我把扣子扣上 | white text, black outline, line height 3.3% (about 63px) | hard in / hard out | — |
| 13.00–13.10s | text label | Havea ⏎ Everythingthatwedoisaste ⏎ orbac | grey text, keywords highlighted in grey, line height 1.5% (about 28px) | hard in / hard out | — |
| 13.00–13.10s | text label | nice | grey text, line height 1.0% (about 20px) | hard in / hard out | — |
| 13.50–13.60s | subtitle | Everythingthatwedoisastepin ⏎ somethingi | grey text, line height 1.7% (about 32px) | hard in / hard out | — |
| 14.00–14.30s | text label | direction or ano | grey text, keywords highlighted in grey, line height 1.0% (about 20px) | — | — |
| 14.00–16.10s | subtitle | 以及围上围巾的效果也给大家展示一下 | white text, black outline, line height 2.8% (about 54px) | hard in / hard out | — |
| 14.50–16.10s | text label | nice | grey text, line height 0.8% (about 15px) | — | — |
| 15.00–16.10s | subtitle | ot backward.Theactionof theneg | grey text, line height 1.9% (about 37px) | hard in / hard out | — |
| 16.10–16.60s | subtitle | 另一套的话 | white text, black outline, line height 3.4% (about 66px) | hard in / hard out | — |
| 16.60–17.60s | subtitle | 我想搭的休闲一点 | white text, black outline, line height 3.2% (about 61px) | hard in / hard out | — |
| 17.00–17.10s | text label | Have | grey text, line height 1.1% (about 21px) | — | — |
| 17.00–17.30s | text label | orbackward.Theactionfthe | grey text, line height 1.6% (about 30px) | hard in / hard out | — |
| 17.50–17.60s | text label | orbackwadTfh | grey text, keywords highlighted in grey, line height 1.8% (about 35px) | hard in / hard out | — |
| 17.60–19.40s | subtitle | 就穿上了白和灰色卫裤 | white text, black outline, line height 2.9% (about 55px) | hard in / hard out | — |
| 18.50–18.60s | text label | direction | grey text, line height 1.0% (about 20px) | hard in | — |
| 18.50–18.60s | text label | somthingiitfdeedtssfa ⏎ accept the other | grey text, line height 1.7% (about 33px) | hard in / hard out | — |
| 18.50–18.80s | text label | orbackwardhacinfthegavle | grey text, keywords highlighted in grey, line height 1.8% (about 35px) | hard in / hard out | — |
| 19.00–19.10s | text label | ce | grey text, line height 0.5% (about 11px) | hard out | — |
| 19.00–19.10s | text label | directie | grey text, line height 1.0% (about 20px) | hard in / hard out | — |
| 19.00–19.50s | text label | smehisfdd | grey text, line height 1.9% (about 37px) | hard in / hard out | — |
| 19.00–19.60s | text label | orbackwadTi | grey text, keywords highlighted in grey, line height 1.8% (about 34px) | hard in | — |
| 19.40–20.30s | subtitle | 套上羽绒服后 | white text, black outline, line height 3.0% (about 57px) | hard out | — |
| 19.50–19.60s | text label | somethigsfdeedsf ⏎ accept the otheralter | grey text, line height 1.8% (about 35px) | hard in / hard out | — |
| 20.00–22.60s | subtitle | Haveanicemeal | grey text, line height 1.4% (about 27px) | hard in / slide out (bounces / changes colour midway) | — |
| 20.00–21.60s | text label | somethigisifdeedsessf | grey text, keywords highlighted in grey, line height 2.0% (about 39px) | fade in / hard out | — |
| 20.00–20.10s | subtitle | rckd | grey text, line height 1.9% (about 37px) | hard in / hard out | — |
| 20.30–21.80s | subtitle | 可以把下摆的抽绳拉一拉 | white text, black outline, line height 3.0% (about 59px) | hard in | — |
| 20.50–23.60s | text label | direction or anot | grey text, line height 0.8% (about 15px) | type-on | — |
| 20.50–21.60s | subtitle | orbackwardThactionftheegative | grey text, keywords highlighted in grey, line height 1.6% (about 31px) | hard out | — |
| 21.80–22.40s | subtitle | 戴上帽子 | white text, black outline, line height 3.4% (about 65px) | — | — |
| 22.40–22.80s | subtitle | 围上围巾 | white text, black outline, line height 3.1% (about 60px) | hard in / hard out | — |
| 22.50–23.80s | subtitle | accept the ot | grey text, bold, line height 1.5% (about 28px) | hard out | — |
| 22.80–23.60s | subtitle | 真的舒舒服服 | white text, black outline, line height 3.4% (about 65px) | hard in / hard out | — |
| 23.50–23.60s | text label | Have | grey text, line height 1.0% (about 20px) | hard in / hard out | — |
| 23.50–23.90s | subtitle | somethingisinis | grey text, keywords highlighted in grey, line height 1.5% (about 28px) | hard in | — |
| 23.60–24.90s | subtitle | 一套上就能出门了 | white text, black outline, line height 2.9% (about 55px) | hard in / hard out | — |
| 24.90–31.10s | subtitle · follows an object | 第二件 | black text, orange outline, line height 3.9% (about 75px) | hard in | — |
| 24.90–31.40s | subtitle | 简若（1988升级版泡芙） | white text, keywords highlighted in orange, line height 2.0% (about 39px) | hard in / hard out | — |
| 24.90–26.00s | subtitle | 那刚刚这套其实搭 | white text, black outline, line height 3.0% (about 59px) | hard in / hard out | — |
| 25.00–26.60s | subtitle | somethingisinitselfa deed | grey text, keywords highlighted in grey, line height 1.8% (about 35px) | hard in | — |
| 26.00–27.20s | subtitle | 黑色的羽绒服也可以哦～ | white text, black outline, line height 2.8% (about 54px) | hard in / hard out | — |
| 27.00–27.30s | text label | Havea | grey text, bold, line height 1.0% (about 20px) | hard out | — |
| 27.00–28.10s | subtitle | somethingisinitselfadeed,1d | grey text, line height 1.8% (about 35px) | type-on | — |
| 27.30–28.10s | subtitle | 把配饰换个色系就行 | white text, black outline, line height 3.2% (about 61px) | hard in | — |
| 28.40–29.90s | subtitle | 真的是很万能的内搭呢 | white text, black outline, line height 2.9% (about 55px) | hard in / hard out | — |
| 29.00–29.10s | subtitle | Havea ⏎ Everythingthatwedoisaste ⏎ somet | grey text, line height 1.6% (about 30px) | hard in / hard out | — |
| 29.00–29.60s | subtitle | directionoranother.Eventhef | grey text, line height 1.6% (about 31px) | hard in / hard out | — |
| 29.50–31.10s | text label | Everything that we dois | grey text, keywords highlighted in grey, line height 1.1% (about 21px) | fade out (bounces / changes colour midway) | — |
| 29.90–30.80s | subtitle | somethingisinitselfa deed ⏎ accept the o | grey text, keywords highlighted in grey, line height 1.6% (about 30px) | hard in / hard out | — |
| 29.90–31.10s | subtitle | 那如果想要成熟一点 | white text, black outline, line height 3.0% (about 59px) | hard in / hard out | — |
| 30.00–30.60s | text label | Have | grey text, keywords highlighted in grey, line height 0.9% (about 17px) | — | — |
| 30.00–30.40s | text label | direction or ane | grey text, line height 1.0% (about 20px) | — | — |
| 30.80–31.60s | text label | or backward.The actior ⏎ accept the othe | grey text, line height 1.3% (about 25px) | hard in | — |
| 31.00–31.60s | text label | somethingisinitselfadeee | grey text, line height 1.7% (about 33px) | hard in / hard out | — |
| 31.10–32.30s | subtitle | 就可以搭一条微喇裤 | white text, black outline, line height 3.0% (about 59px) | hard in / hard out | — |
| 32.00–32.10s | text label | accept the otheralter | grey text, line height 1.4% (about 27px) | hard in / hard out | — |
| 32.30–33.70s | subtitle | 配饰的话都用黑灰色系 | white text, black outline, line height 2.9% (about 55px) | hard in | — |
| 33.00–36.10s | text label | Everything that wedoisa | grey text, keywords highlighted in grey, line height 1.3% (about 25px) | hard in / slide out (bounces / changes colour midway) | — |
| 33.70–35.20s | subtitle | 很有高智感的一身 | white text, black outline, line height 3.0% (about 59px) | hard in / hard out | — |
| 34.50–36.10s | text label | ice | grey text, keywords highlighted in grey, line height 0.9% (about 17px) | type-on / hard out | — |
| 34.50–35.20s | text label | Everything that wedoisa ⏎ somethingisini | grey text, keywords highlighted in grey, line height 1.5% (about 28px) | fade in / hard out | — |
| 35.20–36.00s | subtitle | 嘿嘿没想到吧 | white text, black outline, line height 3.4% (about 66px) | hard in / hard out | — |
| 35.50–36.10s | text label · follows an object | her.Ev ⏎ esforwa | grey text, grey outline, line height 0.8% (about 16px) | hard in | — |
| 35.50–36.60s | text label | orbackward.Theaction | grey text, line height 1.3% (about 26px) | fade in / fade out | — |
| 35.50–35.60s | text label | ineisto | grey text, line height 1.0% (about 20px) | hard in / hard out | — |
| 36.00–36.20s | text label | gative po | black text, grey outline, line height 0.9% (about 17px) | hard in / hard out | — |
| 36.00–37.20s | subtitle | 我还要再搭一套呢 | white text, black outline, line height 3.0% (about 59px) | hard in / hard out | — |
| 37.00–37.10s | subtitle | ther.Eventhe failure todo ⏎ or backwardT | grey text, keywords highlighted in grey, line height 1.6% (about 31px) | hard in | — |
| 37.20–38.40s | subtitle | 这次穿上了裤袜 | white text, black outline, line height 3.4% (about 66px) | hard in | — |
| 37.50–38.20s | subtitle | ther.Even the failure todo | grey text, keywords highlighted in grey, line height 1.5% (about 28px) | hard out | — |
| 38.40–39.50s | subtitle | 搭一条格纹裙 | white text, black outline, line height 3.3% (about 64px) | — | — |
| 38.50–39.40s | text label | her.Event | grey text, keywords highlighted in grey, line height 0.9% (about 17px) | type-on / hard out | — |
| 39.50–40.60s | text label | nice | grey text, line height 0.9% (about 18px) | shrink out | — |
| 39.50–41.00s | subtitle | 登上我暖暖的雪地靴 | white text, black outline, line height 3.3% (about 63px) | hard in | — |
| 39.90–40.10s | text label | omethingisinitselfadee | grey text, line height 1.2% (about 22px) | fade in / hard out | — |
| 40.00–41.10s | text label | Havea ⏎ Everythingthatwedo ⏎ or backward | grey text, line height 1.6% (about 30px) | pop / fade out | — |
| 40.50–40.70s | text label | her.Even | grey text, keywords highlighted in grey, line height 0.8% (about 15px) | hard in / hard out | — |

| Time | Layer | Spoken line |
|---|---|---|
| 68.50s | styled text "Fuo" | 1.8s into "我内搭穿的浅灰色毛衣加白裤子" |

- Remake: import `packaging/subtitles.srt` into your editor and replace the words; styled version in `packaging/overlays.ass`



### Âm thanh & Nhịp BPM (sound.md)

---
videomd: 1
part: sound
tokens: 181
---

## Sound

**Voice**

- female-leaning
- Source: human recording
- Remake: record it yourself: phone or lavalier mic close to the mouth, in a quiet room; rewrite the lines from the script table

**Listen to the tracks**

- voice: [stems/vocals.wav](stems/vocals.wav)

**Sound measurements and evidence**

- Loudness -11.0 dBFS, peak 0.0 dBFS
- sound runs across cuts, laid in post as one bed (background changes 6.6dB at cuts vs 5.9dB within shots)
- Voice on 92% of the duration, pitch about 294.0Hz
- Voice source: human recording (human recording 73%, TTS voice-over 20%, native dialogue from the AI video model 7%)
  - 100% of the picture is live footage: the voice is most likely location sound or a human voice-over



### Bản Gỡ Băng Phụ Đề & Lời Thoại Gốc (OCR Subtitles Timeline)

```text
1
00:00:00,000 --> 00:00:04,400
pov：一个人在家研究羽绒服穿搭

2
00:00:04,400 --> 00:00:05,800
今天是羽绒服的搭配思路

3
00:00:04,400 --> 00:00:10,900
简若（货号1916）

4
00:00:04,500 --> 00:00:08,600
第一件

5
00:00:05,800 --> 00:00:06,800
先来一件粉色的

6
00:00:06,800 --> 00:00:08,900
我首先想到就是衬衫马甲叠穿

7
00:00:07,000 --> 00:00:08,100
somethingisinitselfadeedsetssfwar

8
00:00:08,900 --> 00:00:09,900
真的很有层次感

9
00:00:09,900 --> 00:00:10,900
而且非常韩系

10
00:00:10,000 --> 00:00:10,100
Everything thatwe doisa.

11
00:00:10,900 --> 00:00:12,100
这粉色浅浅淡淡的

12
00:00:12,100 --> 00:00:12,900
真的好温柔啊

13
00:00:12,500 --> 00:00:12,600
Have

14
00:00:12,900 --> 00:00:14,000
然后我把扣子扣上

15
00:00:13,500 --> 00:00:13,600
Everythingthatwedoisastepin
somethingiitldeedss

16
00:00:14,000 --> 00:00:16,100
以及围上围巾的效果也给大家展示一下

17
00:00:15,000 --> 00:00:16,100
ot backward.Theactionof theneg

18
00:00:16,100 --> 00:00:16,600
另一套的话

19
00:00:16,600 --> 00:00:17,600
我想搭的休闲一点

20
00:00:17,600 --> 00:00:19,400
就穿上了白和灰色卫裤

21
00:00:19,400 --> 00:00:20,300
套上羽绒服后

22
00:00:20,000 --> 00:00:22,600
Haveanicemeal

23
00:00:20,000 --> 00:00:20,100
rckd

24
00:00:20,300 --> 00:00:21,800
可以把下摆的抽绳拉一拉

25
00:00:20,500 --> 00:00:21,600
orbackwardThactionftheegative

26
00:00:21,800 --> 00:00:22,400
戴上帽子

27
00:00:22,400 --> 00:00:22,800
围上围巾

28
00:00:22,500 --> 00:00:23,800
accept the ot

29
00:00:22,800 --> 00:00:23,600
真的舒舒服服

30
00:00:23,500 --> 00:00:23,900
somethingisinis

31
00:00:23,600 --> 00:00:24,900
一套上就能出门了

32
00:00:24,900 --> 00:00:31,100
第二件

33
00:00:24,900 --> 00:00:31,400
简若（1988升级版泡芙）

34
00:00:24,900 --> 00:00:26,000
那刚刚这套其实搭

35
00:00:25,000 --> 00:00:26,600
somethingisinitselfa deed

36
00:00:26,000 --> 00:00:27,200
黑色的羽绒服也可以哦～

37
00:00:27,000 --> 00:00:28,100
somethingisinitselfadeed,1d

38
00:00:27,300 --> 00:00:28,100
把配饰换个色系就行

39
00:00:28,400 --> 00:00:29,900
真的是很万能的内搭呢

40
00:00:29,000 --> 00:00:29,100
Havea
Everythingthatwedoisaste
somethingiitldee
accept the otheralterat

41
00:00:29,000 --> 00:00:29,600
directionoranother.Eventhef

42
00:00:29,900 --> 00:00:30,800
somethingisinitselfa deed
accept the other alternative.

43
00:00:29,900 --> 00:00:31,100
那如果想要成熟一点

44
00:00:31,100 --> 00:00:32,300
就可以搭一条微喇裤

45
00:00:32,300 --> 00:00:33,700
配饰的话都用黑灰色系

46
00:00:33,700 --> 00:00:35,200
很有高智感的一身

47
00:00:35,200 --> 00:00:36,000
嘿嘿没想到吧

48
00:00:36,000 --> 00:00:37,200
我还要再搭一套呢

49
00:00:37,000 --> 00:00:37,100
ther.Eventhe failure todo
or backwardTheactinofthenegativepole

50
00:00:37,200 --> 00:00:38,400
这次穿上了裤袜

51
00:00:37,500 --> 00:00:38,200
ther.Even the failure todo

52
00:00:38,400 --> 00:00:39,500
搭一条格纹裙

53
00:00:39,500 --> 00:00:41,000
登上我暖暖的雪地靴

54
00:00:41,000 --> 00:00:42,900
这样穿羽绒服真的是一点都不会冷了

55
00:00:43,000 --> 00:00:44,600
翻到了一条毛毛球围巾

56
00:00:44,600 --> 00:00:46,800
围上后一整身都变得可爱灵动起来

57
00:00:45,000 --> 00:00:46,600
Havea
Everythingthat wed
Hethingisinitselfadeed.lt

58
00:00:46,800 --> 00:00:52,800
简若（货号1987）

59
00:00:46,800 --> 00:00:48,700
接下来我们来搭自色长款羽绒服

60
00:00:47,000 --> 00:00:49,100
第三件

61
00:00:48,700 --> 00:00:49,800
先来一件杏色打底

62
00:00:49,500 --> 00:00:51,600
第三件

63
00:00:49,800 --> 00:00:50,800
然后卡其裤子

64
00:00:50,800 --> 00:00:52,600
套上羽绒服后一身都是奶茶色系

65
00:00:52,800 --> 00:00:54,800
那其他配饰也延续这种色系就行

66
00:00:52,800 --> 00:00:54,100
accept the otheraltert

67
00:00:53,500 --> 00:00:53,600
Have

68
00:00:54,800 --> 00:00:56,100
我觉得这样就是很简单

69
00:00:54,900 --> 00:00:55,100
orbackward.Theactionofthen

70
00:00:56,500 --> 00:00:56,600
or backward.The ac

71
00:00:56,500 --> 00:00:57,600
基础又有美女感的穿搭

72
00:00:57,500 --> 00:00:58,100
Everythingthatwe doisastepin
somethingisinitseladeedt

73
00:00:57,600 --> 00:00:58,500
那裤子穿腻了

74
00:00:58,000 --> 00:00:58,100
orbackward.Theactionof

75
00:00:58,500 --> 00:00:58,600
Everythingthatwedolsastep
somethinginitelfadeed
accept the otheralternative.

76
00:00:58,500 --> 00:00:59,700
我们也可以试试针织裙

77
00:00:59,000 --> 00:00:59,600
orbackward.Theactionof he

78
00:00:59,900 --> 00:01:00,200
太素的话

79
00:01:00,200 --> 00:01:01,200
我们可以来点项链

80
00:01:01,000 --> 00:01:02,100
accept the otheralternative.

81
00:01:01,200 --> 00:01:02,200
珍珠耳环装饰

82
00:01:02,200 --> 00:01:04,100
完全是成熟女人的羽绒服穿搭

83
00:01:02,500 --> 00:01:04,100
Havea
Everythingthatwedoisast
somethingisinitselfa deed.1

84
00:01:04,100 --> 00:01:04,900
很显贵气呢

85
00:01:04,900 --> 00:01:09,700
第4件

86
00:01:04,900 --> 00:01:10,500
简若（1988升级版）

87
00:01:04,900 --> 00:01:06,600
最后我们来搭一件蓝色羽绒服

88
00:01:06,700 --> 00:01:08,800
我内搭穿的浅灰色毛衣加白裤子

89
00:01:08,000 --> 00:01:10,600
Havea

90
00:01:08,500 --> 00:01:08,600
as

91
00:01:08,800 --> 00:01:10,600
整身也是走的低饱和色系

92
00:01:10,600 --> 00:01:11,200
就很和谐

93
00:01:11,200 --> 00:01:12,200
咱们普通人这么穿

94
00:01:12,200 --> 00:01:13,200
保暖又好看

95
00:01:13,200 --> 00:01:14,700
第二套的话依旧白色打底

96
00:01:14,700 --> 00:01:16,000
rbackwardhactinftheatil

97
00:01:14,700 --> 00:01:16,200
然后穿上浅灰色裤袜

98
00:01:15,000 --> 00:01:15,600
Have

99
00:01:16,200 --> 00:01:18,400
裙子和袜套我们都用白色呼应一下

100
00:01:17,000 --> 00:01:17,200
orbackwardhactinfthegatv

101
00:01:18,400 --> 00:01:19,600
然后蹬一双雪地靴

102
00:01:19,600 --> 00:01:21,700
把袜套调整成自己喜欢的长度

103
00:01:20,500 --> 00:01:24,600
somethingisinitselfadeed.t

104
00:01:21,700 --> 00:01:23,300
最近还挺流行这种一长一短的

105
00:01:23,300 --> 00:01:25,000
感觉视觉会更显腿细一点

106
00:01:25,000 --> 00:01:27,000
本来想戴这一顶毛毛球帽子的

107
00:01:27,000 --> 00:01:28,100
orbackwardTheactifthe

108
00:01:27,000 --> 00:01:28,700
但是围巾有毛球太重复了

109
00:01:28,700 --> 00:01:29,900
所以就换了一顶白帽子

110
00:01:29,900 --> 00:01:30,800
这么穿也好看

111
00:01:30,500 --> 00:01:31,100
orbackward.Thactinfth

112
00:01:30,800 --> 00:01:32,033
卡哇伊呢

113
00:01:31,500 --> 00:01:31,600
accept the otheralter

```
