---
name: jianying-vlog
description: Edit local vlog footage on Windows with Jianying/CapCut's installed media runtime, including shot selection, text overlays, transitions, royalty-free music, export, and validation. Use when the user wants a Jianying-style vlog cut or revisions to a local video.
---

# Jianying Vlog Editing

Produce an export-ready vlog while preserving the user's raw footage and creative choices. Treat Jianying as the preferred local editing environment; when a direct project/UI workflow is unavailable or inefficient, its bundled FFmpeg runtime can render the approved edit deterministically.

## Discover the local runtime

Before rendering, locate `ffmpeg.exe` under the installed JianyingPro directory. A previously available path was `D:\Program Files (x86)\JianyingPro\<version>\ffmpeg.exe`, but do not assume the version or path. Probe the selected executable and use hardware H.264 encoding only when available; otherwise fall back to `libx264`.

Do not require Jianying VIP for ordinary cutting, subtitles, transitions, or export. Explain if a requested proprietary template/effect is unavailable without it.

## Editing workflow

1. Inventory local media with `ffprobe`: duration, resolution, frame rate, audio availability, and a few representative thumbnails or contact sheets. Preserve originals; write all drafts as versioned files such as `v1`, `v2`, and so on.
2. For a new edit, propose a short narrative, pace, likely selects, transition style, subtitle treatment, target duration, and music direction before rendering if the user has asked to approve a plan. Otherwise, make a well-scoped first cut and invite revisions.
3. Use only the strongest clips. Honor explicit favorites and exclusions exactly. Keep the visual rhythm tighter in action/outdoor sections and allow only intentionally atmospheric shots to linger.
4. Use transparent PNG title cards for large animated-looking text when needed. Render title cards at output resolution, fade their alpha in/out, and overlay them at clear center or side positions; avoid small, persistent bottom captions unless requested.
5. Use restrained transitions (usually short fades or a purposeful camera-motion bridge). Do not add an effect at every cut.
6. For BGM, use user-provided audio or a track with a clear free-use license. Record the title, creator, license, and source URL in the final handoff. Mix it below important ambient sound and fade it in/out. Never download or use unlicensed commercial music.

## Rendering guidance

- Normalize selected clips to one canvas, normally `1920x1080`, 30 fps, with aspect-preserving scale/pad.
- Use `xfade` for video transitions. Build a matching audio timeline with `atrim`, `asetpts`, and `concat`; audio concat does not overlap automatically, so trim the final audio mix to the actual video duration.
- When mixing BGM, loop/trim it to the final duration, keep ambience audible, apply gentle fades, and limit peaks after `amix`.
- Preserve a broadly compatible final format: H.264 `yuv420p` video, AAC stereo audio, MP4 with `+faststart`.

## Quality gate and delivery

Before handoff, run a decoder validation (`ffmpeg -v error -i output.mp4 -f null -`), compare audio and video durations, and inspect representative frames for title legibility and cut placement. If a test reveals surplus audio after the final video frame, correct the timeline and export a new version.

State the final duration, the material changes, BGM attribution if used, and provide an absolute-path link to the latest video. Keep earlier versions unless the user explicitly asks to remove them.
