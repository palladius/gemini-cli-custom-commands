---
name: musicgen-lyria3
description: >-
  Generate 30-second music clips (default) or 2-3 minute full songs with the Lyria 3.5 model family
  from Google GenAI. Supports creating music with lyrics, vocals, and specific genres from text
  prompts. Automatically embeds rich ID3v2.3 tags (lyrics in USLT/COMM, default Drake Riccardo meme
  artist avatar, album, metadata) and saves matching lyrics (.txt) in the same directory.
metadata:
  version: 0.2.0
  changelog: "references/CHANGELOG.md"
compatibility: Gemini CLI
---

# Musicgen Lyria 3.5

## Overview

Generate 30-second clips or full-length songs with Google's Lyria 3.5 family via the Gemini Interactions API (44.1 kHz stereo audio, structural coherence, vocals, and lyrics).

All generated MP3s automatically receive:
- 📜 **Embedded Lyrics**: Stored in standard `USLT` (Unsynchronized Lyrics) and mirrored in `COMM` (Comment) for 100% player/device compatibility.
- 👤 **Default Artist Avatar**: Incorporates the official **Drake Riccardo Meme Clean NO** (`assets/drake_riccardo_artist_default.png`) as Artist Picture (`APIC` Type 8).
- 🏷️ **ID3v2.3 Metadata**: Artist (`Riccardo C feat. Google Lyria 3`), Title, Album, Year, and `TXXX:AI_TOOL`.
- 📝 **Sidecar Text File**: Matching `<output>.txt` saved alongside the `.mp3`.

## Models & Scripts

| Model | Model ID | Best for | Duration | Bundled Script |
| :--- | :--- | :--- | :--- | :--- |
| **Lyria 3 Clip** | `lyria-3-clip-preview` | Short clips, loops, previews | ⏱️ 30s | `scripts/musicgen-lyria3-30sec.py` (Default) |
| **Lyria 3.5** | `lyria-3.5` | Full songs (verses, choruses, bridges) | 🎵 2–3 min | `scripts/musicgen-lyria3-2min.py` |

- `scripts/musicgen-lyria3-list.py`: List available audio/music models.
- `scripts/analyze_meter_timeline.py`: DSP Musical Meter & Time-Signature Autocorrelation Analyzer (`4/4` vs `3/4-6/8` vs `5/8` vs `7/8`) + Interactive Multitrack HTML DAW Generator.

## Storage & Tagging Rules

- Output audio is saved as `<output_path>.mp3`.
- **MANDATORY**: Lyrics and metadata MUST ALWAYS be saved in the **exact same folder** as the audio file with the **exact same base name** (e.g., `assets/song_v2.mp3` ➔ `assets/song_v2.txt`).
- **Tagging Flags**:
  - `--title "My Custom Song Title"` (defaults to filename without underscores)
  - `--artist "Riccardo C feat. Google Lyria 3"` (default)
  - `--album "My Album Name"`
  - `--cover "path/to/cover.png"` (embeds as Front Cover Type 3)
  - `--artist-image "path/to/artist.png"` (defaults to Drake Riccardo Clean NO meme)

## Example Usage

```bash
# 30-sec clip with auto ID3 & embedded lyrics (Default)
uv run scripts/musicgen-lyria3-30sec.py -o "assets/music/clip" -p "A synth-pop song: 'Electrified, living for the night.'"

# Full song with Lyria 3.5 and custom album/cover
uv run scripts/musicgen-lyria3-2min.py -o "assets/music/song" --cover "assets/images/cover.png" -p "An energetic pop-rock anthem: 'Full lyrics here...'"

# Tokenize musical time signatures (4/4, 3/4, 5/8, 7/8) & build an Interactive Multitrack HTML DAW
python3 scripts/analyze_meter_timeline.py --mp3 "assets/music/song.mp3" --title "My Prog Song"
```

## Musical Meter & Interactive Multitrack HTML DAW (`analyze_meter_timeline.py`)

When the user asks whether an AI-generated track actually obeys odd time signatures (`5/8`, `7/8`, `13/8`) vs. binary/ternary (`4/4`, `3/4`, `6/8`), or wants a clickable multitrack timeline visualization of meter transitions:

1. Run `python3 scripts/analyze_meter_timeline.py --mp3 <path/to/song.mp3>` (or run `--help` / inspect the top-of-file docstring `head -n 75 scripts/analyze_meter_timeline.py` for full DSP architecture details).
2. The script automatically extracts a 50 Hz Onset Flux envelope, separates 3 IIR frequency stems (`🥁 Bass & Drums < 260 Hz`, `🎹🎤 Mellotron/Organ/Vocals 260–2800 Hz`, `🎸 12-String/Hi-Hats > 2.8 kHz`), computes sliding-window harmonic autocorrelation across `4/4`, `3/4 (6/8)`, `5/8`, and `7/8`, aligns `.srt` subtitles, and outputs:
   - `<basename>_meter.json`: Tokenized per-second meter probabilities and transition blocks.
   - `<basename>_meter_player.html`: Self-contained interactive HTML DAW with embedded audio, click-to-jump transition pills (`Pre-Roll -2s`), real-time WebAudio BiquadFilter `Solo/Mute` per stem, and a synthesized live smart metronome (`1046 Hz` downbeat + `523 Hz` subdivisions).

## Italian Phonetic Guidelines

AI singing models mispronounce unaccented Italian words. Always use explicit accents or spacing inline: `Nicòla` (not `Nicola`), `Mòdena`, `Dàvide`, `Cacio Cavallo` (spaced), `mattacchióne`, `energìa` (not `energià`), `tecnologìa`, `fantasìa`.

## Karaoke & Subtitles (.srt / .lrc)

If the user asks for synchronized lyrics, teleprompter slides, or subtitles (`.srt` / `.lrc`) for karaoke, use Whisper via `uv` to align the audio to lyrics. For the step-by-step procedure, read [references/karaoke_timeline_alignment.md](references/karaoke_timeline_alignment.md).

### Standalone Karaoke HTML Generation

When generating a karaoke HTML page from the aligned timestamps:

1. **Audio source**: Always use the **battezzata** (chosen-one) version of the mp3, NOT a random version. Check for symlinks named `chosen-one-long.mp3` / `chosen-one-short.mp3`.
2. **Scrubbing progress bar**: The karaoke HTML MUST include a clickable progress bar at the bottom of the page for REW/FF (rewind/fast-forward). Users must be able to click anywhere on the bar to jump to that position in the song. Also support Arrow Left/Right keys for 5-second jumps.
3. **Lyrics text**: Use the lyrics from the `.txt` sidecar file of the chosen mp3, NOT from Whisper transcription (which garbles sung Italian). Whisper is only for timestamp alignment.
4. **No broken fallback sources**: Only include one `<source>` tag pointing to the verified mp3. Do NOT add fallback `<source>` tags pointing to symlinks that may break in different serving contexts.
5. **No `crossorigin` attribute**: When serving from Python SimpleHTTPServer or similar local servers without CORS headers, do NOT add `crossorigin="anonymous"` to the `<audio>` tag.

## Documentation & Sources

- **Official Google AI Music Generation Docs**: [https://ai.google.dev/gemini-api/docs/music-generation](https://ai.google.dev/gemini-api/docs/music-generation)

