# x265 Encoding Guide - HEVC/H.265

**Created:** 2026-01-01
**Tags:** #x265 #hevc #h265 #encoding #implementation
**Context7:** `/videolan/x265` (553 code snippets available)

## What is x265?

**x265** is the open-source H.265/HEVC encoder that achieves **~50% better compression** than H.264 at the same visual quality.

**Trade-off:** Much slower encoding (3-10x slower than x264)

**Use cases:**
- Archival storage (save 50% space)
- 4K/8K streaming (manageable bitrates)
- Platforms where encoding time isn't critical
- Future-proofing content

## Installation

```bash
# macOS
brew install x265

# Ubuntu/Debian
apt-get install x265

# Verify
x265 --version
```

## Rate Control Modes

**Source:** x265 Documentation (`/videolan/x265`)

### 1. CRF (Constant Rate Factor) - RECOMMENDED

Quality-based encoding. Set a quality target, encoder adjusts bitrate.

```bash
# Basic CRF encoding
x265 --preset medium --crf 23 \
  --input input.yuv \
  --input-res 1920x1080 \
  --fps 30 \
  --output output.hevc
```

**CRF values:**
- **18** - Visually lossless (very high quality)
- **23** - Default (good quality)
- **28** - Lower quality (smaller files)
- Range: 0-51 (lower = better quality)

**C API Example:**

```c
x265_param *param = x265_param_alloc();
x265_param_default_preset(param, "medium", NULL);

// Set CRF mode
x265_param_parse(param, "crf", "23");  // Range 0-51

x265_encoder *encoder = x265_encoder_open(param);
```

### 2. ABR (Average Bitrate)

Target a specific bitrate. Better for bandwidth-constrained scenarios.

```bash
x265 --preset medium \
  --bitrate 2000 \        # 2000 kbps target
  --vbv-bufsize 4000 \    # VBV buffer size
  --vbv-maxrate 2500 \    # Maximum bitrate
  --input input.yuv \
  --input-res 1920x1080 \
  --fps 30 \
  --output output.hevc
```

**C API Example:**

```c
x265_param *param = x265_param_alloc();
x265_param_default_preset(param, "medium", NULL);

// ABR mode
x265_param_parse(param, "bitrate", "2000");      // 2000 kbps
x265_param_parse(param, "vbv-bufsize", "4000");  // VBV buffer
x265_param_parse(param, "vbv-maxrate", "2500");  // Max bitrate

x265_encoder *encoder = x265_encoder_open(param);
```

### 3. CQP (Constant Quantization Parameter)

Fixed QP for all frames. Used mainly for research/testing.

```c
x265_param *param = x265_param_alloc();
x265_param_default_preset(param, "medium", NULL);

// CQP mode
x265_param_parse(param, "qp", "28");  // Fixed QP value

x265_encoder *encoder = x265_encoder_open(param);
```

## Encoding Presets

Presets balance **encoding speed** vs **compression efficiency**.

```
ultrafast → superfast → veryfast → faster → fast → medium → slow → slower → veryslow → placebo
  ↑                                                                                      ↑
FASTEST                                                                              SLOWEST
WORST COMPRESSION                                                          BEST COMPRESSION
```

**Typical usage:**
- **ultrafast/veryfast** - Live streaming, JIT encoding (need speed)
- **medium** - Default, good balance (4-6x slower than ultrafast)
- **slow/slower** - Pre-encoding, archival (best compression)
- **veryslow** - Professional production
- **placebo** - Don't use (marginal gains, MUCH slower)

### Preset Comparison

```bash
# Fast encoding (JIT use case)
x265 --preset veryfast --crf 23 --input input.yuv --output fast.hevc

# Balanced
x265 --preset medium --crf 23 --input input.yuv --output balanced.hevc

# High quality archival
x265 --preset slow --crf 18 --input input.yuv --output archive.hevc
```

## Two-Pass Encoding

**Best quality for target bitrate.** First pass analyzes, second pass encodes optimally.

**C API Example:**

```c
x265_param *param = x265_param_alloc();
x265_param_default_preset(param, "medium", NULL);

// First pass - fast analysis
x265_param_parse(param, "pass", "1");
x265_param_parse(param, "stats", "pass1.log");
x265_param_parse(param, "bitrate", "3000");
x265_param_parse(param, "slow-firstpass", "0");  // Fast first pass

x265_encoder *encoder = x265_encoder_open(param);
// ... encode first pass ...
x265_encoder_close(encoder);

// Second pass - final encode
x265_param_default_preset(param, "medium", NULL);
x265_param_parse(param, "pass", "2");
x265_param_parse(param, "stats", "pass1.log");
x265_param_parse(param, "bitrate", "3000");

encoder = x265_encoder_open(param);
// ... encode second pass ...
x265_encoder_close(encoder);
x265_param_free(param);
```

**FFmpeg command:**

```bash
# Pass 1
ffmpeg -i input.mp4 -c:v libx265 -preset medium -b:v 3000k \
  -x265-params pass=1:stats=pass1.log -f null /dev/null

# Pass 2
ffmpeg -i input.mp4 -c:v libx265 -preset medium -b:v 3000k \
  -x265-params pass=2:stats=pass1.log -c:a aac output.mp4
```

## Adaptive Quantization (AQ)

