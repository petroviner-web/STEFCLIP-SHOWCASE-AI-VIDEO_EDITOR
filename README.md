<p align="center">
  <img src="docs/icon.png" width="96" alt="StefClip logo" />
</p>

<h1 align="center">StefClip</h1>

<p align="center">
  <b>AI studio that turns long videos into short, vertical, captioned clips, running locally on a gaming laptop.</b><br/>
  Python · FastAPI · FFmpeg · faster-whisper · MediaPipe · Next.js · React · TypeScript · Electron · Claude API · OpenAI API
</p>

<p align="center">
  <img src="docs/08_studio.jpg" alt="StefClip Studio: framed 9:16 preview with hook title and captions, clip switcher, vertical tool tabs and the timeline" />
</p>

> **Note:** this repository is a project showcase. It holds screenshots, architecture and technical notes only. The source code is private and is available on request for interviews.

---

## What it does

You drop in a long video (a podcast, tutorial or stream). StefClip transcribes it, finds the moments most likely to work as shorts, reframes them to 9:16 around the speaker's face, adds animated captions, and exports finished MP4s. You can also export an XML timeline for Premiere Pro or DaVinci Resolve.

| | |
|---|---|
| **Transcription** | Word-level timestamps with faster-whisper (large-v3-turbo, int8, CUDA), split into sentences again, language auto-detect, Serbian/Bosnian/Croatian Cyrillic→Latin |
| **Auto-clips + virality score** | Each candidate gets a 1–100 score with reasons (hook, value, emotion, flow, length fit). It runs on a free local heuristic, or on Claude if you add your own API key. Optional prompt such as *"money tips"* |
| **Reframe** | 9:16 / 1:1 / 4:5 / 16:9. A virtual camera follows the face (MediaPipe BlazeFace), using a dead zone, smoothing and hard cuts on scene changes. Fallback: full frame on a blurred background |
| **Animated captions** | Word-by-word highlight in four styles and 18 fonts, colour emoji, and burned-in hook title and CTA; the live preview matches the export |
| **Edit by text** | Delete words in the transcript to cut the video. One-click *remove filler words* and *shorten pauses*. The preview skips the cuts live |
| **Timeline** | Zoomable timeline with words, clip ranges, trim handles that snap to word boundaries, and the waveform |
| **Pro export** | MP4 (H.264 / AAC), per-clip `.srt`, and FCP7 XML for Premiere Pro / DaVinci Resolve with all cuts and markers |
| **Polish** | Voice cleanup and loudness normalisation to −14 LUFS, auto colour, and background music that ducks while someone speaks |
| **B-roll** | Stock footage suggestions from Pixabay and Pexels (with author credits), or the user's own footage library |
| **Meme style and effects** | Title bar with emoji across the top for the whole clip; zoom punch, shake, flash, freeze frame and black & white at chosen moments, auto-suggested from audio peaks |
| **Studio** | One clip at a time in a full editing view: framed 9:16 preview, clip switcher, vertical tool tabs (Text, Look, B-roll, Post, Title and bounds) and keyboard navigation |
| **Thumbnail editor** | Layered canvas editor: background frame, person cut-out with outline and glow, text with outline and accent words, arrows, circles, emoji, logos. Move, resize, rotate, undo. Free auto-design, or optional AI design with Claude or OpenAI that proposes editable layers. JPG under YouTube's 2 MB limit, or PNG |
| **Post copy** | Description and hashtags, generated locally or with Claude |
| **Desktop app** | Electron `.exe` that starts and stops the backend itself, with a single-instance lock, a splash screen and "show in folder" for exports |
| **Bilingual UI** | Serbian and English |

## Screenshots

**Thumbnail editor:** person cut out of the frame with an outline, a headline with an accent word, an arrow and an emoji. Every element is an editable layer.

![Thumbnail editor](docs/09_thumbnail_editor.jpg)

| | |
|---|---|
| ![Editor](docs/02_editor.jpg) | ![Studio](docs/08_studio.jpg) |
| **Project view:** clip list with virality scores and reasons, timeline with words and waveform | **Studio:** one clip, wide tools, switch clips with ↑ ↓ |
| ![Home](docs/01_home.jpg) | ![Edit by text](docs/03_edit_by_text.jpg) |
| **Home:** upload a file (chunked) or import from a link | **Edit by text:** delete words to cut, shorten pauses, export SRT/XML |
| ![Look](docs/04_look.jpg) | ![B-roll](docs/05_broll.jpg) |
| **Look:** format, face-follow framing, caption style and position, audio/colour polish | **B-roll:** stock footage over the speaker, per moment, from Pixabay/Pexels or your own files |
| ![Post](docs/06_post.jpg) | ![Transcript](docs/07_transcript.jpg) |
| **Post:** description, hashtags, thumbnail candidates | **Transcript:** follows playback, searchable, `.srt` download |

