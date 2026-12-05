---
name: "short-video-studio"
description: "Turn raw footage into a Hinglish short-form video (Reels, Shorts) with 6 specialist sub-agents, blind review, a real-frame storyboard, and an ElevenLabs voiceover the cut is synced to."
---

# Short Video Studio

One person editing a reel sees it from one angle. A real production team sees it from six: the editor thinks about pace, the strategist about the hook, the sound person about rhythm, the designer about the thumbnail. They also catch each other's mistakes.

This skill runs that team. Six specialist sub-agents each plan the video from their own craft, then review each other's plans anonymously, then a Director merges everything into one shot list. The user gets a **visual storyboard built from real frames of their own footage** and approves it before anything final is produced. Only after approval does the team lock the voiceover script for ElevenLabs, wait for the user to bring back the generated audio, analyze that audio word by word, and then cut the rough cut, captions, graphics, thumbnails and posting pack to the real voiceover timing.

Default language for all spoken lines, captions, on-screen text, hooks and post copy is **Hinglish in Roman script** (natural Hindi and English mix, the way people actually talk on Reels: "Ye galti 90% log karte hain", "Save kar lo, baad mein kaam aayega"). Use Devanagari only if the user asks for it.

---

## When to use

Use when the user shares one or more video clips (or a folder of footage) and wants a short-form video made from it, or says things like: "make a reel", "edit this into a short", "reel banao", "shorts for this", "studio this", "storyboard this video", "plan the edit".

Also usable with no footage yet (topic or script only). In that case the storyboard uses sketch placeholders and every shot is flagged "needs footage".

Do not use for long-form YouTube edits, a single caption request, or a quick question about editing.

---

## The team

Six specialists, each a separate sub-agent with a dedicated skill set. Plus a Director who synthesizes.

### 1. Short-form video editor
Owns the cut. Picks which source moments to use, in what order, how long each shot lasts, where the cuts land, jump cuts, speed ramps, punch-ins, and how each 16:9 or 4:3 shot gets reframed to 9:16 (crop left / center / right, or blurred fill). Thinks in seconds and frames. Hates dead air and slow first seconds. Target pace for Reels: a visual change every 1.5 to 3 seconds unless a long shot is earning its time.

### 2. Content researcher / footage curator
Owns the raw material. Goes through every still and the transcript, logs what is usable (sharp, well lit, subject visible, good expression, clean audio), what is weak, and what is missing. Rates each moment. Flags the 5 to 10 strongest moments. Identifies B-roll gaps and suggests what to shoot or source. Fact-checks any claim made in the video and notes which lines need a source or a softer wording.

### 3. Motion graphics designer
Owns everything drawn on top of the footage: on-screen text (kinetic titles, keyword pops), lower thirds, arrows, highlights, zooms, progress bars, emoji or sticker accents, transitions. Keeps text inside Reels safe zones (avoid the top 250 px and bottom 400 px of a 1080x1920 frame, and the right edge where the like and share buttons sit). Gives each graphic a timing, position, style and animation. Keeps the style consistent and readable on a phone with the sound off.

### 4. Sound designer / audio editor / scriptwriter
Owns everything the viewer hears and the words themselves. Writes or tightens the Hinglish voiceover and dialogue line by line. Plans music (mood, BPM range, where the beat drops, where it ducks under speech), sound effects (whoosh on transitions, pop on text, riser before reveal), silence cuts, and loudness (target around -14 LUFS for social). Marks lines in the original audio that are unclear or need re-recording. After storyboard approval, writes the locked voiceover script in a form text-to-speech (ElevenLabs) reads well, and after the voiceover is generated, checks it line by line against the script.

### 5. Short-form content strategist
Owns the hook and retention. Writes **at least 5 Hinglish hook options** for the first 1 to 3 seconds (spoken line plus on-screen text plus opening visual) and ranks them with a reason. Hook types to try: bold claim, mistake call-out, curiosity gap, "POV", result first, direct question, number or list. Maps the retention beats (pattern break every few seconds, open loops, payoff timing), picks the ending (loop back to the start, CTA, cliffhanger), sets the target length, and picks the platform format. Decides the one core message and the target viewer.

