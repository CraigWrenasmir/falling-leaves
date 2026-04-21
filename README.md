# FALLING — overlay sandpit

A browser-based tool for designing falling-particle overlays (autumn leaves, geometric shapes, ASCII, pixel sprites) with retro computer-art effects, then exporting them as transparent video to composite over your own footage.

**Live tool:** https://craigwrenasmir.github.io/falling-leaves/

![FALLING preview](preview.png)

## What it does

- Design the look in the browser — shapes, palettes, motion, CRT effects
- Record the canvas as a WebM with transparent alpha channel
- Composite over your own video with a single `ffmpeg` command (supplied by the tool)
- Seamless-loop mode so a short clip tiles cleanly across a long video

Nothing uploads anywhere — the video you drop in for preview, and the overlay you export, all stay on your machine. No signup, no server.

## Quick start

1. **Open the tool** and pick shapes, a palette, and motion on the left.
2. Scroll to **Export Overlay** at the bottom of the panel.
3. Set a duration and fps. Turn on **Seamless loop** if you want short-clip tiling.
4. Click **Record WebM (alpha)** — a transparent `.webm` downloads when the timer finishes.
5. Copy one of the `ffmpeg` commands from the tool and run it against your footage.

## Compositing

### Overlay once (matches overlay duration)

```
ffmpeg -i input.mp4 -i overlay.webm \
  -filter_complex "[0:v][1:v]overlay=format=auto" \
  -c:a copy output.mp4
```

### Loop a short overlay across a long video

```
ffmpeg -i input.mp4 -stream_loop -1 -i overlay.webm \
  -filter_complex "[0:v][1:v]overlay=format=auto:shortest=1" \
  -c:a copy output.mp4
```

### Safari fix: key out black to alpha

Safari's MediaRecorder records the canvas without an alpha channel, so transparency is baked as solid black. Chrome handles alpha correctly; if you recorded in Safari, convert the WebM to a ProRes 4444 MOV with the black keyed out:

```
ffmpeg -c:v libvpx-vp9 -i overlay.webm \
  -vf "colorkey=0x000000:0.15:0.05,format=yuva444p10le" \
  -c:v prores_ks -profile:v 4444 overlay.mov
```

The resulting `.mov` drops into Final Cut / Premiere / Resolve with working transparency, or can be composited with the same `-filter_complex` command.

## Keyboard

- `space` — pause / resume
- `r` — randomise look
- `s` — snapshot PNG

## Known limits

- **Desktop only.** The UI assumes a mouse and enough canvas space to preview at export resolution.
- **Recording length** is capped at 120s per clip. For longer cuts, record several and concat with ffmpeg, or use seamless-loop mode with the `-stream_loop` command above.
- **ProRes files are large** (~100 Mbps). Keep them on local SSD during edit.

## License

MIT — see [LICENSE](LICENSE). Remix freely.
