<h1 align="center">vidrecall</h1>

<p align="center">
  <a href="https://github.com/dulanjalisusima-jpg/vidrecall/stargazers"><img src="https://img.shields.io/github/stars/dulanjalisusima-jpg/vidrecall?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/dulanjalisusima-jpg/vidrecall/commits"><img src="https://img.shields.io/github/last-commit/dulanjalisusima-jpg/vidrecall" alt="Last commit"></a>
  <a href="https://github.com/dulanjalisusima-jpg/vidrecall/issues"><img src="https://img.shields.io/github/issues/dulanjalisusima-jpg/vidrecall" alt="Open issues"></a>
  <img src="https://img.shields.io/github/languages/top/dulanjalisusima-jpg/vidrecall" alt="Top language">
</p>

<p align="center">Semantic search over video footage: describe a moment in words or show an image, and get back a trimmed clip.</p>

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
  - [Initialize an API key](#initialize-an-api-key)
  - [Index footage](#index-footage)
  - [Search with text](#search-with-text)
  - [Search with an image](#search-with-an-image)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

vidrecall is a command-line tool for finding moments in video footage, such as dashcam recordings, without scrubbing through hours of files by hand. You type what you are looking for, and vidrecall returns the best-matching segments from your own videos and saves the top match as a short clip.

This repository mirrors the upstream project `ssrajadh/sentrysearch`. See [Provenance and credits](#provenance-and-credits) below.

## What it does

vidrecall splits your videos into overlapping chunks and turns each chunk into a vector embedding that represents the video content. The vectors are stored in a local ChromaDB database. When you search, your text query (or reference image) is embedded into the same vector space and compared against the stored video embeddings using cosine similarity. The top match is trimmed from the original file and saved as a clip.

Embeddings can come from one of several backends:

| Backend | Where it runs | Notes |
|---------|---------------|-------|
| Gemini (default) | Google Gemini Embedding API | Requires a Gemini API key |
| `qwen-cloud` | Alibaba DashScope | Requires `DASHSCOPE_API_KEY` in `.env` |
| `local` | Local Qwen3-VL model | No API key needed |
| `mlx` | Local Qwen3-VL through MLX | For Apple Silicon |

## Features

- **Natural-language search** over indexed video, returning ranked matches with timestamps and similarity scores.
- **Search by image** to find clips that look like a reference picture.
- **Automatic trimming** of the best match, or of the top N matches with `--save-top`.
- **Deduplication** of near-identical overlapping chunks, controlled by `--dedupe`.
- **Optional VLM reranking** of candidates with `--rerank`. If reranking cannot run, embedding-ranked results are kept.
- **Preprocessing** of chunks (downscaling and frame-rate reduction) before embedding, with options to turn it off.
- **Still-footage skipping**, so chunks with no visual change are not embedded unless `--no-skip-still` is set.
- **Rate limiting** for cloud APIs with `--rpm`.
- **Dry runs** with `--dry-run`, which previews chunk counts and estimated Gemini cost without API calls or file writes.
- **Tesla metadata overlay** support, implemented in `sentrysearch/overlay.py` and `sentrysearch/metadata.py`.
- **Local index** stored with ChromaDB, so no video data is uploaded to a vector service by the tool itself.

## Quick start / Installation

vidrecall requires **Python 3.11 or 3.12**, because PyTorch wheels do not yet support 3.13 or newer.

### 1. Install uv

**macOS/Linux:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**

```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 2. Clone and install

```bash
git clone https://github.com/dulanjalisusima-jpg/vidrecall.git
cd vidrecall
uv tool install .
```

If your default Python is newer than 3.12, install a managed Python and pin the tool install:

```bash
uv python install 3.12
uv tool install --python 3.12 .
```

### 3. Configure a backend

For the default Gemini backend, run the setup command and enter your API key:

```bash
sentrysearch init
```

This writes the key to `.env` and validates it with a test embedding. If you prefer, copy `.env.example` to `.env` and add the key manually.

You can skip this step if you use `--backend local`, `--backend mlx`, or `--backend qwen-cloud` with `DASHSCOPE_API_KEY` set in `.env`.

### 4. Index and search

```bash
sentrysearch index /path/to/footage
sentrysearch search "red truck running a stop sign"
```

ffmpeg is needed for chunking and trimming. If ffmpeg is not installed system-wide, the bundled `imageio-ffmpeg` is used automatically.

## Usage

The command-line entry point is `sentrysearch`.

### Initialize an API key

```bash
sentrysearch init
```

The command prompts for your Gemini API key, writes it to `.env`, and validates it. If a key already exists, you are asked whether to overwrite it.

### Index footage

```bash
sentrysearch index /path/to/video/footage
```

Useful options:

| Option | Purpose |
|--------|---------|
| `--chunk-duration 30` | Seconds per chunk |
| `--overlap 5` | Overlap in seconds between chunks |
| `--no-preprocess` | Send raw chunks without downscaling or frame-rate reduction |
| `--target-resolution 480` | Target height in pixels for preprocessing |
| `--target-fps 5` | Target frame rate for preprocessing |
| `--no-skip-still` | Embed chunks even when there is no visual change |
| `--rpm 10` | Cap requests per minute to the cloud API |
| `--backend local` | Use the local Qwen3-VL model instead of Gemini |
| `--backend mlx` | Use the local model through MLX on Apple Silicon |
| `--dry-run` | Preview chunk counts and estimated Gemini cost without API calls, model loading, or file writes |

To preview indexing without spending anything:

```bash
sentrysearch index /path/to/video/footage --dry-run
```

### Search with text

```bash
sentrysearch search "red truck running a stop sign"
```

Example output:

```text
  #1 [0.87] front_2024-01-15_14-30.mp4 @ 02:15-02:45
  #2 [0.74] left_2024-01-15_14-30.mp4 @ 02:10-02:40
  #3 [0.61] front_2024-01-20_09-15.mp4 @ 00:30-01:00

Saved clip: ./match_front_2024-01-15_14-30_02m15s-02m45s.mp4
```

If the best score is below the confidence threshold (0.41 by default, or 0.35 with `--backend mlx`), you are prompted before trimming. With `--no-trim`, low-confidence results are shown with a note instead.

Common options:

- `--results N` sets how many results to return.
- `--output-dir DIR` sets where clips are saved.
- `--no-trim` skips auto-trimming.
- `--threshold 0.5` adjusts the confidence cutoff.
- `--save-top N` saves the top N clips instead of only the best one.
- `--dedupe VALUE` sets the cosine similarity ceiling for dropping near-duplicate results. The default is `0.9`; use `1` to keep every result.
- `--rerank` asks a VLM to re-rank candidates before trimming.

Examples:

```bash
# Save the top 5 clips, dropping only near-identical chunks
sentrysearch search "red truck" --save-top 5 --dedupe 0.95

# Re-rank the top 10 embedding matches with a VLM before trimming
sentrysearch search "pedestrian crossing behind the car" --rerank --results 10
```

The backend and model are detected from the index, so `--backend` and `--model` only need to be passed to override them.

### Search with an image

Use a reference image as the query when describing the scene in words is awkward:

```bash
sentrysearch img ~/Downloads/image.jpg
```

```text
  #1 [0.72] 2026-03-12_10-44-17-left_repeater.mp4 @ 00:00-00:30
  #2 [0.69] 2026-03-12_10-44-17-left_repeater.mp4 @ 00:25-00:55
  #3 [0.67] 2026-02-12_20-02-15-front.mp4 @ 00:00-00:18

Saved clip: ./match_2026-03-12_10-44-17-left_repeater_00m00s-00m30s.mp4
```

The image is embedded into the same vector space as the indexed chunks and ranked by cosine similarity. Image search accepts the same `--results`, `--threshold`, `--save-top`, and `--dedupe` options as text search.

## Configuration

Settings are read from a `.env` file in the project directory. The documented keys are:

| Variable | Used by | Purpose |
|----------|---------|---------|
| Gemini API key | Default backend | Set by `sentrysearch init`, or copied from `.env.example` |
| `DASHSCOPE_API_KEY` | `--backend qwen-cloud` | Alibaba DashScope API key |

Start from the template:

```bash
cp .env.example .env
```

See [.env.example](.env.example) for the full list of variables the template defines.

## Project structure

```text
vidrecall/
├── sentrysearch/          # Package: CLI, embedders, rerankers, store, trimmer, overlay
├── benchmarks/            # Accuracy evaluation script
├── tests/                 # Test suite and fixtures
├── docs/                  # Skill documentation and Tesla overlay example image
├── .github/               # Issue templates and CI workflow
├── pyproject.toml         # Package metadata and dependencies
└── uv.lock                # Locked dependency versions
```

Key modules:

- [sentrysearch/cli.py](sentrysearch/cli.py): command-line interface
- [sentrysearch/chunker.py](sentrysearch/chunker.py): splits videos into overlapping chunks
- [sentrysearch/embedder.py](sentrysearch/embedder.py) and [sentrysearch/base_embedder.py](sentrysearch/base_embedder.py): embedding interface
- [sentrysearch/gemini_embedder.py](sentrysearch/gemini_embedder.py), [sentrysearch/qwen_cloud_embedder.py](sentrysearch/qwen_cloud_embedder.py), [sentrysearch/local_embedder.py](sentrysearch/local_embedder.py), [sentrysearch/mlx_embedder.py](sentrysearch/mlx_embedder.py): backend implementations
- [sentrysearch/store.py](sentrysearch/store.py): vector storage
- [sentrysearch/search.py](sentrysearch/search.py): search logic
- [sentrysearch/reranker.py](sentrysearch/reranker.py): reranking interface
- [sentrysearch/trimmer.py](sentrysearch/trimmer.py): clip trimming
- [sentrysearch/overlay.py](sentrysearch/overlay.py) and [sentrysearch/metadata.py](sentrysearch/metadata.py): Tesla metadata overlay

<details>
<summary>Full list of tracked files</summary>

- `.env.example`
- `.github/ISSUE_TEMPLATE/bug_report.md`
- `.github/ISSUE_TEMPLATE/feature_request.md`
- `.github/workflows/ci.
