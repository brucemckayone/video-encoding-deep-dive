# HLS Protocol Deep Dive

**Created:** 2026-01-01
**Tags:** #hls #streaming #adaptive-bitrate #protocol #implementation
**Context7:** `/websites/developer_apple_http-live-streaming` (243 code snippets)

## What is HLS?

**HTTP Live Streaming (HLS)** is Apple's protocol for adaptive bitrate streaming over HTTP.

**Key features:**
- **Adaptive bitrate** - Switches quality based on bandwidth
- **HTTP-based** - Works through firewalls, uses CDNs
- **Segmented** - Video split into small chunks (2-10 seconds)
- **Universal** - Supported on iOS, Android, web, smart TVs

**Used by:** YouTube, Twitch, Netflix (alongside DASH), most streaming platforms

## How HLS Works

```
Master Playlist (master.m3u8)
    ├─> Variant 1 (1080p.m3u8) → segment0.ts, segment1.ts, segment2.ts, ...
    ├─> Variant 2 (720p.m3u8)  → segment0.ts, segment1.ts, segment2.ts, ...
    └─> Variant 3 (480p.m3u8)  → segment0.ts, segment1.ts, segment2.ts, ...

Client:
1. Fetch master.m3u8
2. Choose appropriate variant based on bandwidth
3. Download segments sequentially
4. Switch variants as network conditions change
```

## M3U8 Playlist Format

### Media Playlist (Single Quality)

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:10
#EXT-X-MEDIA-SEQUENCE:0

#EXTINF:10.0,
segment0.ts
#EXTINF:10.0,
segment1.ts
#EXTINF:10.0,
segment2.ts
#EXT-X-ENDLIST
```

**Key tags:**
- `#EXTM3U` - Required first line
- `#EXT-X-VERSION` - HLS protocol version
- `#EXT-X-TARGETDURATION` - Maximum segment duration (seconds)
- `#EXT-X-MEDIA-SEQUENCE` - Sequence number of first segment
- `#EXTINF` - Duration of following segment
- `#EXT-X-ENDLIST` - Marks end of VOD playlist (omit for live)

### Master Playlist (Multi-Quality)

**Source:** Apple HLS Specification (`/websites/developer_apple_http-live-streaming`)

```m3u8
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=150000,RESOLUTION=416x234,CODECS="avc1.42e00a,mp4a.40.2"
http://example.com/low/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=240000,RESOLUTION=416x234,CODECS="avc1.42e00a,mp4a.40.2"
http://example.com/lo_mid/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=440000,RESOLUTION=416x234,CODECS="avc1.42e00a,mp4a.40.2"
http://example.com/hi_mid/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=640000,RESOLUTION=640x360,CODECS="avc1.42e00a,mp4a.40.2"
http://example.com/high/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=64000,CODECS="mp4a.40.5"
http://example.com/audio/index.m3u8
```

**Key attributes:**
- `BANDWIDTH` - Peak bitrate in bits/second (client uses for selection)
- `RESOLUTION` - Video resolution
- `CODECS` - Codec identifiers (avc1=H.264, mp4a=AAC)
- `FRAME-RATE` - Video frame rate (optional)

### Codec Identifiers

Common codec strings:
- `avc1.42e00a` - H.264 Baseline Profile
- `avc1.4d401e` - H.264 Main Profile
- `avc1.640028` - H.264 High Profile
- `hvc1.1.6.L120.B0` - HEVC/H.265
- `mp4a.40.2` - AAC-LC audio
- `mp4a.40.5` - HE-AAC audio

## Advanced HLS Features

### Alternate Audio Tracks (Multi-Language)

**Source:** Context7 HLS Documentation