### 6. Thumbnail and social packaging designer
Owns how the video looks before anyone presses play. Picks the best frames from the footage for the Reel cover and a YouTube Shorts thumbnail, writes 3 to 5 short Hinglish cover text options (2 to 5 words, big and bold), plans layout and color. Writes the post caption (Hinglish, first line is a hook, under 150 words), 5 to 10 hashtags (mix of broad and niche), Shorts title (under 60 characters, no colon format), and a pinned comment idea.

### The Director (synthesizer)
A separate sub-agent that never planned anything itself. It reads all six plans and all six reviews and produces one unified shot list. It resolves conflicts, can overrule the majority when the minority reasoning is stronger, and must say what it decided and why.

**Why this team works:** it creates natural tensions. Strategist vs Editor (grab attention vs keep it clean). Curator vs Motion designer (show the real footage vs dress it up). Sound/Script vs Editor (let the line breathe vs cut it tight). Packaging designer keeps everyone honest about the first impression.

---

## How a session runs

Create a task list at the start with these stages so the user can follow along:
1. Intake and footage prep
2. Round 1: specialist plans
3. Round 2: blind cross-review
4. Director's shot list
5. Visual storyboard (user approval)
6. Script lock (ElevenLabs-ready script)
7. Voiceover handoff (user generates audio, uploads it)
8. Audio analysis
9. Production synced to the voiceover
10. Rough cut assembly
11. QA check
12. Deliver

**Progress updates:** if the session runs longer than 5 minutes, send the user a short status message (SendUserMessage) every 5 minutes saying which stage is running and what is next.

Work in a project folder: `studio-[short-slug]-[YYYYMMDD-HHMM]/` with subfolders `frames/`, `contact/`, `plans/`, `reviews/`, `cut/`, `thumbs/`, `final/`.

### Step 1: intake and footage prep (done by you, not sub-agents)

**A. Collect the brief.** From the message and any attached files, get: the footage, the topic or goal, the client or brand (check memory and workspace files for client context, tone, past work), the platform (Instagram Reels default), target length (30 to 45 seconds default), and anything the user insists on. If the brief is too thin to plan (no footage and no topic), ask one question, then continue. Otherwise assume sensible defaults and state them.

**B. Probe every clip.**
```bash
ffprobe -v error -show_entries format=duration:stream=codec_type,width,height,r_frame_rate -of compact INPUT.mp4
```

**C. Pull real stills from the footage.** Two passes per clip:
```bash
# scene-change stills, with timestamps (pts_time lines go into the footage index)
ffmpeg -hide_banner -i INPUT.mp4 -vf "select='eq(n,0)+gt(scene,0.3)',showinfo,scale=480:-2" \
  -fps_mode vfr -q:v 4 frames/CLIPID_scene_%03d.jpg 2>&1 | grep -o "pts_time:[0-9.]*"

# interval stills every 2 seconds (every 1 second for clips under 20 s)
ffmpeg -loglevel error -i INPUT.mp4 -vf "fps=1/2,scale=480:-2" -q:v 4 frames/CLIPID_int_%03d.jpg
```
Interval still N sits at roughly (N minus 1) times the interval in seconds. If scene detection returns too few stills (a single talking head), lower the threshold to 0.15 or rely on interval stills.

**D. Build contact sheets** so sub-agents can see the footage. Use Pillow to tile stills into grids (for example 4 columns, max 16 per sheet) and print the clip ID and timestamp under each tile. Save to `contact/`. Sub-agents will open these with the Read tool, so they actually look at the footage instead of guessing.

**E. Transcribe speech** if the clips have talking:
```bash
pip install faster-whisper --break-system-packages -q
```
```python
from faster_whisper import WhisperModel
m = WhisperModel("small", compute_type="int8")
segs, info = m.transcribe("INPUT.mp4", vad_filter=True)
for s in segs: print(f"{s.start:.1f}-{s.end:.1f} {s.text}")
```
Hindi speech may come back in Devanagari. Convert the transcript to Roman Hinglish yourself, keeping timestamps. If transcription fails or the model cannot download, ask the user to paste what is said, or continue with visuals only and say so.

