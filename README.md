# Live Multilingual Subtitle Studio

Live Multilingual Subtitle Studio is a Windows-first application for generating
real-time subtitles from system/loopback audio, with support for English,
Hindi, and Kannada transcription and translation. It also includes an offline
audio/video pipeline that exports SRT, WebVTT, or plain-text subtitles.

The project supports two deployment modes:

- **Shared mode:** Windows laptops capture and display audio locally while a
  team server performs ASR and translation over WebSocket.
- **Local mode:** the desktop application runs ASR and translation directly on
  the host machine.

## Key Features

- Windows WASAPI loopback capture from system audio
- Frameless, transparent, configurable desktop subtitle overlay
- PyQt6 control center with live audio meter and subtitle preview
- Faster-Whisper ASR for English and multilingual transcription
- AI4Bharat IndicConformer support for Hindi and Kannada
- Silero VAD-based speech segmentation
- IndicTrans2 translation for English, Hindi, and Kannada
- GPU-to-ONNX translation fallback
- Per-client pipelines in shared mode
- Offline batch processing for MP4, MKV, MOV, AVI, WebM, MP3, WAV, M4A,
  FLAC, and OGG media
- SRT, WebVTT, and TXT subtitle output
- Optional local LLM correction behind the
  `ASYNC_LLM_CORRECTION_ENABLED` feature flag

## Screenshots

| Control Center | Live Overlay |
| --- | --- |
| ![Control Center](figures/snapshot_control_center.png) | ![Live overlay](figures/snapshot_live_video_hud.png) |

| Settings | System Architecture |
| --- | --- |
| ![Settings](figures/snapshot_settings_dialog.png) | ![Architecture](figures/System_Design_Architecture_Master.png) |

## Architecture

```text
                         Windows Desktop
                    WASAPI loopback capture
                               |
                               v
                      Audio preprocessor
                               |
                               v
                   Silero VAD + segmenter
                               |
                  +------------+------------+
                  |                         |
                  v                         v
             Local ASR                  WebSocket client
                  |                         |
                  v                         v
         Faster-Whisper /           Translation proxy :8765
         IndicConformer                      |
                  |                         v
                  |                   ASR bridge :8766
                  |                         |
                  +-----------+-------------+
                              v
                    Translation / overlay
```

In shared mode, the client streams PCM audio to the proxy, which forwards it to
the ASR bridge. Each connected client receives a separate ASR pipeline and
subtitles are routed only to that client. The bridge never opens a WASAPI
device on the server.

## Requirements

### Windows client

- Windows 10 or 11
- Python 3.10-3.12
- PyQt6
- `pyaudiowpatch` for WASAPI loopback capture
- FFmpeg and FFprobe for offline media processing
- NVIDIA GPU and CUDA optional for local GPU acceleration

### Shared server

- Python 3.10-3.13
- CPU or NVIDIA GPU
- Network access to the Hugging Face model repositories
- Python dependencies from `backend/requirements.txt`

Install FFmpeg from a package manager or a portable distribution and make sure
`ffmpeg.exe` and `ffprobe.exe` are available on `PATH`.

## Installation

Create and activate a virtual environment:

```powershell
cd "C:\My Projects\subtitlesssss\subtitlesssss"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Copy and customize the environment file:

```powershell
Copy-Item .env.example .env
```

The default `.env.example` is configured for shared mode:

```ini
ASR_MODE=shared
REMOTE_ASR_URL=ws://shared-ml-server.local:8765
MODEL_NAME=base
OMP_NUM_THREADS=4
MKL_NUM_THREADS=4
PYTHONUNBUFFERED=1
HF_HOME=./models
```

Settings are persisted separately in the operating-system user configuration
directory, normally under `APPDATA\LiveSubtitlePC\settings.json` on Windows.

## Running the Desktop Application

List available Windows loopback devices:

```powershell
python main_app.py --list-devices
```

Launch the Control Center:

```powershell
python main_app.py
```

Launch directly in shared mode:

```powershell
python main_app.py --shared --remote-url ws://<server-ip>:8765
```

Launch directly in local mode:

```powershell
python main_app.py --mode local --model base
```

Useful CLI options:

```text
--list-devices             List WASAPI loopback devices
-i, --device INDEX         Select a loopback device
--model NAME               ASR model size or identifier
--indic-lang hi|kn         Enable Indic transcription
-l, --language CODE        Spoken language hint
--mode shared|local        Select inference mode
--remote-url WS_URL        Shared server WebSocket URL
--shared                   Shortcut for shared mode
--start                    Start capture immediately
--no-gui                   Run without the Control Center window
--font-size small|medium|large
--position bottom|middle|top
```

## Shared Server

Install the server dependencies:

```powershell
python -m pip install -r backend\requirements.txt
```

Start the ASR bridge:

```powershell
python backend\app_bridge.py --host 0.0.0.0 --port 8766 --model lazy
```

Start the translation proxy in a second terminal:

```powershell
python translation_proxy.py
```

The proxy listens on port `8765` by default and forwards to
`ws://127.0.0.1:8766`. Configure them with:

```ini
PROXY_PORT=8765
UPSTREAM_URL=ws://127.0.0.1:8766
```

Clients should connect to:

