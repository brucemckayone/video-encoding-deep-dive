# FFmpeg Deep Dive

**Created:** 2026-01-01
**Tags:** #ffmpeg #implementation #transcoding #streaming
**Context7:** `/websites/ffmpeg_ffmpeg-all`

## What is FFmpeg?

FFmpeg is the industry-standard multimedia framework for:
- **Encoding** - Convert raw video to compressed formats
- **Decoding** - Convert compressed video to raw frames
- **Transcoding** - Convert between different formats/codecs
- **Streaming** - Generate HLS/DASH adaptive streams
- **Filtering** - Process video (resize, crop, effects)
- **Muxing/Demuxing** - Wrap/unwrap audio+video in containers

**Used by:** YouTube, Netflix, VLC, Chrome, Firefox, OBS, and basically everyone.

## Installation

```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
apt-get install ffmpeg

# Verify installation
ffmpeg -version
ffprobe -version
```

## Basic Concepts

### FFmpeg Architecture
```
Input → Demuxer → Decoder → Encoder → Muxer → Output
         ↓         ↓         ↓         ↓
     Container   Codec   Processing  Container
```

### Common Commands

**Convert container format (no re-encoding):**
```bash
ffmpeg -i input.mkv -c copy output.mp4
```

**Transcode video:**
```bash
ffmpeg -i input.mp4 -c:v libx264 -c:a aac output.mp4
```

**Get file information:**
```bash
ffprobe -v quiet -print_format json -show_format -show_streams input.mp4
```

## HLS Streaming Generation

**Source:** FFmpeg Documentation (`/websites/ffmpeg_ffmpeg-all`)

### Basic HLS Output

```bash
# Generate HLS segments and playlist
ffmpeg -i in.mkv \
  -c:v h264 \
  -flags +cgop \
  -g 30 \
  -hls_time 1 \
  out.m3u8
```

**Key parameters:**
- `-c:v h264` - Use H.264 codec
- `-flags +cgop` - Closed GOP (required for HLS)
- `-g 30` - GOP size (keyframe every 30 frames)
- `-hls_time 1` - 1-second segments

This generates:
- `out.m3u8` - Playlist file
- `out0.ts`, `out1.ts`, etc. - Segment files

### Multi-Bitrate HLS (Adaptive Streaming)

**Source:** Context7 `/websites/ffmpeg_ffmpeg-all`

```bash
# Create multiple quality variants with audio groups
ffmpeg -re -i in.ts \
  -b:a:0 32k -b:a:1 64k \
  -b:v:0 1000k -b:v:1 3000k \
  -map 0:a -map 0:a -map 0:v -map 0:v \
  -f hls \
  -var_stream_map "a:0,agroup:aud_low a:1,agroup:aud_high v:0,agroup:aud_low v:1,agroup:aud_high" \
  -master_pl_name master.m3u8 \
  http://example.com/live/out_%v.m3u8
```

This creates an adaptive bitrate ladder:
- **Audio:** 32 kbps (low), 64 kbps (high)
- **Video:** 1000 kbps, 3000 kbps
- **Output:** `master.m3u8` pointing to variant streams

### Example HLS Master Playlist Structure

```m3u8
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=150000,RESOLUTION=416x234,CODECS="avc1.42e00a,mp4a.40.2"
http://example.com/low/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=640000,RESOLUTION=640x360,CODECS="avc1.42e00a,mp4a.40.2"
http://example.com/high/index.m3u8
```

## DASH Streaming Generation

**Source:** FFmpeg DASH muxer documentation

### Real-time DASH Output

```bash
ffmpeg -re -i <input> \
  -map 0 -map 0 \
  -c:a libfdk_aac -c:v libx264 \
  -b:v:0 800k -profile:v:0 main \
  -b:v:1 300k -s:v:1 320x170 -profile:v:1 baseline \
  -ar:a:1 22050 \
  -bf 1 -keyint_min 120 -g 120 -sc_threshold 0 -b_strategy 0 \
  -use_timeline 1 -use_template 1 -window_size 5 \
  -adaptation_sets "id=0,streams=v id=1,streams=a" \
  -f dash /path/to/out.mpd
```

**Key parameters:**
- `-map 0 -map 0` - Duplicate input stream for two qualities
- `-b:v:0 800k` - First stream: 800 kbps video
- `-b:v:1 300k` - Second stream: 300 kbps video
- `-s:v:1 320x170` - Second stream resolution
- `-window_size 5` - Keep only 5 segments (for live)
- `-use_timeline 1` - Use timeline in MPD
- `-adaptation_sets` - Group audio/video separately

Output: `out.mpd` manifest + segment files

### WebM DASH Manifest

```bash
ffmpeg -f webm_dash_manifest -i video1.webm \
       -f webm_dash_manifest -i video2.webm \
       -f webm_dash_manifest -i audio1.webm \
       -f webm_dash_manifest -i audio2.webm \
       -map 0 -map 1 -map 2 -map 3 \
       -c copy \
       -f webm_dash_manifest \
       -adaptation_sets "id=0,streams=0,1 id=1,streams=2,3" \
       manifest.xml
```

