---
name: reels_video_editing
description: Edit Instagram Reels for Marcelo Maestro with ffmpeg — vertical 9:16, hook in first 2 seconds, burned-in captions, cinematic grade, authority signature, cover frame. Talking-head teaching, exercise correction, student cases.
---

# Reels Video Editing — Marcelo Maestro

Use when editing, cutting, captioning or preparing Reels/short video for @marceloomaestro. Tools available locally: ffmpeg 9.x, PIL, bundled fonts in ../cinematic_carousel_design/assets/fonts/ (Bebas Neue, Oswald, Montserrat). Transcribe speech with the transcribe_recordings skill before captioning.

## Format targets
- 1080×1920 (9:16), 30fps, H.264, CRF 18, yuv420p, AAC audio loudness-normalized (~-14 LUFS).
- Safe zones: keep captions and faces clear of top 250px and bottom 420px (Instagram UI).
- Cover: export a 1080×1920 JPEG frame with poster headline (Bebas Neue, gold accent) — never a random frame.

## Structure that works in his niche
1. Hook in first 2 seconds: problem or thesis on screen + spoken. Authority signature early ("36 anos ensinando…") without a long intro.
2. Alternate talking head with execution B-roll/correction. Only talking tires; only executing does not teach.
3. One idea per reel, 30–60s for correction/teaching. Cut silences and filler; jump cuts on breath.
4. End with one CTA only ("comenta MAESTRO") and a question that invites the 35–60 audience to tell their story.
5. Series with names: "O Maestro corrige", artrose/longevidade, case do aluno, bastidor Paulo Bedeu.

## Captions
- Burned-in, word-group captions (3–5 words), Montserrat/Oswald bold, warm white with dark outline or soft shadow, keyword highlighted in gold (#E3C565).
- Sync from transcription timestamps; check sync visually on sampled frames before delivery.
- Portuguese captions exactly as spoken; fix names/terms (Paulo Bedeu, artrose, fisiculturismo).

## Grade and audio
- Cinematic but natural: slight contrast, deepened shadows, mild desaturation, warm highlights. Preserve face/skin; no beauty filters.
- Clean audio: high-pass rumble, loudnorm, keep voice front. Music only when licensed/available in-app; never bake unlicensed tracks.

## ffmpeg recipes
- Vertical crop/reframe: `ffmpeg -i in.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac out.mp4`
- Burn subtitles: `-vf "subtitles=captions.ass"` with an ASS style using Montserrat, outline and gold highlight tags.
- Loudness: `-af loudnorm=I=-14:TP=-1.5:LRA=11`
- Cover frame: `ffmpeg -ss <t> -i out.mp4 -frames:v 1 cover.jpg`, then compose headline with PIL per cinematic_carousel_design.

## Workflow
1. Get raw video + goal (teach, correct, case, bastidor). If no video, write the script/shot list for Marcelo to record.
2. Transcribe, mark hook/cuts, edit, caption, grade, cover.
3. Sample frames and read them back; verify captions, safe zones, face preservation.
4. Show Marcelo the finished reel + cover + caption text for approval before publishing/scheduling. Publish only on explicit approval.
