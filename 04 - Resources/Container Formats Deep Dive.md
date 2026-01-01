# Container Formats Deep Dive

**Created:** 2026-01-01
**Tags:** #containers #mp4 #webm #mkv #formats #muxing #demuxing
**Level:** Advanced - Technical Reference

## Table of Contents
1. [What is a Container?](#what-is-a-container)
2. [Container vs Codec](#container-vs-codec)
3. [MP4 (MPEG-4 Part 14)](#mp4-format)
4. [WebM](#webm-format)
5. [Matroska (MKV)](#matroska-format)
6. [MPEG-TS (Transport Stream)](#mpeg-ts-format)
7. [Fragmented MP4 (fMP4)](#fragmented-mp4)
8. [Muxing and Demuxing](#muxing-demuxing)

---

## What is a Container?

### The Analogy

Think of video delivery like shipping cargo:

```
Container (MP4, WebM, MKV) = Shipping container
├─ Video codec (H.264, VP9) = Type of cargo
├─ Audio codec (AAC, Opus) = Another type of cargo
├─ Subtitles = Additional cargo
└─ Metadata = Shipping manifest
```

The container **packages** multiple streams together with timing, synchronization, and metadata.

### What Containers Provide

1. **Multiplexing** - Combine video, audio, subtitles into one file
2. **Synchronization** - Ensure audio/video play in sync
3. **Timing information** - Timestamps for each frame
4. **Seeking** - Jump to specific time positions
5. **Metadata** - Title, duration, creation date, etc.
6. **Stream selection** - Multiple audio tracks, subtitle languages

### Container Structure (Generic)

```
┌──────────────────────────────────────────┐
│          Container Header                │
│  - File signature (identifies format)   │
│  - Stream information                    │
│  - Codecs used                           │
│  - Duration, resolution                  │
└──────────────────────────────────────────┘
┌──────────────────────────────────────────┐
│          Video Stream                    │
│  ├─ Frame 0 (timestamp: 0ms)             │
│  ├─ Frame 1 (timestamp: 33ms)            │
│  ├─ Frame 2 (timestamp: 67ms)            │
│  └─ ...                                  │
└──────────────────────────────────────────┘
┌──────────────────────────────────────────┐
│          Audio Stream                    │
│  ├─ Sample 0 (timestamp: 0ms)            │
│  ├─ Sample 1 (timestamp: 21ms)           │
│  ├─ Sample 2 (timestamp: 43ms)           │
│  └─ ...                                  │
└──────────────────────────────────────────┘
┌──────────────────────────────────────────┐
│          Subtitle Stream (optional)      │
│  ├─ Subtitle 0 (00:00:05 - 00:00:08)     │
│  ├─ Subtitle 1 (00:00:10 - 00:00:14)     │
│  └─ ...                                  │
└──────────────────────────────────────────┘
┌──────────────────────────────────────────┐
│          Index/Seek Table                │
│  - Keyframe positions for fast seeking  │
└──────────────────────────────────────────┘
```

---

## Container vs Codec

### Common Confusion

**File extension ≠ Video codec**

```
❌ Wrong: "This is an MP4 video"
✅ Right: "This is an MP4 container with H.264 video and AAC audio"

❌ Wrong: "Convert to MP4"
✅ Right: "Remux to MP4 container" (no re-encoding)
          OR "Transcode to H.264 and mux into MP4"
```

### Legal Codec/Container Combinations

```
MP4 container can contain:
  ✅ H.264 video + AAC audio (most common)
  ✅ H.265 video + AAC audio
  ✅ AV1 video + Opus audio
  ✅ VP9 video + Opus audio (uncommon but valid)

WebM container can contain:
  ✅ VP8 video + Vorbis audio
  ✅ VP9 video + Opus audio
  ❌ H.264 video (not allowed by spec!)

MKV container can contain:
  ✅ Literally any codec (extremely flexible)
  ✅ Multiple video tracks
  ✅ Multiple audio tracks
  ✅ Chapters, menus, attachments
```

---

## MP4 Format (MPEG-4 Part 14)

### Overview

- **Extension:** `.mp4`, `.m4v`, `.m4a`
- **MIME type:** `video/mp4`
- **Developed by:** MPEG (ISO standard)
- **Most common use:** Streaming, mobile, web

### Structure

MP4 uses **atoms** (also called **boxes**) - hierarchical data structures.

```
ftyp  (File Type Box) - Identifies MP4 variant
moov  (Movie Box) - Container metadata
  ├─ mvhd  (Movie Header) - Duration, timescale
  ├─ trak  (Track) - Video track
  │   ├─ tkhd  (Track Header)
  │   ├─ mdia  (Media)
  │   │   ├─ mdhd  (Media Header)
  │   │   ├─ hdlr  (Handler - identifies codec)
  │   │   └─ minf  (Media Information)
  │   │       ├─ vmhd  (Video Media Header)
  │   │       ├─ dinf  (Data Information)
  │   │       └─ stbl  (Sample Table)
  │   │           ├─ stsd  (Sample Description - codec details)
  │   │           ├─ stts  (Time-to-Sample - frame durations)
  │   │           ├─ stss  (Sync Sample - keyframe positions)
  │   │           ├─ stsc  (Sample-to-Chunk)
  │   │           ├─ stsz  (Sample Sizes)
  │   │           └─ stco  (Chunk Offsets - where data is)
  │   └─ edts  (Edit List - seek/skip support)
  └─ trak  (Track) - Audio track
      └─ (similar structure)
mdat  (Media Data) - Actual video/audio frames
```

### Analyzing MP4 Structure

**Using ffprobe:**
```bash
ffprobe -v quiet -print_format json -show_format -show_streams video.mp4
```

**Using mp4box:**
```bash
# Show box structure
mp4box -info video.mp4

# Extract video codec info
mp4box -info video.mp4 | grep "RFC6381"
# Output: Codecs RFC6381: avc1.64001F,mp4a.40.2
#         avc1.64001F = H.264 High Profile
#         mp4a.40.2 = AAC-LC
```

### MP4 Variants

#### Progressive Download (Web-Optimized)

```bash
# Standard MP4: moov atom at end (must download entire file to seek)
ffmpeg -i input.mp4 -c copy output.mp4

# Optimized MP4: moov atom at start (can seek immediately)
ffmpeg -i input.mp4 -c copy -movflags +faststart output.mp4
```

**Standard layout:**
```
[ftyp][mdat...................................][moov]
       ↑ All video data                        ↑ Index

Problem: Must download entire file before playback starts!
```

**Fast-start layout:**
```
[ftyp][moov][mdat.................................]
       ↑ Index ↑ Video data

Benefit: Can start playback immediately!
```

#### Fragmented MP4 (ISO BMFF)

Used for DASH streaming - see [Fragmented MP4](#fragmented-mp4) section below.

### MP4 Limitations

- **No native streaming:** Requires fragmentation for adaptive streaming
- **Limited codec support:** Mainly H.264, H.265, AAC
- **No chapters:** Can't have DVD-style chapters (use MKV instead)
- **Patent-encumbered:** Some codecs (H.264) require licensing

### Creating MP4 with FFmpeg

```bash
# Basic MP4 creation
ffmpeg -i input.avi \
  -c:v libx264 -profile:v high -level 4.0 \
  -c:a aac -b:a 128k \
  -movflags +faststart \
  output.mp4

# MP4 with metadata
ffmpeg -i input.avi \
  -c:v libx264 -c:a aac \
  -metadata title="My Video" \
  -metadata artist="Creator Name" \
  -metadata year="2026" \
  output.mp4

# Remux (no re-encoding) to MP4
ffmpeg -i input.mkv -c copy -movflags +faststart output.mp4
```

---

## WebM Format

### Overview

- **Extension:** `.webm`
- **MIME type:** `video/webm`
- **Developed by:** Google (open source)
- **Based on:** Matroska container (subset)
- **Use case:** Web streaming, HTML5 video

### Specifications

**WebM is restricted to:**
- **Video:** VP8, VP9, or AV1 only
- **Audio:** Vorbis or Opus only
- **Subtitles:** WebVTT

No H.264/AAC allowed (patent-free mandate).

### Structure

Similar to MKV (EBML-based):

```
EBML Header
Segment
  ├─ SeekHead (index for seeking)
  ├─ Info
  │   ├─ TimecodeScale
  │   ├─ MuxingApp
  │   ├─ WritingApp
  │   └─ Duration
  ├─ Tracks
  │   ├─ TrackEntry (Video)
  │   │   ├─ TrackNumber
  │   │   ├─ TrackType: video
  │   │   ├─ CodecID: V_VP9
  │   │   └─ Video settings (width, height)
  │   └─ TrackEntry (Audio)
  │       ├─ TrackNumber
  │       ├─ TrackType: audio
  │       ├─ CodecID: A_OPUS
  │       └─ Audio settings
  └─ Cluster (contains actual media data)
      ├─ Timecode
      ├─ SimpleBlock (video frame)
      ├─ SimpleBlock (audio sample)
      └─ ...
```

### Creating WebM

```bash
# VP9 + Opus WebM (high quality)
ffmpeg -i input.mp4 \
  -c:v libvpx-vp9 -crf 30 -b:v 0 \
  -c:a libopus -b:a 128k \
  output.webm

# Two-pass WebM for better quality
ffmpeg -i input.mp4 \
  -c:v libvpx-vp9 -b:v 2000k -pass 1 -f null /dev/null

ffmpeg -i input.mp4 \
  -c:v libvpx-vp9 -b:v 2000k -pass 2 \
  -c:a libopus -b:a 128k \
  output.webm

# WebM for DASH streaming
ffmpeg -i input.mp4 \
  -c:v libvpx-vp9 -keyint_min 150 -g 150 \
  -tile-columns 4 -frame-parallel 1 \
  -f webm -dash 1 \
  output.webm
```

### WebM vs MP4

| Feature | WebM | MP4 |
|---------|------|-----|
| **Codecs** | VP8/VP9/AV1 + Opus | H.264/H.265 + AAC |
| **Patents** | Royalty-free | Requires licensing |
| **Compression** | Better (VP9/AV1) | Good (H.264) |
| **Encoding speed** | Slower | Faster |
| **Browser support** | All modern browsers | Universal |
| **Hardware decode** | Limited | Widespread |
| **File size** | Smaller (VP9) | Larger |

### When to Use WebM

✅ **Use WebM when:**
- Serving web video with HTML5 `<video>`
- Want royalty-free codecs
- Targeting modern browsers only
- File size is critical

❌ **Don't use WebM when:**
- Need universal compatibility (TV, mobile apps)
- Require hardware decoding (battery life)
- Fast encoding is critical

---

## Matroska Format (MKV)

### Overview

- **Extension:** `.mkv` (video), `.mka` (audio), `.mks` (subtitles)
- **MIME type:** `video/x-matroska`
- **Developed by:** Matroska.org (open source)
- **Use case:** Archival, enthusiast, flexible container

### Key Features

**Most flexible container:**
- Supports **any codec** (H.264, H.265, VP9, AV1, anything)
- Multiple video/audio/subtitle tracks
- Chapters and menus
- Attachments (fonts, cover art)
- Metadata and tags

### Structure

EBML (Extensible Binary Meta Language) - similar to XML but binary.

```
MKV File Structure:

EBML Header
  ├─ EBMLVersion
  ├─ DocType: "matroska"
  └─ DocTypeVersion

Segment
  ├─ SeekHead (points to other top-level elements)
  │
  ├─ Info
  │   ├─ TimecodeScale: 1000000 (1ms per tick)
  │   ├─ Duration: 7260000 (7260 seconds)
  │   ├─ MuxingApp: "libebml"
  │   ├─ WritingApp: "FFmpeg"
  │   └─ Title: "My Movie"
  │
  ├─ Tracks
  │   ├─ TrackEntry #1 (Video)
  │   │   ├─ TrackNumber: 1
  │   │   ├─ TrackType: 1 (video)
  │   │   ├─ CodecID: "V_MPEG4/ISO/AVC" (H.264)
  │   │   ├─ CodecPrivate: (H.264 SPS/PPS)
  │   │   ├─ Video
  │   │   │   ├─ PixelWidth: 1920
  │   │   │   ├─ PixelHeight: 1080
  │   │   │   └─ DisplayWidth: 1920
  │   │   └─ Language: "eng"
  │   │
  │   ├─ TrackEntry #2 (Audio - English)
  │   │   ├─ TrackNumber: 2
  │   │   ├─ TrackType: 2 (audio)
  │   │   ├─ CodecID: "A_AAC"
  │   │   ├─ Audio
  │   │   │   ├─ SamplingFrequency: 48000
  │   │   │   └─ Channels: 2
  │   │   ├─ Language: "eng"
  │   │   └─ FlagDefault: 1
  │   │
  │   ├─ TrackEntry #3 (Audio - French)
  │   │   └─ (similar structure, Language: "fre")
  │   │
  │   └─ TrackEntry #4 (Subtitles)
  │       ├─ TrackType: 17 (subtitle)
  │       ├─ CodecID: "S_TEXT/UTF8"
  │       └─ Language: "eng"
  │
  ├─ Chapters
  │   ├─ EditionEntry
  │   │   ├─ ChapterAtom (Chapter 1)
  │   │   │   ├─ ChapterTimeStart: 0
  │   │   │   ├─ ChapterTimeEnd: 300000000000 (5 min)
  │   │   │   └─ ChapterDisplay
  │   │   │       └─ ChapterString: "Opening"
  │   │   ├─ ChapterAtom (Chapter 2)
  │   │   │   ├─ ChapterTimeStart: 300000000000
  │   │   │   └─ ChapterString: "Act 1"
  │   │   └─ ...
  │
  ├─ Attachments
  │   ├─ AttachedFile (Font for subtitles)
  │   │   ├─ FileName: "Arial.ttf"
  │   │   ├─ FileMimeType: "font/ttf"
  │   │   └─ FileData: (binary font data)
  │   └─ AttachedFile (Cover art)
  │       └─ (image data)
  │
  └─ Cluster (repeating, contains actual media)
      ├─ Timecode: 0
      ├─ SimpleBlock (Video, Track 1)
      ├─ SimpleBlock (Audio, Track 2)
      ├─ SimpleBlock (Audio, Track 3)
      └─ Block (Subtitle, Track 4)
```

### Creating MKV

```bash
# Simple MKV creation
ffmpeg -i input.mp4 -c copy output.mkv

# MKV with multiple audio tracks
ffmpeg -i video.mp4 -i audio_en.aac -i audio_fr.aac \
  -map 0:v -map 1:a -map 2:a \
  -metadata:s:a:0 language=eng -metadata:s:a:0 title="English" \
  -metadata:s:a:1 language=fre -metadata:s:a:1 title="French" \
  -c copy output.mkv

# MKV with subtitles
ffmpeg -i video.mp4 -i subtitles.srt \
  -c:v copy -c:a copy -c:s srt \
  -metadata:s:s:0 language=eng \
  output.mkv

# MKV with chapters
ffmpeg -i input.mp4 -i chapters.txt \
  -map 0 -map_metadata 1 \
  -c copy output.mkv

# chapters.txt format:
# [CHAPTER]
# TIMEBASE=1/1000
# START=0
# END=300000
# title=Opening
# [CHAPTER]
# START=300000
# END=600000
# title=Act 1
```

### MKV Tools

```bash
# mkvmerge - merge files into MKV
mkvmerge -o output.mkv \
  video.h264 \
  --language 0:eng audio_en.aac \
  --language 0:fre audio_fr.aac \
  --language 0:eng subtitles.srt

# mkvextract - extract streams from MKV
mkvextract tracks input.mkv \
  0:video.h264 \
  1:audio.aac \
  2:subtitles.srt

# mkvpropedit - edit properties without remuxing
mkvpropedit input.mkv \
  --edit info --set title="New Title" \
  --edit track:a1 --set language=jpn
```

---

## MPEG-TS Format (Transport Stream)

### Overview

- **Extension:** `.ts`, `.m2ts`
- **MIME type:** `video/mp2t`
- **Developed by:** MPEG
- **Use case:** Broadcasting, HLS streaming

### Why MPEG-TS Exists

**Designed for:**
- **Broadcast** (TV transmission over unreliable networks)
- **Error resilience** (can lose packets without corrupting file)
- **Multiple programs** (multiple channels in one stream)
- **Live streaming** (no seeking needed)

### Structure

**Fixed-size packets (188 bytes):**

```
Each TS Packet (188 bytes):
┌────────────────────────────────────────┐
│ Header (4 bytes)                       │
│  ├─ Sync byte (0x47)                   │
│  ├─ PID (Packet ID - which stream)     │
│  ├─ Continuity counter                 │
│  └─ Flags                              │
├────────────────────────────────────────┤
│ Payload (184 bytes)                    │
│  - Video data, or                      │
│  - Audio data, or                      │
│  - Program info (PAT/PMT)              │
└────────────────────────────────────────┘

File = Sequence of 188-byte packets
```

**Program Structure:**

```
PAT (Program Association Table) - PID 0
  └─ Points to PMT

PMT (Program Map Table) - PID varies
  ├─ Video stream → PID 256
  ├─ Audio stream → PID 257
  └─ Subtitle stream → PID 258

Video packets (PID 256):
  Packet 1: [Header][Video data]
  Packet 2: [Header][Video data]
  ...

Audio packets (PID 257):
  Packet 1: [Header][Audio data]
  Packet 2: [Header][Audio data]
  ...
```

### TS vs MP4

| Feature | MPEG-TS | MP4 |
|---------|---------|-----|
| **Packet size** | Fixed (188 bytes) | Variable |
| **Error resilience** | Excellent | Poor |
| **Overhead** | ~2-3% | ~0.5% |
| **Seeking** | Slow | Fast |
| **Streaming** | Native | Needs fragmentation |
| **File size** | Larger | Smaller |
| **Use case** | HLS, broadcast | Download, DASH |

### Creating MPEG-TS

```bash
# Convert MP4 to TS
ffmpeg -i input.mp4 -c copy -f mpegts output.ts

# HLS segment creation (TS format)
ffmpeg -i input.mp4 \
  -c:v libx264 -c:a aac \
  -f hls \
  -hls_time 6 \
  -hls_segment_type mpegts \
  -hls_segment_filename 'segment_%03d.ts' \
  playlist.m3u8
```

---

## Fragmented MP4 (fMP4 / CMAF)

### Overview

- **Extension:** `.m4s`, `.mp4`
- **Use case:** DASH streaming, modern HLS
- **Standard:** ISO BMFF (Base Media File Format)

### Why Fragmented MP4?

**Problem with regular MP4:**
```
[ftyp][moov][mdat...........................]

Must write entire mdat before finalizing moov
Can't stream live video (don't know duration yet)
Can't start playback until moov is complete
```

**Solution: Fragmented MP4:**
```
[ftyp][moov]
[moof][mdat (fragment 1)]
[moof][mdat (fragment 2)]
[moof][mdat (fragment 3)]
...

Each fragment is self-contained
Can generate fragments in real-time
Client can start playing first fragment immediately
```

### Structure

```
Initialization Segment (once per stream):
┌─────────────────────────────┐
│ ftyp (File Type)            │
│ moov (Movie Header)         │
│   - Stream metadata         │
│   - Codec information       │
│   - But no sample info!     │
└─────────────────────────────┘

Media Segments (repeating):
┌─────────────────────────────┐
│ moof (Movie Fragment)       │
│   - Timestamp info          │
│   - Sample sizes            │
│   - Flags                   │
├─────────────────────────────┤
│ mdat (Media Data)           │
│   - Actual video/audio      │
│   - For this fragment only  │
└─────────────────────────────┘
┌─────────────────────────────┐
│ moof (next fragment)        │
│ mdat                        │
└─────────────────────────────┘
...
```

### Creating Fragmented MP4

```bash
# DASH-compatible fMP4
ffmpeg -i input.mp4 \
  -c:v libx264 -c:a aac \
  -f dash \
  -seg_duration 4 \
  -use_template 1 \
  -use_timeline 1 \
  manifest.mpd

# HLS with fMP4 segments (modern)
ffmpeg -i input.mp4 \
  -c:v libx264 -c:a aac \
  -f hls \
  -hls_segment_type fmp4 \
  -hls_fmp4_init_filename init.mp4 \
  -hls_segment_filename 'segment_%d.m4s' \
  playlist.m3u8

# Manual fragmentation
ffmpeg -i input.mp4 \
  -c copy \
  -movflags frag_keyframe+empty_moov+default_base_moof \
  -frag_duration 2000000 \
  output.mp4
```

### CMAF (Common Media Application Format)

**CMAF = Unified format for both DASH and HLS**

```
Same fMP4 segments work for both:
- DASH manifest (MPD) → references segments
- HLS manifest (M3U8) → references same segments

Benefits:
- Encode once, serve both formats
- Reduced storage
- Easier CDN caching
```

---

## Muxing and Demuxing

### Demuxing (Splitting Container)

**Extract streams from container:**

```bash
# Extract video stream (no decode)
ffmpeg -i input.mp4 -c:v copy -an video.h264

# Extract audio stream
ffmpeg -i input.mp4 -c:a copy -vn audio.aac

# Extract all streams
ffmpeg -i input.mkv \
  -map 0:v:0 -c copy video.h264 \
  -map 0:a:0 -c copy audio_eng.aac \
  -map 0:a:1 -c copy audio_fre.aac \
  -map 0:s:0 -c copy subtitles.srt
```

### Muxing (Creating Container)

**Combine streams into container:**

```bash
# Combine video + audio into MP4
ffmpeg -i video.h264 -i audio.aac \
  -c copy output.mp4

# Multiple audio tracks
ffmpeg -i video.h264 -i audio_en.aac -i audio_fr.aac \
  -map 0:v -map 1:a -map 2:a \
  -c copy \
  -metadata:s:a:0 language=eng \
  -metadata:s:a:1 language=fre \
  output.mkv
```

### Transmuxing (Container Conversion)

**Change container without re-encoding:**

```bash
# MP4 → MKV (fast, no quality loss)
ffmpeg -i input.mp4 -c copy output.mkv

# MKV → MP4
ffmpeg -i input.mkv -c copy output.mp4

# TS → MP4
ffmpeg -i input.ts -c copy -movflags +faststart output.mp4

# MP4 → WebM (requires re-encoding - different codecs)
ffmpeg -i input.mp4 -c:v libvpx-vp9 -c:a libopus output.webm
```

---

## Next Steps

- [[HLS Protocol Deep Dive]] - Streaming with containers
- [[DASH Specification]] - Fragmented MP4 for DASH
- [[FFmpeg Deep Dive]] - Muxing/demuxing commands
- [[Codec Internals]] - What goes inside containers

---

**Related:** [[Just-In-Time Video Encoding - Deep Dive]] | [[Streaming Formats]]
