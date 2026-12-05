# Short Video Studio

A Claude skill that turns raw footage into a ready-to-post Hinglish Reel or YouTube Short, using a team of six AI specialists instead of one generic prompt.

Most AI video tools give you one opinion. A real production team argues: the editor wants it tight, the strategist wants a louder hook, the sound person wants the line to breathe. This skill recreates that argument on purpose, then has a Director settle it.

## What it does

You drop in footage and a topic. You get back:

- A **visual storyboard** made from real frames of your own footage (no AI images), with the 9:16 crop, on-screen text and timing drawn on each shot
- A **voiceover script** prepared for ElevenLabs (Devanagari + English for better pronunciation, numbers written as spoken)
- A **rough cut** synced to the real voiceover, with burned-in Hinglish captions, titles, ducked music and audio normalized to -14 LUFS
- **Thumbnails** for Reels and Shorts, plus a full posting pack (caption, hashtags, title, pinned comment)
- A **production sheet** a human editor can use to finish speed ramps and SFX in CapCut or Premiere

## How it works

```mermaid
flowchart TD
    A[Footage + brief] --> B[Prep: ffprobe, scene stills, contact sheets, Whisper transcript]
    B --> C1[Editor]
    B --> C2[Footage curator]
    B --> C3[Motion graphics]
    B --> C4[Sound + script]
    B --> C5[Strategist]
    B --> C6[Packaging]
    C1 & C2 & C3 & C4 & C5 & C6 --> D[Blind cross-review<br/>plans shuffled to A to F]
    D --> E[Director merges into one shot list]
    E --> F{User approves<br/>storyboard?}
    F -- changes --> E
    F -- yes --> G[Script lock for ElevenLabs]
    G --> H[User generates voiceover]
    H --> I[Audio analysis: word timings, pauses, LUFS]
    I --> J[Production synced to the voiceover]
    J --> K[ffmpeg rough cut + captions + thumbnails]
    K --> L[Fresh QA agent checks the cut]
    L --> M[Deliver]
```

### Design decisions

| Decision | Why |
|---|---|
| Six specialists run **in parallel** | Run one after another, later agents copy earlier plans. Parallel runs keep opinions independent |
| Cross-review is **anonymous and shuffled** | Reviewers who know who wrote a plan defer to the role. Blind review makes them judge the work |
| A separate **Director** that planned nothing | It can overrule the majority when a minority argument is stronger, and has to say why |
| **Real frames only** in the storyboard | You approve what your footage can actually deliver, not an AI picture of what it could look like |
| Hard **approval gate** before production | Nothing gets rendered until a human signs off |
| The **voiceover is the master clock** | Shot lengths, cuts and captions follow the real word timings from the generated audio, not estimates |
| A **fresh QA agent** at the end | The reviewer has never seen the plans, so it checks the output, not the intent |

## The team

| Role | Owns |
|---|---|
| Short-form editor | Cut order, shot length, jump cuts, 16:9 to 9:16 reframing |
| Footage curator | Rating every moment, B-roll gaps, fact-checking claims |
| Motion graphics | On-screen text, keyword pops, Reels safe zones |
| Sound + script | Hinglish voiceover, music, SFX, loudness |
| Strategist | 5+ ranked hooks, retention beats, ending |
| Packaging | Cover frame, cover text, caption, hashtags, title |
| Director | Merges everything into one shot list |

## Stack

- Claude sub-agents for the team, review and QA
- `ffmpeg` / `ffprobe` for stills, scene detection, silence detection, reframing, captions, mixing and loudness
- `faster-whisper` for transcripts and word-level timestamps
- Pillow for contact sheets and thumbnails
- ElevenLabs for the voiceover

## Usage

Add the `skill/` folder as a skill in Claude, then share a clip and say something like *"reel banao"*, *"make a short from this"* or *"storyboard this video"*.

Defaults: Instagram Reels, 30 to 45 seconds, Hinglish in Roman script.

## Limits

The rough cut covers cuts, reframing, captions, titles and the audio mix. Speed ramps, complex motion graphics and licensed music are listed in the production sheet for a human editor to finish.