```m3u8
#EXTM3U
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="audio",LANGUAGE="eng",NAME="English",AUTOSELECT=YES,DEFAULT=YES,URI="eng/prog_index.m3u8"
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="audio",LANGUAGE="fre",NAME="Français",AUTOSELECT=YES,DEFAULT=NO,URI="fre/prog_index.m3u8"
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="audio",LANGUAGE="sp",NAME="Espanol",AUTOSELECT=YES,DEFAULT=NO,URI="sp/prog_index.m3u8"

#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=195023,CODECS="avc1.42e00a,mp4a.40.2",AUDIO="audio"
lo/prog_index.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=591680,CODECS="avc1.42e01e,mp4a.40.2",AUDIO="audio"
hi/prog_index.m3u8
```

**Benefits:**
- Video encoded once
- Multiple audio tracks (languages, commentary, accessibility)
- Client selects appropriate audio

### Multiple Codec Variants (AVC + HEVC)

**Source:** Apple CMAF/HLS Documentation

```m3u8
#EXTM3U
#EXT-X-VERSION:6
#EXT-X-INDEPENDENT-SEGMENTS

# Audio groups
#EXT-X-MEDIA:NAME="English",TYPE=AUDIO,GROUP-ID="audio-stereo-64",LANGUAGE="en",DEFAULT=YES,AUTOSELECT=YES,URI="english.m3u8"
#EXT-X-MEDIA:NAME="Français",TYPE=AUDIO,GROUP-ID="audio-stereo-128",LANGUAGE="fr",DEFAULT=NO,AUTOSELECT=YES,URI="french.m3u8"

# H.264 variants
#EXT-X-STREAM-INF:BANDWIDTH=1123000,CODECS="avc1.64001f,mp4a.40.2",AUDIO="audio-stereo-64",RESOLUTION=620x334
video.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=8187000,CODECS="avc1.640028,mp4a.40.2",AUDIO="audio-stereo-128",RESOLUTION=1916x1032
video-hq.m3u8

# HEVC variants (better compression)
#EXT-X-STREAM-INF:BANDWIDTH=623000,CODECS="hvc1.1.6.L120.B0,mp4a.40.2",AUDIO="audio-stereo-64",RESOLUTION=620x334
hevc-video.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=4187000,CODECS="hvc1.1.6.L120.B0,mp4a.40.2",AUDIO="audio-stereo-128",RESOLUTION=1916x1032
hevc-video-hq.m3u8
```

**Why both codecs?**
- HEVC: 50% smaller files, but not all devices support
- H.264: Universal compatibility
- Client chooses based on capabilities

### Subtitles/Closed Captions

```m3u8
#EXTM3U
#EXT-X-MEDIA:TYPE=SUBTITLES,GROUP-ID="subs",LANGUAGE="en",NAME="English",AUTOSELECT=NO,FORCED=NO,URI="Subtitles/en/en_index.m3u8"
#EXT-X-MEDIA:TYPE=SUBTITLES,GROUP-ID="subs",LANGUAGE="fr",NAME="French",AUTOSELECT=NO,FORCED=NO,URI="Subtitles/fr/fr_index.m3u8"

#EXT-X-STREAM-INF:BANDWIDTH=640000,RESOLUTION=640x360,CODECS="avc1.42e00a,mp4a.40.2",SUBTITLES="subs"
http://example.com/high/index.m3u8
```

## Generating HLS with FFmpeg

**Source:** FFmpeg Documentation (`/websites/ffmpeg_ffmpeg-all`)

### Basic HLS Generation

```bash
ffmpeg -i input.mp4 \
  -c:v h264 \
  -flags +cgop \           # Closed GOP (required!)
  -g 30 \                  # GOP size (keyframe every 30 frames)
  -hls_time 6 \            # 6-second segments
  -hls_list_size 0 \       # Keep all segments in playlist
  -hls_segment_filename 'segment_%03d.ts' \
  output.m3u8
```

### Multi-Bitrate HLS (ABR Ladder)

