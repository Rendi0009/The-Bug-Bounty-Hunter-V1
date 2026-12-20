# subgen — Speech to Subtitles & PDF Translation (Batman-Priv)

Source: https://github.com/Batman-Priv/subgen (Go, stdlib only, 0 stars, created 6 Dec 2026).
Clone: `~/workspace/tools/subgen/` (988 KB, ~6,100 lines Go). Red-flag check 7 Dec 2026 CLEAN:
no upload/POST code, no access to .ssh/passwd/keychain, no remote exec; downloads only
from GitHub, Hugging Face, Google Translate, jsdelivr, python.org, gyan.dev; the API key
goes only to the translation endpoint the user chooses.

NOT a bounty tool. It is a subtitle generator + translator, useful for the user's
content-creator work (subtitle videos) and for translating English PDFs (e.g. bounty
writeups) into Indonesian.

## What it does

- Turns any video/audio file into timed subtitles (SRT / VTT / TXT) or synced lyrics
  (LRC) via whisper.cpp — 101 spoken languages, auto-detection.
- Translates into 112 languages (incl. RTL: Persian, Arabic, Hebrew, Urdu), single,
  translated, or dual (original + translation on screen together).
- Translates text PDFs into a new, correctly typeset PDF (RTL shaping, bidi, fonts
  auto-downloaded). No OCR — scanned PDFs unsupported.
- Automatic setup: downloads/builds whisper.cpp, llama.cpp, speech models, fonts on
  first use; silence-aware chunking + parallel workers for long files; batch
  processing with globs; guided (interactive) mode with no arguments.

## Translation engines (`-engine`)

| Engine | Type | Notes |
| --- | --- | --- |
| `google` (default) | Online, free | Fast, zero setup |
| `api` | OpenAI-compatible AI model | Best quality; needs `SUBGEN_API_URL`, `SUBGEN_API_KEY`, `SUBGEN_API_MODEL` (OpenAI, Claude, Gemini free tier, DeepSeek, Groq, OpenRouter, Ollama/LM Studio local) |
| `local` | Offline TranslateGemma via llama.cpp | Private, ~55 languages; model size by RAM (12B ≥14 GB, 4B ≥6 GB) |
| `dict` | Offline Argos Translate pack | Light, weak hardware |

`-offline` = `local` if the device can run it, else `dict`.

## Install & use

```bash
go install github.com/Batman-Priv/subgen@latest   # needs Go 1.21+
# or from source:
git clone https://github.com/Batman-Priv/subgen.git && cd subgen && go build -o subgen .
subgen -setup            # one-time install of everything (ffmpeg, whisper.cpp, models)
subgen movie.mkv                              # subtitles in spoken language
subgen movie.mkv -l en -to id                 # English speech -> Indonesian subtitles
subgen movie.mkv -l en -to id -dual           # original + translation together
subgen song.mp3 -l en                         # lyrics (LRC)
subgen book.pdf -l en -to id                  # translate a PDF -> book.id.pdf
subgen *.mp4 -q best                          # batch, best quality
subgen -langs                                 # list all 112 languages
```

## Limits

- Needs Go 1.21+ to build; ffmpeg + ffprobe; whisper.cpp build needs git, cmake, C++
  compiler (Windows gets prebuilt binaries). Speech models download from Hugging Face.
- PDF translation needs Python 3 (reportlab, pdfminer.six auto-installed into a private venv).
- PDF output lacks OpenType shaping for Indic/Thai/Lao/Khmer/Myanmar/Tibetan/Sinhala
  (subtitles for these still work). Table layout in PDFs is not preserved.
- `local` engine is heavy (4B/12B model); on this VM prefer `google` or `api`.