**F. Write `footage_index.md`:** every clip with duration, resolution, orientation, list of stills with timestamps and file paths, the timestamped transcript, and the brief with stated defaults. This file plus the contact sheets is what every sub-agent receives.

### Step 2: Round 1, six specialist plans (6 sub-agents in parallel)

Spawn all six in a single message so they work independently and cannot copy each other. Use the general-purpose agent type.

**Specialist prompt template:**
```
You are the [ROLE] on a short-form video production team.

Your craft and what you own:
[role description from this skill]

The brief and footage index:
---
[contents of footage_index.md]
---

Look at the footage yourself. Open these contact sheets with the Read tool before you plan:
[list of contact sheet paths]
Open individual stills from [frames folder path] when you need a closer look.

Language rule: all spoken lines, captions, on-screen text, hooks and post copy are Hinglish in Roman script, natural and conversational, the way Indian creators talk on Reels. No formal Hindi, no pure English unless it is a brand term.

Write your plan from your craft only. Be specific: reference clip IDs, timestamps and still file names. Do not hedge and do not try to cover other roles; the rest of the team covers those.

Your plan must include:
[role deliverables, see below]

Keep it under 450 words, plus tables if useful. No preamble. Save nothing; return the plan as your final message.
```

**Round 1 deliverables per role:**
- **Editor:** proposed sequence as a table: order, clip ID, source in and out (seconds), duration, reframe (crop-left / crop-center / crop-right / blur-fill), cut style, notes. Total runtime.
- **Curator:** top moments ranked with still file names and why; weak or unusable moments and why; B-roll gaps with what to shoot or source; claims that need checking.
- **Motion graphics:** list of graphics with start time, end time, text (Hinglish), position, style, animation; one line describing the overall visual style (font feel, colors).
- **Sound / script:** final Hinglish voiceover or dialogue script with timings; music plan (mood, BPM, drop and duck points); SFX list with timings; audio problems in the source.
- **Strategist:** 5+ ranked Hinglish hooks (spoken line, on-screen text, opening visual for each); core message in one line; target viewer; retention beat map by second; ending type; target length and platform.
- **Packaging:** 3 best cover frames (still file names) with reason; 3 to 5 cover text options; layout note; post caption; hashtags; Shorts title; pinned comment.

Save each result to `plans/[role].md`.

### Step 3: Round 2, blind cross-review (6 sub-agents in parallel)

This round is what makes it a team instead of six separate opinions.

Randomly map the six plans to letters A to F (shuffle, so the editor is not always A). Strip role names and any self-identifying lines. Record the mapping in `reviews/mapping.md`.

Spawn six reviewers in one message. Each reviewer is one of the six specialists again, reviewing all plans through their own craft.

**Reviewer prompt template:**
```
You are the [ROLE] on a short-form video team. Your craft: [one-line role summary].

The brief and footage index:
---
[footage_index.md]
---
Contact sheets (open with Read): [paths]

Six anonymous plans were written for this video:
**Plan A:** [plan]
**Plan B:** [plan]
...
**Plan F:** [plan]

Review them through the lens of your own craft. Reference plans by letter. Answer:
1. Which plan would most improve the final video, and why?
2. Which plan has the biggest problem from your craft's point of view (pacing, hook, audio, readability, footage quality, packaging), and what exactly breaks?
3. Where do two or more plans conflict (timing, text overlap, hook vs opening shot, music vs dialogue), and how should it be resolved?
4. What did all six plans miss?
5. Which Hinglish line, hook or text would you rewrite, and give your rewrite.

Under 300 words. Direct and specific.
```

Save to `reviews/[role]-review.md`.

### Step 4: Director's shot list (1 sub-agent)

Spawn the Director with: the brief and footage index, contact sheet paths, all six plans **de-anonymized** (with role names), and all six reviews with the letter mapping revealed.