Allocates more bits to complex regions, fewer to simple regions.

```c
x265_param *param = x265_param_alloc();
x265_param_default_preset(param, "medium", NULL);

// Enable adaptive quantization
x265_param_parse(param, "aq-mode", "3");      // Auto-variance AQ
x265_param_parse(param, "aq-strength", "1.0"); // AQ strength

x265_encoder *encoder = x265_encoder_open(param);
```

**AQ Modes:**
- **0** - Disabled
- **1** - Variance AQ (default)
- **2** - Auto-variance AQ
- **3** - Auto-variance with bias to dark scenes

## Using x265 with FFmpeg

### Basic Transcode

```bash
ffmpeg -i input.mp4 -c:v libx265 -preset medium -crf 23 -c:a aac output.mp4
```

### Multi-Quality ABR Ladder (HEVC)

```bash
# 4K version
ffmpeg -i input.mp4 -c:v libx265 -preset medium -crf 20 \
  -vf scale=3840:2160 -c:a aac -b:a 192k output_4k.mp4

# 1080p version
ffmpeg -i input.mp4 -c:v libx265 -preset medium -crf 23 \
  -vf scale=1920:1080 -c:a aac -b:a 128k output_1080p.mp4

# 720p version
ffmpeg -i input.mp4 -c:v libx265 -preset medium -crf 24 \
  -vf scale=1280:720 -c:a aac -b:a 128k output_720p.mp4
```

### Advanced Options

```bash
ffmpeg -i input.mp4 \
  -c:v libx265 \
  -preset slow \
  -crf 22 \
  -x265-params \
    aq-mode=3:\
    aq-strength=1.0:\
    log-level=info:\
    pools=8 \
  -pix_fmt yuv420p10le \   # 10-bit encoding (better quality)
  -c:a aac -b:a 128k \
  output.mp4
```

## H.265 vs H.264 Comparison

```bash
# Encode same source with both codecs

# H.264
ffmpeg -i input.mp4 -c:v libx264 -preset medium -crf 23 \
  -c:a aac output_h264.mp4

# H.265
ffmpeg -i input.mp4 -c:v libx265 -preset medium -crf 23 \
  -c:a aac output_h265.mp4

# Compare file sizes
ls -lh output_h264.mp4 output_h265.mp4

# Compare quality
ffmpeg -i output_h264.mp4 -i output_h265.mp4 -lavfi \
  "[0:v][1:v]psnr=stats_file=psnr.log" -f null -
```

**Expected result:** H.265 file ~50% smaller at similar quality

## Hardware Acceleration

### NVIDIA NVENC HEVC

```bash
ffmpeg -i input.mp4 -c:v hevc_nvenc -preset fast -rc vbr -cq 23 \
  -c:a aac output.mp4
```

### Apple VideoToolbox HEVC (macOS)

```bash
ffmpeg -i input.mp4 -c:v hevc_videotoolbox -b:v 5000k \
  -c:a aac output.mp4
```

### Intel Quick Sync HEVC

```bash
ffmpeg -i input.mp4 -c:v hevc_qsv -preset medium -global_quality 23 \
  -c:a aac output.mp4
```

**Trade-off:** Hardware encoding is 5-20x faster but produces larger files (~20-30% bigger) than software encoding at same quality.

## JIT Encoding with x265

For on-demand encoding, use **fast presets** to minimize latency:

```bash
# JIT-optimized x265 encoding
ffmpeg -i master.mov \
  -c:v libx265 \
  -preset veryfast \        # Fast encoding
  -crf 23 \
  -vf scale=1920:1080 \
  -c:a aac -b:a 128k \
  output_1080p.mp4
```

**Encoding time comparison (1080p video):**
- `ultrafast`: ~0.5x realtime
- `veryfast`: ~1x realtime
- `medium`: ~4x realtime
- `slow`: ~10x realtime

## Optimal Settings by Use Case

### Live Streaming
```bash
--preset ultrafast --tune zerolatency --crf 23
```

### JIT On-Demand Encoding
```bash
--preset veryfast --crf 23
```

### Pre-Encoding for VOD
```bash
--preset slow --crf 20
```

### Archival Storage
```bash
--preset veryslow --crf 18
```

### 4K/8K Content
```bash
--preset medium --crf 20 --pix_fmt yuv420p10le
```

## Debugging and Analysis

### Check encoding statistics

```bash
x265 --preset medium --crf 23 --csv stats.csv \
  --input input.yuv --output output.hevc

# View stats
cat stats.csv
```

### Analyze HEVC bitstream

```bash
ffprobe -v quiet -show_streams -print_format json output.hevc
```

## Common Issues

**Slow encoding:** Use faster presets or hardware acceleration
**Large files:** Increase CRF value or use two-pass ABR
**Compatibility:** Use Main profile, 4:2:0 chroma, 8-bit (not 10-bit)
**Playback issues:** Not all devices support HEVC - test on target platform

## Next Steps
- [[FFmpeg Deep Dive]] - Integration with FFmpeg
- [[Video Codecs Overview]] - Codec comparison
- [[Building a JIT Encoding Service]] - Production architecture
- [[Rate Control Strategies]] - Advanced rate control

---

**Related:** [[Just-In-Time Video Encoding - Deep Dive]] | [[Video Fundamentals]]