## Transcoding for ABR Ladder

### Creating Multiple Quality Versions

```bash
# 1080p version
ffmpeg -i input.mp4 -c:v libx264 -preset medium -crf 23 \
  -vf scale=1920:1080 -c:a aac -b:a 128k output_1080p.mp4

# 720p version
ffmpeg -i input.mp4 -c:v libx264 -preset medium -crf 23 \
  -vf scale=1280:720 -c:a aac -b:a 128k output_720p.mp4

# 480p version
ffmpeg -i input.mp4 -c:v libx264 -preset medium -crf 23 \
  -vf scale=854:480 -c:a aac -b:a 96k output_480p.mp4
```

### Single Command Multi-Quality

```bash
ffmpeg -i input.mp4 \
  -filter_complex \
  "[0:v]split=3[v1][v2][v3]; \
   [v1]scale=1920:1080[v1out]; \
   [v2]scale=1280:720[v2out]; \
   [v3]scale=854:480[v3out]" \
  -map "[v1out]" -c:v:0 libx264 -b:v:0 5000k -map 0:a -c:a:0 aac -b:a:0 128k output_1080p.mp4 \
  -map "[v2out]" -c:v:1 libx264 -b:v:1 2800k -map 0:a -c:a:1 aac -b:a:1 128k output_720p.mp4 \
  -map "[v3out]" -c:v:2 libx264 -b:v:2 1400k -map 0:a -c:a:2 aac -b:a:2 96k output_480p.mp4
```

## Advanced Encoding Parameters

### H.264 Encoding Options

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 \
  -preset medium \        # slower = better quality (ultrafast to veryslow)
  -crf 23 \              # quality (18=visually lossless, 23=default, 28=lower)
  -profile:v high \      # H.264 profile (baseline, main, high)
  -level 4.0 \           # H.264 level (compatibility)
  -g 48 \                # GOP size (keyframe interval)
  -keyint_min 48 \       # Minimum GOP size
  -sc_threshold 0 \      # Disable scene cut detection
  -c:a aac -b:a 128k \
  output.mp4
```

### Two-Pass Encoding (Better Quality)

```bash
# Pass 1 - analyze
ffmpeg -i input.mp4 -c:v libx264 -preset slow -b:v 2500k \
  -pass 1 -f null /dev/null

# Pass 2 - encode with statistics
ffmpeg -i input.mp4 -c:v libx264 -preset slow -b:v 2500k \
  -pass 2 -c:a aac -b:a 128k output.mp4
```

## Filters and Processing

### Resize Video

```bash
# Scale to 720p (maintain aspect ratio)
ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4

# Scale with padding (letterbox)
ffmpeg -i input.mp4 -vf "scale=1280:720:force_original_aspect_ratio=decrease,pad=1280:720:(ow-iw)/2:(oh-ih)/2" output.mp4
```

### Extract Segments

```bash
# Extract 10 seconds starting at 00:05:00
ffmpeg -i input.mp4 -ss 00:05:00 -t 10 -c copy output.mp4
```

### Concatenate Videos

```bash
# Create file list
echo "file 'input1.mp4'" > list.txt
echo "file 'input2.mp4'" >> list.txt

# Concatenate
ffmpeg -f concat -safe 0 -i list.txt -c copy output.mp4
```

## Performance Tips

**Hardware Acceleration:**
```bash
# NVIDIA GPU encoding
ffmpeg -i input.mp4 -c:v h264_nvenc -preset fast output.mp4

# Apple VideoToolbox (macOS)
ffmpeg -i input.mp4 -c:v h264_videotoolbox output.mp4

# Intel Quick Sync
ffmpeg -i input.mp4 -c:v h264_qsv output.mp4
```

**Multi-threading:**
```bash
# Use all CPU cores
ffmpeg -i input.mp4 -threads 0 -c:v libx264 output.mp4
```

## JIT Encoding Application

For just-in-time encoding, you would:

1. **Store master video** in high-quality mezzanine format
2. **On request**, transcode to desired format:
   ```bash
   ffmpeg -i master.mov -c:v libx264 -preset veryfast \
     -crf 23 -vf scale=1280:720 -c:a aac output_720p.mp4
   ```
3. **Cache result** for future requests
4. **Use fast presets** (`veryfast`, `faster`) to minimize latency

## Next Steps
- [[Building a JIT Encoding Service]] - Architecture and implementation
- [[x265 Encoding Guide]] - HEVC encoding
- [[Streaming Formats]] - HLS and DASH deep dive
- [[Transcoding Pipeline Design]] - Production-ready systems

---

**Related:** [[Just-In-Time Video Encoding - Deep Dive]] | [[Video Fundamentals]]
