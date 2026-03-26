---
name: shorts
description: "Converts a YouTube video into three vertical short-form clips (9:16, 30–60s each) with Korean subtitles by downloading via yt-dlp, selecting highlights with the video_analyzer sub-agent, cropping with FFmpeg, and overlaying styled captions. Use when creating YouTube Shorts from an existing video URL, extracting highlight clips, or batch-producing short-form vertical content with subtitles."
---

# /shorts

Takes a YouTube URL and produces three subtitle-overlaid vertical Shorts clips in `shorts_final/`.

## Workflow

1. **Download video** — fetch the best ≤1080p MP4 and auto-subtitles (Korean/English SRT) with `yt-dlp` into `output/`.

```bash
yt-dlp -f "bestvideo[height<=1080]+bestaudio/best[height<=1080]" \
  --merge-output-format mp4 \
  --write-auto-sub --sub-lang ko,en \
  --convert-subs srt \
  -o "output/%(title)s.%(ext)s" \
  "<URL>"
```

2. **Verify subtitles** — check `output/` for `.srt` files. If none exist, generate with Whisper.

3. **Select highlights** — pass the SRT to the `video_analyzer.md` sub-agent, which returns three 30–60 s highlight segments with timestamps, rationale, and suggested titles. See [video_analyzer.md](video_analyzer.md) for selection criteria.

4. **Extract vertical clips** — for each highlight, crop to 9:16 (1080×1920) with FFmpeg:

```bash
ffmpeg -i "input.mp4" -ss <start> -t <duration> \
  -vf "crop=ih*9/16:ih,scale=1080:1920" \
  -c:v libx264 -c:a aac \
  "output_clip.mp4"
```

5. **Overlay subtitles** — burn styled captions onto each clip:

```bash
ffmpeg -i "clip.mp4" \
  -vf "subtitles=subtitle.srt:force_style='FontSize=74,PrimaryColour=&HFFFFFF,Alignment=2,MarginV=100'" \
  -c:v libx264 -c:a copy \
  "shorts_final/short_<N>.mp4"
```

## Caption Style

| Element | Position | Color | Size | Weight |
|---------|----------|-------|------|--------|
| Title | Top | Yellow (#FFFF00) | 100 pt | Bold |
| Body | Bottom | White (#FFFFFF) | 74 pt | Regular |

## Requirements

- `yt-dlp` — video and subtitle download
- `ffmpeg` — crop, scale, and subtitle burn-in

## Constraints

- Each clip must be 30–60 seconds long.
- Verify that the centre-crop keeps the main subject visible.
- Subtitles must remain legible on mobile screens.
