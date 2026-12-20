# FFmpeg Recipes for Local Video Cleanup

Practical, copy-paste FFmpeg commands for common video tasks. They are useful when you want local processing, repeatable scripts, or no cloud upload.

**Requirements:** FFmpeg 6 or newer is recommended. Check your build includes the encoders you need:

```bash
ffmpeg -version
ffmpeg -encoders | grep -E 'libx264|aac|libmp3lame'
```

Commands below use the placeholder `input.mp4`. Quote paths with spaces, and preview the first few seconds before batch-processing important footage.

## 1. Inspect a file

```bash
ffprobe -v error \
  -show_entries format=duration,size,bit_rate:stream=index,codec_name,codec_type,width,height,r_frame_rate \
  -of default=noprint_wrappers=1 input.mp4
```

## 2. Trim without re-encoding

Fast trim starting at 12 seconds for 8 seconds:

```bash
ffmpeg -ss 00:00:12 -i input.mp4 -t 8 -c copy output.mp4
```

Stream copy cuts at the nearest keyframe, so the exact start point may shift slightly. Re-encode when frame-accurate trimming is required.

## 3. Export a web-friendly MP4 (H.264 + AAC)

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart output.mp4
```

Lower CRF means higher quality (18–23 is a good range for many clips). `+faststart` moves metadata to the front for smoother web playback.

## 4. Scale to 1080p or 4K with Lanczos

```bash
# 1080p
ffmpeg -i input.mp4 -vf "scale=-2:1080:flags=lanczos" \
  -c:v libx264 -crf 20 -c:a copy output-1080p.mp4

# 4K
ffmpeg -i input.mp4 -vf "scale=-2:2160:flags=lanczos" \
  -c:v libx264 -crf 20 -c:a copy output-4k.mp4
```

`-2` keeps the width even for H.264 compatibility. Lanczos is a high-quality classic resampler, not AI detail reconstruction — use an AI upscaler for badly blurred or low-resolution source detail.

## 5. Center-crop to vertical 9:16 or square 1:1

```bash
# Vertical 9:16 (1080x1920)
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920:flags=lanczos" \
  -c:v libx264 -crf 20 -c:a copy output-vertical.mp4

# Square 1:1 (1080x1080)
ffmpeg -i input.mp4 -vf "crop=ih:ih,scale=1080:1080:flags=lanczos" \
  -c:v libx264 -crf 20 -c:a copy output-square.mp4
```

For a custom crop offset, replace the crop expression with `crop=w:h:x:y` (for example `crop=1080:1920:420:0`).

## 6. Frame interpolation to 60fps (CPU)

```bash
ffmpeg -i input.mp4 \
  -vf "minterpolate=fps=60:mi_mode=mci:mc_mode=aobmc:vsbmc=1" \
  -c:v libx264 -crf 18 -c:a copy output-60fps.mp4
```

This is motion-compensated interpolation on CPU: it can be slow and may create artifacts around fast motion or subtitles. For AI-assisted smoothing and slow motion, use the hosted frame interpolation tool at [vidartisan.com/video-frame-interpolation/](https://vidartisan.com/video-frame-interpolation/).

## 7. Extract audio as MP3 or WAV

```bash
# MP3
ffmpeg -i input.mp4 -vn -c:a libmp3lame -q:a 2 audio.mp3

# WAV (PCM 16-bit)
ffmpeg -i input.mp4 -vn -c:a pcm_s16le audio.wav
```

## 8. Extract a single frame or a frame every second

```bash
# Single frame at 5 seconds
ffmpeg -ss 00:00:05 -i input.mp4 -frames:v 1 -q:v 2 frame.jpg

# One frame per second
mkdir -p frames
ffmpeg -i input.mp4 -vf fps=1 frames/frame_%03d.jpg
```

## 9. Mute a video without re-encoding

```bash
ffmpeg -i input.mp4 -an -c:v copy output-muted.mp4
```

## 10. Change playback speed (2x example)

```bash
ffmpeg -i input.mp4 \
  -filter_complex "[0:v]setpts=0.5*PTS[v];[0:a]atempo=2.0[a]" \
  -map "[v]" -map "[a]" -c:v libx264 -crf 20 -c:a aac output-2x.mp4
```

For 0.5x slow motion, use `setpts=2.0*PTS` and `atempo=0.5`. `atempo` accepts 0.5–2.0 per instance; chain filters for larger changes.

## 11. Normalize loudness for social/web playback

```bash
ffmpeg -i input.mp4 \
  -af loudnorm=I=-16:TP=-1.5:LRA=11 \
  -c:v copy -c:a aac -b:a 160k output-normalized.mp4
```

This is a single-pass loudness normalization targeting about -16 LUFS. For critical audio, measure with `loudnorm` first or normalize in a dedicated audio editor.

## 12. Add a text watermark

```bash
ffmpeg -i input.mp4 \
  -vf "drawtext=text='Video Artisan':fontcolor=white@0.85:fontsize=32:x=w-tw-24:y=h-th-24:box=1:boxcolor=black@0.35:boxborderw=8" \
  -c:a copy output-watermarked.mp4
```

`drawtext` requires a build with fontconfig/FreeType; add `fontfile=/path/to/font.ttf` if the default font is missing. For logo overlays, use `-i logo.png -filter_complex overlay=...`.

## 13. Blur the whole frame

```bash
ffmpeg -i input.mp4 -vf "boxblur=12:2" -c:a copy output-blurred.mp4
```

For region masks, face tracking, or pixelation, the free in-browser [Blur Video tool](https://vidartisan.com/blur-video/) runs locally without uploading your clip.

## 14. Make a GIF with a clean palette

```bash
ffmpeg -ss 00:00:03 -t 4 -i input.mp4 \
  -vf "fps=15,scale=640:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" \
  -loop 0 output.gif
```

`palettegen`/`paletteuse` avoids the muddy colors of naive GIF conversion. Keep GIFs short and small.

## 15. Replace the audio track

```bash
ffmpeg -i video.mp4 -i music.mp3 \
  -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -shortest output-with-music.mp4
```

`-shortest` trims the output to the shorter stream. Check you have the rights to use the music.

## 16. Join clips with matching codecs and resolution

```bash
printf "file '%s'\n" clip1.mp4 clip2.mp4 > concat-list.txt
ffmpeg -f concat -safe 0 -i concat-list.txt -c copy joined.mp4
```

This stream-copy concat assumes the clips share codec, resolution, frame rate, and audio parameters. If they do not, re-encode with a filter-complex concat or normalize all clips first.