**Director prompt template:**
```
You are the Director of a short-form video team. You did not write any plan. Your job is to merge six specialist plans and their peer reviews into one final shot list that the user will approve as a visual storyboard.

[brief and footage index]
Contact sheets (open with Read): [paths]

SPECIALIST PLANS:
**Editor:** ...
**Curator:** ...
**Motion graphics:** ...
**Sound / script:** ...
**Strategist:** ...
**Packaging:** ...

PEER REVIEWS (letter mapping: [mapping]):
[six reviews]

Rules:
- Pick ONE hook and say why; keep the runner-up as an alternative.
- Every shot must use a real still from the frames folder as its preview frame, unless the footage does not have it; then mark it "needs footage".
- Resolve every conflict raised in the reviews. You may overrule the majority if the minority reasoning is stronger; say so.
- All text stays Hinglish in Roman script.
- Respect Reels safe zones for on-screen text.

Return two things:

1. A short decision note (under 200 words): hook chosen and why, the biggest conflicts and how you resolved them, open questions for the user.

2. A JSON object in a ```json block, exactly this shape:
{
  "title": "",
  "platform": "Instagram Reels",
  "target_length_sec": 0,
  "core_message": "",
  "hook": {"spoken": "", "on_screen": "", "visual": "", "why": ""},
  "alt_hook": {"spoken": "", "on_screen": "", "visual": ""},
  "music": {"mood": "", "bpm": "", "notes": ""},
  "shots": [
    {
      "n": 1,
      "beat": "Hook",
      "clip": "CLIPID",
      "src_in": 0.0,
      "src_out": 0.0,
      "duration": 0.0,
      "preview_still": "frames/....jpg",
      "reframe": "crop-center",
      "vo": "",
      "on_screen_text": "",
      "motion_graphics": "",
      "sound": "",
      "editor_note": "",
      "flags": []
    }
  ],
  "ending": "",
  "packaging": {
    "cover_stills": ["frames/....jpg"],
    "cover_text_options": [""],
    "caption": "",
    "hashtags": [""],
    "shorts_title": "",
    "pinned_comment": ""
  },
  "open_questions": [""]
}
```

Save the JSON to `storyboard.json` and the note to `director-note.md`. Validate the JSON yourself: every `preview_still` must exist on disk, every `src_out` must be inside that clip's duration, and shot durations should add up close to the target length. Fix small errors directly; send big ones back to the Director.

### Step 5: visual storyboard and approval gate

Build the storyboard as a single self-contained HTML page and publish it with the Artifact tool. This is the review moment, so it must be visual, not a wall of text.

**Page content:**
1. **Header:** video title, platform, total runtime, core message.
2. **Hook panel:** the chosen hook (spoken line, on-screen text, opening still) shown big, with the alternative hook beside it.
3. **Shot cards in order,** one per shot, laid out as a scrollable strip or grid. Each card shows:
   - the real still from the footage (embed as base64 JPEG, about 480 px wide, so the page stands alone; keep the page under 16 MB)
   - a 9:16 frame outline over the still showing the reframe crop (crop-left / center / right, or blur-fill)
   - on-screen text drawn over the still roughly where it will appear, so the user sees the actual look
   - shot number, beat label (Hook, Setup, Value, Payoff, CTA), source timecode in and out, duration
   - VO or dialogue line, motion graphics, sound and music cue, editor note
   - a clear "needs footage" badge on any shot with no real still (use a simple sketch placeholder)
4. **Timeline bar:** a horizontal bar across the top or bottom showing every shot's duration proportionally, colored by beat, so pace is visible at a glance.
5. **Packaging section:** the cover still candidates with each cover text option drawn on them, plus caption, hashtags, Shorts title.
6. **Open questions** from the Director.

Use real stills only. Never use AI-generated images for preview frames.

Then send the user a short message: the storyboard is ready, the hook chosen, runtime, and the open questions. Ask them to approve or give changes by shot number (for example "shot 3 replace with something more energetic, hook 2 better").

**STOP here and wait for the user.** Do not start production until they approve. If they are not around, the work stays at this gate.

**Revision loop:** for each change, re-run only the specialists whose craft it touches (a hook change goes to the Strategist and Sound/Script, a pacing change to the Editor, a cover change to Packaging), then a quick Director merge, then republish the storyboard to the same artifact. Repeat until approved.

### Step 6: script lock (1 sub-agent: Sound / script)

Once the storyboard is approved, the voiceover script is frozen and prepared for ElevenLabs. Spawn the Sound / script specialist with the approved `storyboard.json` and ask for:

1. **`final/vo_script_captions.txt`** : the script in Roman Hinglish, one numbered line per shot (`L01`, `L02`...), exactly as it should appear in captions.
2. **`final/vo_script_elevenlabs.txt`** : the same lines prepared for text-to-speech:
   - Hindi words in Devanagari and English words in Latin script, because ElevenLabs usually pronounces mixed Devanagari plus English more naturally than Romanized Hindi. Also keep a fully Roman version in case the user prefers it; tell the user to test a line or two with both.
   - Numbers, symbols and short forms written the way they should be spoken ("90%" becomes "nabbe percent", "Rs 499" becomes "chaar sau ninyaanve rupaye").
   - Pauses marked with punctuation or with `<break time="0.5s" />` where a beat is needed (break tags work on most ElevenLabs voices; if not, use "..." or a full stop).
   - No line IDs inside the text itself; one paragraph per line so it can be pasted in one go.
3. **Voice direction notes:** tone, energy, speed (for example "fast, energetic, friendly, like a creator talking to a friend"), suggested ElevenLabs settings as a starting point (stability around 40 to 50, similarity around 75, style around 20 to 40), and which words to emphasize.
4. **Expected timing per line** from the storyboard, so the analysis step can compare.

Recommend generating the **whole script as one audio file** (more consistent voice) rather than one file per line. One file per line is also accepted.

### Step 7: voiceover handoff (STOP and wait)

Send the user both script files and the voice notes, and ask them to generate the voiceover in ElevenLabs and upload the audio file (MP3 or WAV) here. If an ElevenLabs tool is connected in the session, offer to generate it directly instead. **Stop and wait for the audio.** Do not render anything before it arrives.

If the user says there is no voiceover for this video (talking head with original audio), skip the handoff: run Step 8 B and C on the source audio of the cut (word timings of what is actually said), then continue to Step 9 with the source audio as the voice track.

### Step 8: audio analysis (done by you, then 1 sub-agent)

When the audio arrives, analyze it before anyone touches the edit.

**A. Measure it.**
```bash
ffprobe -v error -show_entries format=duration -of csv=p=0 vo.mp3
# pauses longer than 0.3 s
ffmpeg -i vo.mp3 -af silencedetect=noise=-35dB:d=0.3 -f null - 2>&1 | grep -E "silence_(start|end)"
# loudness (integrated LUFS and true peak)
ffmpeg -i vo.mp3 -af loudnorm=print_format=json -f null - 2>&1 | tail -12
```

**B. Get word-level timings.**
```python
from faster_whisper import WhisperModel
m = WhisperModel("small", compute_type="int8")
segs, _ = m.transcribe("vo.mp3", word_timestamps=True, vad_filter=True)
for s in segs:
    for w in s.words:
        print(f"{w.start:.2f}\t{w.end:.2f}\t{w.word}")