```text
ws://<server-ip>:8765
```

For a public relay, a tool such as `ngrok` can expose the proxy port. Public
tunnels must be protected with an appropriate authentication or allowlist
policy.

## Offline Batch Subtitles

Generate SRT subtitles from a media file:

```powershell
python make_subs.py "samples\hindi_video.mp4" "output.srt" srt hi small cpu hi
```

Argument order:

```text
python make_subs.py <input_file> [output_path] [format] [spoken_language] [model_size] [device] [target_language]
```

Examples:

```powershell
# English video, English subtitles
python make_subs.py "video.mp4" "video.srt" srt en small cpu en

# English video, Hindi subtitles
python make_subs.py "video.mp4" "video.hi.srt" srt en small cpu hi

# Hindi video, Kannada subtitles
python make_subs.py "video.mp4" "video.ka.vtt" vtt hi small cpu kn

# Let faster-whisper detect the spoken language
python make_subs.py "video.mp4" "video.txt" txt auto small cpu en
```

Supported input extensions are MP4, MKV, MOV, AVI, WebM, MP3, WAV, M4A, FLAC,
and OGG. Supported output formats are SRT, VTT, and TXT.

## Language Routing

The interface separates the spoken language from the subtitle target:

| Spoken audio | Subtitle target | ASR behavior |
| --- | --- | --- |
| English | English | Faster-Whisper transcription |
| English | Hindi/Kannada | Faster-Whisper, then IndicTrans2 |
| Hindi/Kannada | English | IndicConformer, then IndicTrans2 |
| Hindi | Kannada | IndicConformer, then IndicTrans2 |

For auto-detected spoken audio with a translated target, the control panel
assumes English until an explicit source language is selected.

## Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `ASR_MODE` | `shared` | Desktop mode: `shared` or `local` |
| `REMOTE_ASR_URL` | `ws://localhost:8765` | Shared server WebSocket URL |
| `MODEL_NAME` | `base` | Default desktop ASR model |
| `ASR_DEVICE` | Auto-detected | Local ASR device: `cpu` or `cuda` |
| `ASR_COMPUTE_TYPE` | CPU: `int8`, GPU: `float16` | Faster-Whisper compute type |
| `HF_HOME` | `./models` | Hugging Face model cache |
| `HF_TOKEN` | Not set | Token for gated Hugging Face models |
| `LLM_MODEL_PATH` | Not set | GGUF model used for optional LLM correction |
| `ASYNC_LLM_CORRECTION_ENABLED` | `false` | Enables optional local LLM correction |
| `LIVE_SUBTITLE_SETTINGS` | Not set | Overrides the settings JSON path |
| `HOST` | `0.0.0.0` | ASR bridge bind host |
| `PORT` | `8766` | ASR bridge port |
| `PROXY_PORT` | `8765` | Translation proxy port |
| `UPSTREAM_URL` | `ws://127.0.0.1:8766` | Proxy upstream ASR bridge |
| `TRANSLATOR_BACKEND` | `torch1b` | Preferred translator: `torch1b` or `onnx` |
| `MAX_RESIDENT_MODELS` | `2` | Maximum cached translation models |
| `FORCE_TGT` | Not set | Forces a proxy target language for testing |

## Tests

The project includes offline unit tests that mock model downloads and heavy
inference where necessary.

```powershell
python -m unittest -v test_english_hindi
python -m unittest -v test_proxy_mocked
python -m unittest -v test_pipeline_complete
python -m unittest discover -v
```

Check Python syntax across the application and backend:

```powershell
python -m compileall -q backend app main_app.py batch_pipeline.py make_subs.py subtitle_formatter.py subtitle_translation.py translation_proxy.py translator_live.py translator_gpu.py core_engine.py
```

GitHub Actions runs the syntax check in `.github/workflows/ci.yml`.

## Project Structure

```text
app/                       PyQt6/Windows desktop UI and capture
backend/app_bridge.py      Per-client WebSocket ASR bridge
backend/asr/               ASR engines, streaming, and NLP
backend/vad/               Silero VAD and audio segmentation
figures/                   Architecture diagrams and screenshots
samples/                   Example media and subtitle files
main_app.py                Desktop application entry point
make_subs.py               Offline subtitle CLI
batch_pipeline.py          File-to-subtitle pipeline
core_engine.py             Faster-Whisper and Indic ASR wrapper
indic_backend.py           IndicConformer ASR backend
translation_proxy.py       WebSocket translation proxy
translator_gpu.py          PyTorch IndicTrans2 backend
translator_live.py         ONNX IndicTrans2 backend
subtitle_translation.py    Shared live/batch translation helper
subtitle_formatter.py      SRT, VTT, and TXT formatting
Me1.ipynb                  Colab/server workflow notebook
```

## Additional Documentation

- [Team setup guide](TEAM_SETUP_GUIDE.md)
- [System requirements](requirements.md)
- [System design architecture](SYSTEM_DESIGN_ARCHITECTURE.md)
- [Project report documentation](PROJECT_REPORT_DOCUMENTATION.md)
- [Chapter 6-8 report](CHAPTER_6_7_8_REPORT.md)
- [Chapter 9 snapshot report](CHAPTER_9_SNAPSHOTS.md)