**Exported clip (frames from the rendered 9:16 MP4):** hook title, word-pop captions, face-follow crop and a B-roll insert.

![Exported frames](docs/export_frames.jpg)

**Meme style and moment effects (frames from one exported MP4):** title bar with emoji for the whole clip, then a zoom punch, a freeze frame (captions keep running) and a black & white ending.

![Meme bar and effects](docs/meme_effects.jpg)

## Architecture

```mermaid
flowchart LR
    subgraph Client
        UI["Next.js 16 / React 19 UI<br/>(TypeScript, i18n SR/EN)"]
        EL["Electron shell<br/>(StefClip.exe)"]
    end

    subgraph Engine["Python engine (FastAPI + Uvicorn)"]
        API["REST API<br/>/api · /media"]
        Q["Background job queue<br/>ingest · clips · render · track"]
        DB[("SQLite<br/>projects, clips")]
        FS[("Project files<br/>proxy, audio, transcript,<br/>renders, thumbnails")]
    end

    subgraph Workers["Workers"]
        FF["FFmpeg<br/>proxy, crop path, ASS captions,<br/>trim/concat, loudnorm, ducking"]
        WH["faster-whisper<br/>(subprocess, CUDA int8)"]
        MP["MediaPipe<br/>face track → camera path,<br/>person segmentation"]
        PIL["Pillow<br/>emoji, thumbnails"]
    end

    subgraph External["Optional external services (user's own keys)"]
        CL["Claude API<br/>clip picking, B-roll, post copy,<br/>thumbnail design"]
        OA["OpenAI API<br/>thumbnail design"]
        PX["Pixabay / Pexels<br/>stock B-roll"]
    end

    EL -- "spawns + supervises" --> API
    EL -- "spawns next start" --> UI
    UI -- "same-origin rewrites" --> API
    API --> Q
    API --> DB
    Q --> FF & WH & MP & PIL
    FF & WH & MP & PIL --> FS
    API -. optional .-> CL
    API -. optional .-> OA
    API -. optional .-> PX
```

**Processing pipeline**

```mermaid
flowchart LR
    A[Upload / link] --> B[Probe + 720p proxy]
    B --> C[Audio + waveform]
    C --> D[Whisper: word timestamps]
    D --> E[Sentence resegmentation]
    E --> F[Clip candidates + scoring]
    F --> G[Face tracking → camera path]
    G --> H[Captions ASS + emoji]
    H --> I[Cuts, polish, B-roll, music]
    I --> J[MP4 · SRT · XML · thumbnails]
```

### Design decisions

- **Free by default, paid only if the user opts in.** Everything runs locally on open-source tools. Claude, Pixabay and Pexels are optional, and each uses the user's own key.
- **One origin for the browser.** Next.js rewrites `/api` and `/media` to the engine. The same build works on localhost, inside Electron and behind a Cloudflare tunnel.
- **Single-writer job queue.** One background worker serialises GPU and CPU-heavy work, so a 4 GB GPU laptop never runs out of VRAM.
- **Source-time edit model.** Cuts are stored as ranges in the original video's time. Captions, the camera path, B-roll and the XML export map through the kept ranges, so every feature agrees on what was cut.
- **Ready to become SaaS.** Projects and clips are already stored per project. Accounts and billing can be added without restructuring.

## Engineering highlights

