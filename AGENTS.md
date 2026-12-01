# AGENTS.md — ytextract

Guidance for coding agents working in `Josh-XT/ytextract`.

## Repository Overview

`ytextract` is a Python (`>=3.7`) library, CLI tool, and FastAPI proxy/caching server for extracting metadata, captions, and progressive/DASH streams from YouTube videos. Packaging is configured via `setup.py` (currently `0.0.4`, console script `ytextract = ytextract.cli:main`) and `MANIFEST.in`.

## Architecture & Module Layout

All package code lives under `ytextract/`:

- `ytextract/__init__.py` — Public package exports: `YouTube`, `Stream`, `Caption`, `StreamQuery`, `CaptionQuery`, `InnerTube`, download helpers (`download_video` / alias `download`, `download_videos_from_channels`, `download_videos_from_list`, `download_captions`, `get_videos_from_channel`), and lazy-imported server controls (`start_server`, `stop_server`, `server_status`). Resolves `__version__` via `importlib.metadata.version("ytextract")` (fallback `"0.0.1"`).
- `ytextract/__main__.py` — Core `YouTube` class: fetches watch/embed HTML, InnerTube player responses, signature JS caching (`ytextract.__js__` / `ytextract.__js_url__`), age-gate fallback (`ANDROID_EMBED` and `_default_clients`), playability validation (`check_availability`, `raise_for_player_response`), stream/caption properties, and progress/completion callbacks via `Monostate`.
- `ytextract/innertube.py` — YouTube InnerTube API client (`InnerTube`, `_default_clients`) and optional OAuth token handling.
- `ytextract/extract.py`, `ytextract/cipher.py`, `ytextract/parser.py`, `ytextract/itags.py` — HTML/JSON parsing, stream descrambling, JS signature deciphering, and YouTube itag mapping.
- `ytextract/streams.py`, `ytextract/captions.py`, `ytextract/query.py`, `ytextract/metadata.py`, `ytextract/monostate.py`, `ytextract/request.py`, `ytextract/helpers.py`, `ytextract/exceptions.py` — Stream download/query objects, `.srt`/JSON caption conversion, HTTP request utilities, proxy helpers, and public exception hierarchy (`YtextractError`, `VideoUnavailable`, `VideoPrivate`, `AgeRestrictedError`, `MembersOnly`, `LiveStreamError`, `RecordingUnavailable`, `ExtractError`, etc.).
- `ytextract/download_helper.py` — High-level helpers saving videos/transcripts into `./videos/` and captions into `./captions/`. Note that `get_videos_from_channel()` uses headless Chrome via `selenium` + `webdriver-manager`.
- `ytextract/cli.py` — `argparse` CLI entrypoint (`ytextract`):
  - `ytextract <url>` — download highest-resolution video (+ captions if available)
  - `ytextract --captions <url>` / `-c` — download captions only
  - `ytextract --file <path>` / `-f` — batch download URLs from a text file
  - `ytextract --channels <ch1> [<ch2> ...]` — scrape and download channel videos
  - `ytextract --server {start|stop|status} [--host 0.0.0.0] [--port 8765] [--daemon]` — control the FastAPI server
- `ytextract/server.py` — FastAPI + Uvicorn server (`app`) managing PID state at `~/.ytextract_server.pid` and serving cached MP4s from `./videos/`:
  - `GET /`, `GET /health`
  - `GET /watch?v={video_id}&language={lang}` — streams cached MP4 (1 MB chunks) or downloads on demand
  - `POST /download/video`, `POST /download/captions`, `POST /download/file`, `POST /download/channels`

## Dependencies & Packaging

`setup.py` declares runtime dependencies: `selenium`, `webdriver-manager`, `fastapi`, `uvicorn`, `pydantic`.
- Keep server imports lazy in `ytextract/__init__.py` and `ytextract/cli.py` so importing core extraction helpers does not eagerly start FastAPI/Uvicorn.
- Note that `MANIFEST.in` currently contains `include *` — avoid committing stray local build artifacts, `.mp4` downloads, or temporary files to the repo root.
- Update `__version__` in `setup.py` when preparing a release.

## Testing & Verification

There is currently no automated test suite directory in this repository. Before opening a PR:

- Syntax-check all Python files:
  ```bash
  python3 -m py_compile ytextract/*.py setup.py
  ```
- Verify CLI argument parsing / help (offline, no network calls):
  ```bash
  python3 -m ytextract.cli --help
  ```
- When testing extraction or download changes against live YouTube endpoints, keep network tests manual and do not commit downloaded `videos/` or `captions/` directories.

## Release & PyPI Publishing

- `.github/workflows/pypi-publish.yml` triggers on `release: types: [created]` (note: `created`, not only `published`).
- Runs on `ubuntu-latest` with Python 3.11, builds sdist and wheel via `python -m build`, and uploads `dist/*` using `python -m twine upload dist/*` with `secrets.PYPI_API_TOKEN`.
