<p align="center">
  <img src="docs/icon.png" width="96" alt="StefClip logo" />
</p>

<h1 align="center">StefClip</h1>

<p align="center">
  <b>AI studio that turns long videos into short, vertical, captioned clips, running locally on a gaming laptop.</b><br/>
  Python · FastAPI · FFmpeg · faster-whisper · MediaPipe · Next.js · React · TypeScript · Electron · Claude API
</p>

<p align="center">
  <img src="docs/02_editor.jpg" alt="StefClip editor: framed 9:16 preview with hook title, clip list with virality scores, timeline with words and waveform" />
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
| **Animated captions** | Word-by-word highlight in four styles, colour emoji, and burned-in hook title and CTA |
| **Edit by text** | Delete words in the transcript to cut the video. One-click *remove filler words* and *shorten pauses*. The preview skips the cuts live |
| **Timeline** | Zoomable timeline with words, clip ranges, trim handles that snap to word boundaries, and the waveform |
| **Pro export** | MP4 (H.264 / AAC), per-clip `.srt`, and FCP7 XML for Premiere Pro / DaVinci Resolve with all cuts and markers |
| **Polish** | Voice cleanup and loudness normalisation to −14 LUFS, auto colour, and background music that ducks while someone speaks |
| **B-roll** | Stock footage suggestions from Pixabay and Pexels (with author credits), or the user's own footage library |
| **Thumbnails + post copy** | Best frames ranked by sharpness, exposure and face, rendered as 16:9 and 9:16 thumbnails with text, plus a description and hashtags |
| **Desktop app** | Electron `.exe` that starts and stops the backend itself, with a single-instance lock and a splash screen |
| **Bilingual UI** | Serbian and English |

## Screenshots

| | |
|---|---|
| ![Home](docs/01_home.jpg) | ![Edit by text](docs/03_edit_by_text.jpg) |
| **Home:** upload a file (chunked) or import from a link | **Edit by text:** delete words to cut, shorten pauses, export SRT/XML |
| ![Look](docs/04_look.jpg) | ![B-roll](docs/05_broll.jpg) |
| **Look:** format, face-follow framing, caption style and position, audio/colour polish | **B-roll:** stock footage over the speaker, per moment, from Pixabay/Pexels or your own files |
| ![Post](docs/06_post.jpg) | ![Transcript](docs/07_transcript.jpg) |
| **Post:** description, hashtags, thumbnail candidates | **Transcript:** follows playback, searchable, `.srt` download |

**Exported clip (frames from the rendered 9:16 MP4):** hook title, word-pop captions, face-follow crop and a B-roll insert.

![Exported frames](docs/export_frames.jpg)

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
        MP["MediaPipe BlazeFace<br/>face track → camera path"]
        PIL["Pillow<br/>emoji, thumbnails"]
    end

    subgraph External["Optional external services (user's own keys)"]
        CL["Claude API<br/>clip picking, B-roll, post copy"]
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
- **Captions.** Word-pop captions are generated as ASS subtitles (libass, custom fonts dir). Colour emoji are rendered separately with Pillow and overlaid, because libass cannot draw colour glyphs.
- **Robust FFmpeg orchestration.** Filter graphs are passed as files, stderr is drained on a separate thread (this fixed a pipe-buffer deadlock), and encoding falls back from NVENC to libx264 when the GPU driver is too old.
- **NLE interchange.** FCP7 `xmeml` timelines with cuts, Hook/CTA markers and SRT are validated against OpenTimelineIO.
- **LLM integration.** Claude is called through the official SDK with streaming, structured JSON-schema output and adaptive thinking. Every AI feature has a deterministic local fallback.
- **Desktop shell.** Electron starts the Python engine and the production Next.js server (on Electron's bundled Node) as hidden child processes. It health-checks both, reuses servers that are already running, and kills the whole process tree (FFmpeg, Whisper) on exit.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript 5.9, custom CSS design system |
| Backend | Python 3.11, FastAPI, Uvicorn, SQLite, background job queue |
| Media | FFmpeg 9 (libx264/NVENC, libass, loudnorm, sidechain compression), Pillow |
| AI / ML | faster-whisper (CTranslate2, CUDA int8), MediaPipe BlazeFace, Anthropic Claude API (optional) |
| Integrations | Pixabay API, Pexels API, yt-dlp, OpenTimelineIO (validation) |
| Desktop | Electron 45, @electron/packager |

Size: about 3,900 lines of Python and about 5,000 lines of TypeScript/CSS.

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
- [ ] AI dubbing, post scheduler, team workspaces, channel automation
- [ ] Accounts and billing (SaaS)

## How it was built

Solo project. I set the product direction, chose the features and tested the app. The implementation was written together with an AI pair programmer (Claude Code).

## Credits

The demo footage in the screenshots is from [Pixabay](https://pixabay.com) under the Pixabay Content License: [conte_public](https://pixabay.com/videos/id-204421/), [MuhammadAhmad10](https://pixabay.com/videos/id-349094/), [Burhanbutt](https://pixabay.com/videos/id-164381/), and B-roll by [Firmbee](https://pixabay.com/videos/id-88686/) and [klimkin](https://pixabay.com/videos/id-846/). The narration is synthetic (Windows TTS).

StefClip relies on FFmpeg, faster-whisper / CTranslate2, OpenAI Whisper models, MediaPipe, Pillow, FastAPI, Next.js, React and Electron. Thanks to their authors.

---

© StefClip. All rights reserved. The screenshots and text in this repository may not be reused without permission.