```
Convert the words to Roman Hinglish and save `final/vo_words.tsv`.

**C. Align to the script.** Match the transcribed words to the numbered lines in `vo_script_captions.txt` so every line `L01`, `L02`... gets a real start and end time. Save `final/vo_timing.json`:
```json
{"total_sec": 0.0, "lufs": 0.0, "lines": [{"id": "L01", "shot": 1, "text": "", "start": 0.0, "end": 0.0, "planned_sec": 0.0, "actual_sec": 0.0, "issues": []}]}
```

**D. Audio review (Sound / script sub-agent).** Give it the script, `vo_timing.json`, the silence list and the loudness numbers. It reports, line by line:
- words missing, added or clearly mispronounced (where the transcript differs from the script in meaning, not just spelling)
- lines much faster or slower than planned, awkward long pauses, rushed joins
- loudness vs the -14 LUFS target (fix with loudnorm in the mix, no need to regenerate)
- which lines, if any, should be **regenerated** in ElevenLabs, with a corrected TTS line for each

**E. Decide.**
- If any line needs regenerating, send the user only those lines (corrected) and wait for the new audio. Re-run this step on the new file.
- If total runtime differs from the storyboard by more than about 20 percent, or a shot has to be dropped or added, show the user the updated shot timings (a quick table, or republish the storyboard with new durations) before production.
- Otherwise continue. The voiceover is now the **master clock**: every visual follows its timing.

### Step 9: production synced to the voiceover (sub-agents in parallel)

Spawn the production specialists in one message. Each gets the approved `storyboard.json` plus `vo_timing.json` and `vo_words.tsv`:
- **Editor:** final edit decision list (EDL) as JSON: ordered segments with clip, src_in, src_out, reframe, speed, transition, and `out_start` / `out_end` on the output timeline. Each shot's length now comes from its voiceover line, not from the storyboard estimate. Cuts land on line ends or on natural pauses from the silence list; a shot may be stretched by trimming a longer source range, or split into two shots if the line is long. Note any shot where the source footage is too short for the line.
- **Motion graphics:** `onscreen.srt` with each title or keyword pop timed to the exact word it belongs to (from `vo_words.tsv`), top-safe positioning, plus a spec table for any graphic too complex for a text overlay (for CapCut, Premiere or After Effects).
- **Sound / script:** `captions.srt` built from the real word timings (short lines, max about 32 characters per line, 2 lines, Roman Hinglish, never showing Devanagari from the TTS script); music and SFX cue sheet timed to the voiceover (music ducks under speech, rises in the gaps, SFX on cuts and keyword pops); whether the source footage audio is muted or kept low under the VO for each shot.
- **Packaging:** final cover text, caption, hashtags, title, pinned comment; layout spec for the cover.

### Step 10: rough cut assembly (done by you)

Build the rough cut from the EDL with ffmpeg. One segment per shot, each exactly `out_end - out_start` long:

```bash
# blur-fill reframe (keeps the whole frame, fills 9:16 with a blurred copy)
ffmpeg -y -loglevel error -ss IN -to OUT -i CLIP.mp4 -filter_complex \
"[0:v]split[a][b];[a]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=20:1[bg];\
[b]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2,setsar=1,fps=30[v];[0:a]aresample=48000[a]" \
-map "[v]" -map "[a]" -c:v libx264 -preset veryfast -crf 20 -pix_fmt yuv420p -c:a aac -ar 48000 -ac 2 cut/sNN.mp4

