# V2T

[English](README.md) | [简体中文](README.zh-CN.md)

> A native macOS application for transcribing local video and audio with Whisper Large-V3.

V2T uses a persistent serial queue: drag in multiple files, reorder them, and let the application transcribe each item in sequence. Media files stay on the Mac and are never uploaded.

## Features

- **Whisper Large-V3** for Chinese, English, and automatic language detection.
- **Offline inference** with faster-whisper, CTranslate2, and CPU int8 quantization.
- **Four outputs per file**: plain text, SRT, WebVTT, and timestamped Markdown.
- **Native macOS app** with Dock integration, notifications, and automatic dark mode.
- **Persistent queue** with multi-file import, drag reordering, and recovery after restart.
- **Built-in playback** so completed segments can jump to their timestamp in the source media.

## Technology

| Layer | Technology |
| --- | --- |
| ASR model | [Whisper Large-V3](https://huggingface.co/openai/whisper-large-v3) |
| Inference | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and CTranslate2 |
| Media processing | ffmpeg and ffprobe |
| Desktop shell | [pywebview](https://pywebview.flowrl.com/) with WKWebView |
| Interface | Plain HTML, CSS, and JavaScript |
| Packaging | py2app |

## Requirements

- macOS
- Python 3.9 or newer
- ffmpeg
- Approximately 4 GB of memory while transcribing
- Approximately 3 GB of disk space for the Large-V3 model

## Installation

### 1. Install ffmpeg

```bash
brew install ffmpeg
```

### 2. Clone and set up Python

```bash
git clone https://github.com/realruian/v2t.git
cd v2t
bash setup.sh
```

The setup script creates `.venv` and installs faster-whisper and pywebview.

### 3. Download the model

V2T can download the model on first use. For users who prefer the `hf-mirror.com` mirror:

```bash
bash download_model.sh
```

The local model is stored under `models/large-v3/` and is detected automatically.

### 4. Build the application

```bash
bash build_app.sh
```

The default alias build is fast but depends on the repository and its virtual environment. Create a portable bundle with:

```bash
bash build_app.sh standalone
```

The app is written to `dist/V2T.app`.

## Usage

1. Drag one or more audio or video files into the window.
2. Choose a language or automatic detection and select an output directory.
3. Let the queue process each item in sequence.
4. Expand a completed item to play audio, jump between timestamped segments, copy text, or open exported files.

## Performance reference

On an Apple Silicon M4 Pro, one hour of audio typically takes about 5–15 minutes with CPU int8 inference. Actual time depends on the media, language, and machine.

## Output

```text
output_dir/
├── filename.txt
├── filename.srt
├── filename.vtt
└── filename.md
```

## Development

```bash
source .venv/bin/activate
python app.py

node --check web/app.js
python3 -c "import ast; ast.parse(open('app.py').read()); ast.parse(open('transcribe.py').read())"
```

## Repository layout

```text
app.py            pywebview application and JavaScript API bridge
transcribe.py     faster-whisper wrapper and output formatting
setup_app.py      py2app configuration
build_app.sh      alias and standalone packaging
setup.sh          virtual-environment setup
download_model.sh mirrored model download
web/              queue interface and state machine
```

## License

[MIT](LICENSE)
