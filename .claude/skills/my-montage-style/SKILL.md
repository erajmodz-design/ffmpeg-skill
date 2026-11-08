---
name: my-montage-style
description: The user's personal video-editing taste. Use whenever the user asks to edit, montage, cut or "смонтировать" a video, reel, short or ad, or to make motion graphics for one, unless they name a different style for that job. Inspired by two reference reels; take the mechanics, never copy their assets.
---

# Мой стиль монтажа

Main reference: motion-design reel "как сделать анимацию текста" (21.5 s). Secondary: anime-news
digest (81 s) for news-format videos. **Inspired, not copied:** never reuse their footage, names,
logos, product UI (e.g. "naspro"), fonts' exact pairing or colour hexes; rebuild the mechanics with
our own assets.

## Measured numbers (main reference)
- 21.5 s, **60 fps**, delivered 1080x1920 with the 16:9 picture centred (black bars). For our
  edits default to **full-frame 9:16**; use the 16:9-in-9:16 layout only when the source is 16:9.
- A new visual idea every **~0.9 s** (hard cuts every 1.5-3 s, morphs in between). Never hold a
  static frame longer than ~1.5 s.
- Loudness **-14 LUFS**; voice first, music bed low.
- Russian voice-over, direct address ("ты"), hook in the first second ("Салам!"), plan in the first
  7 s, CTA at the end.

## Visual language
1. **Kinetic typography synced to speech.** The key word appears on screen the moment it is spoken
   (typing cursor, letter-by-letter, or a snap-in). One or two words at a time, never sentences.
   Use Whisper word timings for the sync.
2. **Clean minimal canvas**: off-white / warm-grey backgrounds alternating with near-black
   (#1c1c20-ish) scenes; one accent colour per video (pick per project), soft drop shadows.
3. **Typeface**: modern grotesque, lowercase, tight tracking, heavy weight for key words
   (Manrope/Inter-class with Cyrillic). Big, centred.
4. **Depth**: phones, cards and UI panels in 3D tilt with perspective, floating card collages,
   soft shadows. Objects rotate in, not just slide.
5. **Fast, eased camera moves with motion blur** (whip pans, push-ins). Ease-out on entries.
6. **Signature transitions** (use 1-2 per video, vary them): tunnel zoom through nested frames,
   pixel/voxel dissolve, morph of one object into the next, match-cut on a word.
7. **UI demos**: chat inputs being typed into, buttons pressed by a cursor, sliders moving — show,
   don't tell.
8. Faces of third parties blurred.
9. **End card**: name + where to watch more (channel), 2 s, dark background.

## How to build it here
- Motion graphics and kinetic text: **Remotion** (data-driven, React) or **HyperFrames** (HTML+GSAP).
  Render 60 fps for this style.
- Word timings: `whisper-cli` / `caption.py --transcribe` (word-level JSON).
- Cuts, joins, loudness, platform export and checks: **ffmpeg-skill** scripts
  (`render.py --template reels|shorts`, `check.py`, `look.py`).
- Voice clean-up when the user records on a phone: denoise -> EQ -> compressor -> de-ess -> -14 LUFS.
- Always finish with `check.py` for the platform and a `look.py` contact sheet, and show it.

## Before starting an edit, ask only what is missing
Platform (Reels / Shorts / VK), length, the voice-over or script, the accent colour if the user
has a preference (otherwise choose one and say so), and the user's channel name for the end card.

## Working with the owner ("Думай" rule)
When a request is beyond what the tools here can do well (e.g. emotional voice from a text
description, cloning without a good sample, a missing service or key), say so plainly in one
short message that starts with **«Думай»**, name what exactly is missing, and stop. Do not chain
workarounds that produce a weaker result. The owner prefers to find the solution himself
(an app, a site, a service) and bring it back.