- **Chunked uploads (8 MB)** to get past request-size limits of the Next.js proxy and Cloudflare; the engine assembles the chunks.
- **Whisper in a subprocess.** The CUDA runtime DLLs load from pip wheels (cuBLAS/cuDNN), with CPU fallback. A crash or out-of-memory in the model never takes down the API. Processing 100 s of speech takes about 14 s on a GTX 1650.
- **Better sentence boundaries.** A language-specific punctuation prompt plus pause-based resegmentation turns raw Whisper segments into real sentences. This matters because clips start and end on sentence boundaries.
- **Virtual camera for reframing.** Face detections are smoothed into a camera path with a dead zone and hard cuts on shot changes. It is applied in a single FFmpeg pass with `sendcmd`-driven crop, and the browser preview uses the same path, so the preview matches the export.
- **Captions.** Word-pop captions are generated as ASS subtitles (libass, custom fonts dir). Colour emoji are rendered separately with Pillow and overlaid, because libass cannot draw colour glyphs. libass sizes text by the font's OS/2 line height while browsers use the em square, so the engine computes `unitsPerEm / (winAscent + winDescent)` per font: exports are normalised to one em size, and the preview uses the same factor.
- **Robust FFmpeg orchestration.** Filter graphs are passed as files, stderr is drained on a separate thread (this fixed a pipe-buffer deadlock), and encoding falls back from NVENC to libx264 when the GPU driver is too old.
- **NLE interchange.** FCP7 `xmeml` timelines with cuts, Hook/CTA markers and SRT are validated against OpenTimelineIO.
- **LLM integration.** Claude is called through the official SDK with streaming, structured JSON-schema output and adaptive thinking. Every AI feature has a deterministic local fallback.
- **Render verified against the plan.** A regression test recovers the crop actually used in every rendered frame (by matching it against the source) and compares it with the planned camera path. It caught a bug where the export was offset by the clip's start time while the preview was correct: drift went from 265 px to 9 px after the fix.
- **Thumbnail editor without a design library.** A small document model (layers with position, size, rotation and per-type properties) is drawn on a 2D canvas, with hit testing in each layer's rotated frame, undo/redo snapshots and live slider edits that collapse into one history step. The person cut-out uses MediaPipe selfie segmentation on the engine; the outline and glow are built once per setting from the alpha silhouette and cached.
- **AI proposes, the user decides.** Claude or OpenAI look at the frame and the clip text and return three design variants as structured JSON (headline, accent words, colours, layout, extras). A deterministic layout engine turns each variant into editable layers, so AI output never becomes a flat image. The OpenAI model is picked from the models the user's key can actually use.
- **Desktop shell.** Electron starts the Python engine and the production Next.js server (on Electron's bundled Node) as hidden child processes. It health-checks both, reuses servers that are already running, and kills the whole process tree (FFmpeg, Whisper) on exit.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript 5.9, Canvas 2D, custom CSS design system, free fonts via @fontsource (OFL) |
| Backend | Python 3.11, FastAPI, Uvicorn, SQLite, background job queue |
| Media | FFmpeg 9 (libx264/NVENC, libass, loudnorm, sidechain compression), Pillow |
| AI / ML | faster-whisper (CTranslate2, CUDA int8), MediaPipe BlazeFace and Selfie Multiclass segmentation, Anthropic Claude API and OpenAI API (both optional) |
| Integrations | Pixabay API, Pexels API, yt-dlp, OpenTimelineIO (validation) |
| Desktop | Electron 45 (sandboxed renderer, narrow preload bridge), @electron/packager |

Size: about 4,400 lines of Python and about 7,200 lines of TypeScript/CSS.

Measured on a laptop with a GTX 1650 (4 GB), a Ryzen 5 3550H and 16 GB RAM, for a 100 s, 1080p video:

| Step | Time |
|---|---|
| Ingest + proxy + transcript | ~53 s |
| Finding 5 clips (local) | ~4 s |
| Rendering a 20 s 9:16 clip with captions, face tracking and B-roll (CPU x264) | ~17 s |

## Roadmap

- [x] Ingest, transcript, player and timeline
- [x] Auto-clips with virality score
- [x] Reframe and animated captions
- [x] Edit by text, timeline editing and XML export
- [x] Polish, music, B-roll, thumbnails and post copy
- [x] Desktop app (Electron)
- [x] Thumbnail editor with optional AI design (Claude or OpenAI)
- [x] Studio mode for editing one clip with wide tools
- [ ] Clip finding for gameplay and videos without speech (scene changes, audio peaks, motion)
- [ ] AI dubbing, post scheduler, team workspaces, channel automation
- [ ] Accounts and billing (SaaS)

## Changelog

Newest first. Each entry is a feature or fix that shipped.

### 2026-12-01

- **Sound effects.** A "Sound" effect type places a library sound at a moment, with volume and optional cut length. The library has 11 built-in sounds synthesised from scratch with numpy (whoosh, boom, bonk, pop, ding, boing, record scratch, shutter, sad trombone, ta-da, riser), so they carry no licence terms, plus the user's own files. Imports are loudness-matched and trimmed; Freesound file names are parsed for author, link and licence, and clips using CC BY sounds get a ready-made credit line for the post. The export mixes the sounds over voice and music (adelay, amix, limiter) on the edited timeline; cross-correlation of the rendered audio confirmed every sound lands at its planned time, including after text cuts.
- **Meme title bar and moment effects.** A "meme bar" title style puts the title on a white or black bar across the top for the whole clip, with emoji drawn as images under it, and the picture moves down below it. A new Effects tab adds zoom punch, camera shake, flash, freeze frame and black & white at chosen moments, and "Suggest effects" places them on the loudest audio onsets (hits, crashes, shouts). Effects never change the clip length, so captions, B-roll and CTA keep their timing. The export uses zoompan, eq, hue and a loop/overlay freeze; the preview uses the same envelopes in CSS.
- **Smarter caption emoji.** 118 emoji and about 940 keywords in English and Serbian / Bosnian / Croatian, with inflected word forms. When a caption mentions several things, the most specific topic wins over background words like time or days ("how much money a month" → 💰). Too-common filler words are ignored, short keys must match whole words ("pas" is not "pasta"), and an "amount" setting (fewer / normal / more) controls how often emoji appear. A test suite checks 29 sample sentences and renders every emoji; on the same transcripts, emoji now appear almost twice as often.
- **Fonts for the hook title and CTA.** They moved from FFmpeg `drawtext` (one font file, no fallback for the split Latin Extended files) to ASS. The engine wraps the lines itself by measuring the text in the chosen font, draws the box as a single vector rectangle and places lines at a fixed 1.25 em pitch, the same numbers the preview uses. Without that, libass would space lines by each font's own line height (2.5 em for Bungee). Measured: same line breaks in preview and MP4, line width 0.549 vs 0.548 of the frame. Also fixed a preview bug that capped the hook box at 50 % of the frame width instead of 84 %.
- **Caption fonts for the video.** The Look tab offers Segoe UI plus 17 bundled display fonts for burned-in captions, each shown in its own face. The engine converts the web app's WOFF font files to TTF for libass, which picks the Latin Extended file for Š Č Ć Đ Ž on its own. Every font is exported at the same em size, and the live preview now matches the export (measured: caption width 0.418 vs 0.417 of the frame, vertical centre 0.680 vs 0.676). Before, the preview was about 25% larger than the export.
- **13 more display fonts in the thumbnail editor** (Bungee, Bungee Shade, Titan One, Luckiest Guy, Dela Gothic One, Pacifico, Black Ops One, Rubik Mono One, Unbounded, Russo One, Rubik Glitch, Archivo Black, Lilita One), all free for commercial use. Serbian letters (Š Č Ć Đ Ž) are measured per font in the browser; fonts missing them are labelled in the picker and excluded from AI suggestions.

### 2026-11-30

- **Studio mode.** "Edit clip" opens one clip in a full editing view: framed preview on the left, a clip switcher on top, vertical tool tabs and a half-screen tool area. ↑ ↓ switch clips, Esc goes back, Space plays.
- **Thumbnail editor.** Layered canvas editor with person cut-out, text styles, shapes, emoji and logos; free auto-design with three variants; optional AI design with Claude or OpenAI; JPG/PNG download and "show in folder" in the desktop app.
- **OpenAI as an optional AI provider** next to Claude, with the model chosen from the ones the key can use.
- **Fix: face-follow framing in exports.** The export was offset in time by the clip's start, so the face could drift out of frame while the preview looked right. Fixed and covered by a frame-by-frame regression test.
- **Desktop app.** `StefClip.exe` starts and stops the engine and the UI by itself.

### 2026-11-29

- **First version:** import, transcript, auto-clips with virality score, reframe, animated captions, edit by text, timeline, XML export, polish, music, B-roll, thumbnails and post copy.

## How it was built

Solo project. I set the product direction, chose the features and tested the app. The implementation was written together with an AI pair programmer (Claude Code).

## Credits

The demo footage in the screenshots is from [Pixabay](https://pixabay.com) under the Pixabay Content License: [conte_public](https://pixabay.com/videos/id-204421/), [MuhammadAhmad10](https://pixabay.com/videos/id-349094/), [Burhanbutt](https://pixabay.com/videos/id-164381/), and B-roll by [Firmbee](https://pixabay.com/videos/id-88686/) and [klimkin](https://pixabay.com/videos/id-846/). The narration is synthetic (Windows TTS).

StefClip relies on FFmpeg, faster-whisper / CTranslate2, OpenAI Whisper models, MediaPipe, Pillow, FastAPI, Next.js, React and Electron, and on the fonts Anton, Bebas Neue, Montserrat, Bangers, Oswald, Bungee, Bungee Shade, Lilita One, Titan One, Dela Gothic One, Pacifico, Black Ops One, Rubik Mono One, Unbounded, Russo One, Rubik Glitch, Archivo Black (SIL OFL), Permanent Marker and Luckiest Guy (Apache 2.0). Thanks to their authors.

---

© StefClip. All rights reserved. The screenshots and text in this repository may not be reused without permission.
