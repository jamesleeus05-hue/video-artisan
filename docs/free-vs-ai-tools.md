# Video Artisan Tools: Free Local vs. Cloud AI

Video Artisan groups 13 tools into three studio pillars. The free browser tools process your clip locally with no upload; the AI tools run on cloud compute with pay-as-you-go credits and show a price quote before you run them.

> Features and pricing can change. Check [vidartisan.com/pricing](https://vidartisan.com/pricing) for current offers and limits.

## Free Browser Tools (run locally, zero upload)

| Tool | Live page | What it does |
| --- | --- | --- |
| Blur or Pixelate Video | [vidartisan.com/blur-video](https://vidartisan.com/blur-video) | Add area or full-frame blur, pixelation, or solid masks to hide faces, plates, or unwanted details. |
| Add Watermark to Video | [vidartisan.com/add-watermark-to-video](https://vidartisan.com/add-watermark-to-video) | Stamp text or a logo with position presets, opacity controls, and optional tiling. |
| Crop & Trim Video | [vidartisan.com/crop-trim-video](https://vidartisan.com/crop-trim-video) | Trim exact start/end points, reframe to 16:9, 9:16, 1:1, or 4:5, and keep or mute audio. |
| Extract Frames & Audio | [vidartisan.com/extract-video-frames](https://vidartisan.com/extract-video-frames) | Grab a single frame, burst frames every few seconds, or pull audio as MP3 or WAV. |

## AI Visual Studio (cloud, pay as you go)

| Tool | Live page | What it does |
| --- | --- | --- |
| Remove Subtitles | [vidartisan.com/video-subtitle-remover](https://vidartisan.com/video-subtitle-remover) | Erase hardcoded subtitles while keeping the scene, using a VSR Safe (STTN / LaMa) pipeline. |
| Blur Face in Video | [vidartisan.com/blur-face-in-video](https://vidartisan.com/blur-face-in-video) | Detect and track faces, then automatically blur them for privacy. |
| AI Video Upscaler | [vidartisan.com/ai-video-upscaler](https://vidartisan.com/ai-video-upscaler) | Enhance detail to 2x, 1080p, or 4K with fast and pro modes. |
| Video Frame Interpolation | [vidartisan.com/video-frame-interpolation](https://vidartisan.com/video-frame-interpolation) | Smooth 60fps, ultra 120fps, or slow-motion outputs. |
| Video Stabilizer | [vidartisan.com/video-stabilizer](https://vidartisan.com/video-stabilizer) | Reduce shake and jitter in handheld clips. |

## AI Video Intel (cloud, pay as you go)

| Tool | Live page | What it does |
| --- | --- | --- |
| Video to Notes | [vidartisan.com/video-to-notes](https://vidartisan.com/video-to-notes) | Turn lectures, meetings, and tutorials into structured notes, with output language options. |
| Video Summarizer | [vidartisan.com/video-summarizer](https://vidartisan.com/video-summarizer) | Summarize long recordings into concise takeaways. |
| Short Video Breakdown | [vidartisan.com/short-video-breakdown](https://vidartisan.com/short-video-breakdown) | Break down short-form clips into scene and content insights. |
| AI Video Clipper | [vidartisan.com/ai-video-clipper](https://vidartisan.com/ai-video-clipper) | Find and cut highlight moments from longer video. |

## Choosing a workflow

- **Privacy-sensitive footage or quick trims:** use the free in-browser tools. The file stays on your device.
- **Scripted, repeatable batch jobs:** use local FFmpeg commands; see [`../recipes/ffmpeg-recipes.md`](../recipes/ffmpeg-recipes.md).
- **Subtitle removal, face-aware blur, AI upscaling, 60/120fps, stabilization, or turning speech into notes:** use the hosted AI tools in the [Video Artisan studio](https://vidartisan.com/studio), where each task is quoted before it runs.
- **All-in-one flow:** the studio lets you chain tools without uploading the same clip repeatedly.

Cloud jobs use temporary staging storage with scheduled cleanup; see the site's privacy and pricing pages for current retention and credit details.