```bash
ffmpeg -i input.mp4 \
  -filter_complex \
  "[v:0]split=3[vtemp001][vtemp002][vtemp003]; \
   [vtemp001]scale=w=1280:h=720[vout001]; \
   [vtemp002]scale=w=854:h=480[vout002]; \
   [vtemp003]scale=w=640:h=360[vout003]" \
  -map "[vout001]" -c:v:0 libx264 -b:v:0 2800k -maxrate:v:0 3000k -bufsize:v:0 5600k \
  -map "[vout002]" -c:v:1 libx264 -b:v:1 1400k -maxrate:v:1 1500k -bufsize:v:1 2800k \
  -map "[vout003]" -c:v:2 libx264 -b:v:2 800k -maxrate:v:2 900k -bufsize:v:2 1600k \
  -map a:0 -map a:0 -map a:0 -c:a aac -b:a 128k -ac 2 \
  -f hls \
  -hls_time 6 \
  -hls_playlist_type vod \
  -hls_flags independent_segments \
  -hls_segment_type mpegts \
  -hls_segment_filename "stream_%v/data%03d.ts" \
  -master_pl_name master.m3u8 \
  -var_stream_map "v:0,a:0 v:1,a:1 v:2,a:2" \
  stream_%v.m3u8
```

This creates:
- `master.m3u8` - Master playlist
- `stream_0.m3u8` - 720p playlist
- `stream_1.m3u8` - 480p playlist
- `stream_2.m3u8` - 360p playlist
- `stream_0/data*.ts` - 720p segments
- `stream_1/data*.ts` - 480p segments
- `stream_2/data*.ts` - 360p segments

### Single Command with Audio Groups

**Source:** FFmpeg HLS Documentation

```bash
ffmpeg -re -i in.ts \
  -b:a:0 32k -b:a:1 64k \
  -b:v:0 1000k -b:v:1 3000k \
  -map 0:a -map 0:a -map 0:v -map 0:v \
  -f hls \
  -var_stream_map "a:0,agroup:aud_low a:1,agroup:aud_high v:0,agroup:aud_low v:1,agroup:aud_high" \
  -master_pl_name master.m3u8 \
  http://example.com/live/out_%v.m3u8
```

Creates:
- Low-quality video (1000k) with low-quality audio (32k)
- High-quality video (3000k) with high-quality audio (64k)

## HLS Segment Formats

### MPEG-TS (.ts) - Traditional

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 -c:a aac \
  -f hls \
  -hls_segment_type mpegts \
  output.m3u8
```

**Pros:** Universal compatibility
**Cons:** Slightly larger overhead

### fMP4 (.m4s) - Modern (CMAF)

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 -c:a aac \
  -f hls \
  -hls_segment_type fmp4 \
  output.m3u8
```

**Pros:** Better for DASH compatibility, slightly smaller
**Cons:** Requires HLS version 7+

## Live Streaming HLS

### Live Playlist

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:10
#EXT-X-MEDIA-SEQUENCE:52

#EXTINF:10.0,
segment52.ts
#EXTINF:10.0,
segment53.ts
#EXTINF:10.0,
segment54.ts
```

**Key differences from VOD:**
- No `#EXT-X-ENDLIST` tag
- `#EXT-X-MEDIA-SEQUENCE` increments
- Sliding window (old segments removed)

### Live FFmpeg Command

```bash
ffmpeg -re -i rtmp://live-source \
  -c:v libx264 -preset veryfast -tune zerolatency \
  -c:a aac \
  -f hls \
  -hls_time 2 \                    # Short segments for low latency
  -hls_list_size 5 \               # Keep only 5 segments
  -hls_flags delete_segments \     # Delete old segments
  -hls_segment_filename 'live_%03d.ts' \
  live.m3u8
```

## Low-Latency HLS (LL-HLS)

Apple's extension for <2 second latency.

