---
name: youtube-learn
description: Learn an editing technique from a YouTube (or Instagram) tutorial and turn it into a step-by-step guide in Russian, saved for later sessions. Use when the owner sends a tutorial link and asks to "посмотри", "разбери", "сделай гайд", or wants an effect (reverse, velocity, shake, transitions) explained or recreated.
---

# youtube-learn

The session cannot watch video pixels from YouTube: downloads hit a bot check from this cloud
host. It can read what the tutorial *says*, and that is usually enough because editing tutorials
narrate every step with its numbers.

## Steps

1. **Metadata** (title, channel, length, description with app/tool names):
   `yt-dlp --no-warnings --skip-download --print "%(title)s | %(channel)s | %(duration)s s" --print "%(description).1500s" URL`
2. **What is said** — auto subtitles, English original first (most tutorials), one retry after
   ~20 s on HTTP 429:
   `yt-dlp --skip-download --write-auto-subs --sub-langs "en-orig" --sub-format vtt -o "%(id)s.%(ext)s" URL`
   Strip tags and repeated lines: `sed -e 's/<[^>]*>//g' FILE.vtt | awk 'NF && $0!=p {print; p=$0}'`.
   Try `ru` too when the video is Russian.
3. **Instagram** links download fine (`yt-dlp URL`): there you can also look at frames
   (`look.py`, gridded key frames) and measure timing.
4. **Write the guide** in Russian, as numbered taps in the app the tutorial uses (usually CapCut),
   keeping every number (speeds, percentages, curve names). End with a short "главные цифры" line.
   Say plainly which parts came only from narration (no pixels seen).
5. **Save it** as `guides/<app>-<effect>.md` in this skill folder and commit, so later sessions
   reuse it instead of re-fetching.
6. **Offer a demo**: recreate the effect on the owner's footage (Twixtor pack) with ffmpeg /
   Remotion / OpenCV and send it, so the owner can compare with their own CapCut result.

## Rules
- Retell the steps in our own words; never re-upload the tutorial, its music or its footage.
- If subtitles are missing or blocked too, say «Думай»: ask the owner to send the video file.

## Saved guides
- `guides/capcut-smooth-reverse.md` — smooth reverse edit (Oriki Edit 2.0).
