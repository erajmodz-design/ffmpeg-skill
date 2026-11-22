# Memory for Claude sessions in this repository

Loaded automatically at the start of every session. Keep it short; update it when the owner says
"запомни" (remember) and commit the change.

## Repository rules first
- Changes to the skill itself follow `AGENTS.md`, `CONTRIBUTING.md` and `docs/design-decisions.md`.
- `graphify-out/` is generated output: never commit it (add it to `.git/info/exclude`).

## The owner
- Runs the channel **ERAJ EDITZ** (TikTok `@eraj_editz`): anime news and anime edits. Bio in use:
  "аниме новости и эдиты / монтирую то, что ты пересматриваешь".
- Writes in Russian, works **from a phone** (Redmi Note 13): reply in Russian, short and concrete;
  give step-by-step taps for any setting; deliver files with SendUserFile, not paths alone.
- Not a programmer. Explain tools by what they are *for*, not how they work inside.

## Working rules
- **«Думай» rule:** if something is beyond what the tools here can do well (missing service, key,
  network access, blocked action), say so in one short message starting with **«Думай»**, name what
  is missing, and stop. Do not chain weaker workarounds; the owner finds the tool and brings it back.
- **«Вдохновись, но не копируй»:** take techniques from references, never copy someone's footage,
  logos, text or a real person's voice. Exception: when the owner explicitly asks for a frame-exact
  copy of an edit's effects/timing, copy the mechanics but use our own footage and words.
- Never clone a third party's voice. Never paste or ask for keys in chat (environment secrets only).
- **Save the usage limit:** warn before anything heavy (subagents, graphify on a whole repo, many
  renders, upscaling). Suggest a new chat for a new task; this repo's memory carries over.
- Before publishing advice: credit Twixtor packs (e.g. "twixtor: gine.zou"); music from the
  platform's own library to avoid takedowns.

## Style (details in `.claude/skills/my-montage-style/SKILL.md`)
- Brand: neon red `#ff1f3d` on near-black, chrome/3D lettering, Unbounded / Russo One / Oswald fonts.
- Edits: beat-synced cuts, B&W base with colour strips, text behind the subject, red mono hits,
  white flashes. Anime-news format: one news item per card, 2-3 s each, -14 LUFS.

## Environment (cloud, rebuilt from the setup script)
- The owner dislikes the Piper Russian voice: prefer no voice, kinetic words + SFX. "Мем" = real funny pictures:
  ask the owner for them (Flickr, Wikimedia, Rawpixel are blocked here).
- Installed by the setup script: FFmpeg, yt-dlp, faster-whisper, whisper.cpp + `ggml-base.bin`
  (`/opt/whisper.cpp`), Piper + Russian voices (`/opt/piper`), OmniVoice (VoiceStudio engine,
  non-commercial weights), PyTorch + Real-ESRGAN anime (`/opt/esrgan`), Remotion, HyperFrames,
  find-skills, remotion-best-practices, graphify, Vercel agent-skills, earshot (+ engine), HyperFrames skills
  (hyperframes, -cli, -registry, motion-doctrine, reverse-any-video, captions-overlay), kinetic-typography,
  remotion-captions, ad-creative-video, brand-promo-video-generator, blender-modeling, OpenCV.
- MCP: **context7** (docs) and **21st** (UI components + video tools; key in env secrets).
- Network: Hugging Face, Instagram, YouTube (search works; downloads hit a bot check), skills.sh,
  context7. Env var `NODE_USE_ENV_PROXY=1` is needed for Node fetches (e.g. `npx skills find`).
- Not available: Docker (so Strix cannot run), ElevenLabs (no key yet; Starter plan considered).
- Work folders like `/home/user/montage` and the scratchpad are lost when the container restarts.

## Done so far (for context)
- Fix merged into branch: silent clips with stream side data accepted by join/render/audio (PR #1).
- Made: anime-news Remotion template, Black Clover S2 VK cover, ERAJ EDITZ 3D avatar, a Gojo edit
  copying a reference reel's effects frame by frame; call intro with swapped avatars; NEOFLIX Inside Ads promo and
  VK end screen (scripts and the owner's feedback in eraj-edits `tools/neoflix/README.md`).
- Owner's second channel **NEOFLIX** (Telegram "NEOFLIX | ANIME", private: link always "в описании"; VK Video "NEOFLIX").
  Brand neon purple/magenta, crescent "C" logo.