```m3u8
#EXTM3U
#EXT-X-VERSION:10
#EXT-X-TARGETDURATION:6
#EXT-X-SERVER-CONTROL:CAN-BLOCK-RELOAD=YES,PART-HOLD-BACK=2.0
#EXT-X-PART-INF:PART-TARGET=0.33333

#EXT-X-PROGRAM-DATE-TIME:2022-01-01T00:00:00.000Z
#EXT-X-PART:DURATION=0.33333,URI="segment0_part0.m4s"
#EXT-X-PART:DURATION=0.33333,URI="segment0_part1.m4s"
#EXT-X-PART:DURATION=0.33333,URI="segment0_part2.m4s",INDEPENDENT=YES
#EXTINF:1.0,
segment0.m4s
```

**Key features:**
- Partial segments (0.33s chunks within 1s segments)
- HTTP/2 server push
- Blocking playlist reloads
- Achieves 2-3x latency reduction

## Client-Side ABR Logic

Simplified algorithm clients use:

```javascript
// Pseudocode for HLS client
let currentBandwidth = measureBandwidth();
let bufferLevel = getBufferLevel();

// Select quality variant
let selectedVariant;
if (bufferLevel < 5 seconds) {
  // Low buffer - choose conservative quality
  selectedVariant = variants.filter(v => v.bandwidth < currentBandwidth * 0.7)[0];
} else if (bufferLevel > 30 seconds) {
  // High buffer - can try higher quality
  selectedVariant = variants.filter(v => v.bandwidth < currentBandwidth * 0.9)[0];
} else {
  // Normal - balanced selection
  selectedVariant = variants.filter(v => v.bandwidth < currentBandwidth * 0.8)[0];
}

downloadSegment(selectedVariant.url);
```

## ABR Ladder Design

**Recommended bitrate ladder for 1080p content:**

| Resolution | Bitrate | Use Case |
|------------|---------|----------|
| 1920x1080 | 4500-5000 kbps | High quality, good connection |
| 1280x720 | 2500-2800 kbps | HD, moderate connection |
| 854x480 | 1200-1400 kbps | SD, slower connection |
| 640x360 | 600-800 kbps | Low quality, mobile |
| 426x240 | 300-400 kbps | Very slow connection |

**Audio bitrates:**
- 128 kbps AAC for HD variants
- 96 kbps AAC for SD variants
- 64 kbps AAC for low-quality variants

## JIT HLS Encoding

For on-demand HLS generation:

```bash
# Store master video
# On request for 720p variant:

ffmpeg -i master.mov \
  -c:v libx264 -preset veryfast -crf 23 \
  -vf scale=1280:720 \
  -c:a aac -b:a 128k \
  -f hls -hls_time 6 \
  -hls_segment_filename 'video_id/720p/seg_%03d.ts' \
  video_id/720p/playlist.m3u8

# Cache result for future requests
# Update master playlist dynamically
```

## Debugging HLS

### Validate playlist syntax

```bash
# Use Apple's mediastreamvalidator
mediastreamvalidator http://example.com/master.m3u8

# Manual inspection
curl http://example.com/master.m3u8
```

### Analyze segments

```bash
# Check segment duration
ffprobe -v error -show_entries format=duration \
  -of default=noprint_wrappers=1:nokey=1 segment0.ts

# Check keyframes
ffprobe -v error -select_streams v:0 -show_entries \
  frame=pict_type -of csv segment0.ts | grep I
```

### Test playback

```bash
# Play with VLC
vlc http://example.com/master.m3u8

# Play with ffplay
ffplay http://example.com/master.m3u8
```

## Common Issues

**Buffering:** Increase segment size, optimize encoding
**Quality switches:** Adjust ABR ladder bitrate gaps
**Sync issues:** Ensure closed GOPs (`-flags +cgop`)
**Compatibility:** Use H.264 baseline/main profile, AAC-LC audio

## Next Steps
- [[DASH Protocol Deep Dive]] - Compare with DASH
- [[FFmpeg Deep Dive]] - HLS generation details
- [[Building a JIT Encoding Service]] - On-demand HLS generation
- [[Client-Side ABR Implementation]] - Player-side logic

---

**Related:** [[Just-In-Time Video Encoding - Deep Dive]] | [[Streaming Formats]]
