# ![Chaptify logo](logo.png)

# Chaptify

Chaptify turns videos into **YouTube‑ready chapters, titles, descriptions, and SEO tags** so your uploads are easier to watch and easier to find.

## What it does

- Generates **chapters with timestamps** (starting at `0:00 Introduction`)
- Suggests **title options**
- Writes **short descriptions**
- Produces **comma‑separated SEO tags**

## Install

```bash
pip install chaptify
```

## Quick setup

```bash
chaptify init
```

You’ll be prompted for API keys and default model settings.

## Usage

```bash
chaptify aivideo.mp4
chaptify "https://www.youtube.com/watch?v=VIDEO_ID"
```

## Options

```bash
chaptify --help
```

## Run locally from source

```bash
git clone https://github.com/yourorg/chaptify.git
cd chaptify
pip install -e .
chaptify aivideo.mp4
```