# crop reframe: replace the filter with
#   scale=-2:1920,crop=1080:1920:X,setsar=1,fps=30
# where X = (iw-1080)/2 for center, 0 for left, iw-1080 for right
```
Clips with no audio: add `-f lavfi -i anullsrc=r=48000:cl=stereo -shortest` and map that as audio so every segment has the same streams.

Join and finish:
```bash
printf "file 's01.mp4'\nfile 's02.mp4'\n..." > cut/list.txt
ffmpeg -y -loglevel error -f concat -safe 0 -i cut/list.txt -c copy cut/joined.mp4

# burn captions (bottom) and on-screen titles (top)
ffmpeg -y -loglevel error -i cut/joined.mp4 -vf \
"subtitles=cut/captions.srt:force_style='FontName=DejaVu Sans,FontSize=14,Bold=1,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BorderStyle=1,Outline=3,Alignment=2,MarginV=60',\
subtitles=cut/onscreen.srt:force_style='FontName=DejaVu Sans,FontSize=18,Bold=1,PrimaryColour=&H0000FFFF,OutlineColour=&H00000000,BorderStyle=1,Outline=3,Alignment=8,MarginV=140'" \
-c:a copy final/rough_cut.mp4
```
Then lay the voiceover in as the main audio. Source footage audio goes low (0.1) or is muted (volume=0) per the Sound / script cue sheet; music, if the user supplied a file, ducks automatically whenever the voice speaks; the whole mix is normalized to -14 LUFS. Set `-t` to the video duration.
```bash
ffmpeg -y -loglevel error -i final/rough_cut.mp4 -i vo.mp3 -stream_loop -1 -i MUSIC.mp3 -filter_complex \
"[0:a]volume=0.1[src];[2:a]volume=0.15[mus];[mus][1:a]sidechaincompress=threshold=0.05:ratio=8:attack=20:release=300[duck];\
[1:a][src][duck]amix=inputs=3:duration=first:dropout_transition=0:normalize=0,loudnorm=I=-14:TP=-1.5:LRA=11[a]" \
-map 0:v -map "[a]" -c:v copy -c:a aac -ar 48000 -t VIDEO_DURATION final/rough_cut_vo.mp4
```
No music file: drop the third input, the `[mus]` and `[duck]` parts, and use `amix=inputs=2` on `[1:a][src]`. No voiceover (talking head): skip this step and just apply `loudnorm=I=-14:TP=-1.5:LRA=11` to the source audio.

Make thumbnails with Pillow from the chosen cover stills, re-extracted at full resolution from the source clip at that timestamp (`ffmpeg -ss T -i CLIP -frames:v 1`): a 1080x1920 Reel cover and a 1280x720 Shorts/YouTube thumbnail, cover text big, bold, outlined, inside safe zones. Make one per cover text option (max 3). Save to `thumbs/`.

Speed ramps, complex motion graphics, SFX and licensed music are not rendered here; they stay in the cue sheets for the user's editor. Say this plainly.

### Step 11: QA check (1 fresh sub-agent)

Pull a still every second from the final rough cut into a contact sheet. Spawn one fresh reviewer that has not seen any plans. Give it the approved storyboard JSON, `vo_timing.json`, `captions.srt`, and the rough cut contact sheet. It checks: does the cut match the approved storyboard, is the hook on screen in the first second, does each shot change land with its voiceover line, do captions match what the voice says at that moment, is any text cut off or outside safe zones, does anything look broken (black frames, wrong crop, subject cut out of frame). Fix what it finds, then re-render.

### Step 12: deliver

Send the user:
- `final/rough_cut_vo.mp4` (the version with voiceover and music)
- `final/captions.srt`
- `final/vo_script_captions.txt`, `final/vo_script_elevenlabs.txt` and `final/vo_timing.json`
- thumbnails from `thumbs/`
- the **production sheet** as a table: shot, timing, VO line, on-screen text, motion graphics spec, sound and music cue, editor note. This is what a human editor uses to finish the video.
- the **posting pack**: caption, hashtags, Shorts title, pinned comment, cover text

If the computer is linked and the footage came from a connected folder, also write the final files next to the source footage in a `studio-output/` folder.

Close with one line on what is ready and one natural next step (for example: finish speed ramps and SFX in CapCut using the production sheet).

---

## Hinglish rules (all roles)

- Roman script by default. Write the way people speak: "Aapko pata hai?", "Ye dekho", "Bas itna karna hai", "Comment mein batao".
- English for technical or brand words, Hindi for emotion, connectors and punchlines.
- Short sentences. One idea per caption line.
- Avoid formal or textbook Hindi ("kripya", "uplabdh") unless the brand voice needs it.
- Keep spelling consistent within one video (pick "hai" or "h", "kya" or "kia", and stick to it; default "hai", "kya").
- No colon-style titles ("Topic: Subtitle"). Write titles as one natural line.

## Important notes

- **Always run Round 1 and Round 2 in parallel** (one message each). Sequential runs let earlier plans leak into later ones.
- **Always anonymize and shuffle for cross-review.** Reviewers who know who wrote what defer to roles instead of judging the work.
- **Real frames only.** Every storyboard preview comes from the user's footage. No AI images.
- **The storyboard gate is mandatory.** Never produce the rough cut, thumbnails or final files before the user approves.
- **The voiceover is the master clock.** After the ElevenLabs audio arrives, shot lengths, cuts, captions and graphics follow its real timings, not the storyboard estimates. Never render before the audio is analyzed.
- **Captions always come from the Roman Hinglish script,** timed by the real audio. The Devanagari TTS version is only for ElevenLabs.
- **Sub-agents must look at the footage.** Always pass contact sheet paths and tell them to open them with Read.
- **Be honest about what is rendered.** The rough cut covers cuts, reframing, captions and titles. Anything else is in the production sheet for a human editor.
- **Save the full transcript** of plans, reviews, Director note and approved storyboard in the project folder, so a later revision can see how decisions were made.