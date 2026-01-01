# Video Fundamentals

**Created:** 2026-01-01
**Tags:** #foundation #video-basics #learning

## What is Video?

Video = Sequence of still images (frames) displayed rapidly to create illusion of motion

**Frame Rate** = How many frames per second (fps)
- 24 fps = Cinema standard
- 30 fps = Television (NTSC)
- 60 fps = Smooth motion (sports, gaming)
- 120+ fps = High frame rate cinema

## Digital Video Basics

### 1. Resolution
**Pixels** = Individual dots that make up an image
**Resolution** = Width × Height in pixels

Common resolutions:
- 8K: 7680×4320 (33.2 megapixels per frame!)
- 4K/UHD: 3840×2160 (8.3 MP)
- 1080p/Full HD: 1920×1080 (2.1 MP)
- 720p/HD: 1280×720 (0.9 MP)
- 480p/SD: 854×480
- 360p: 640×360
- 240p: 426×240

### 2. Color Representation

Each pixel stores color information. Common formats:

**RGB** (Red, Green, Blue)
- Each component: 0-255 (8 bits)
- Total: 24 bits per pixel
- Used in: Computer graphics, displays

**YUV/YCbCr** (Luma + Chroma)
- Y = Brightness (luma)
- U/V (Cb/Cr) = Color information (chroma)
- Why? Human eye more sensitive to brightness than color
- **Chroma subsampling** = Store less color data to save space

Chroma Subsampling:
- **4:4:4** = Full color (no subsampling)
- **4:2:2** = Half horizontal color resolution (production)
- **4:2:0** = Half horizontal + half vertical (streaming, most common)

### 3. Bit Depth
How many bits per color component?
- **8-bit** = 256 levels per channel (16.7M colors) - standard
- **10-bit** = 1024 levels per channel (1.07B colors) - HDR, professional
- **12-bit** = 4096 levels per channel - cinema

## Raw Video Size Calculation

Example: 1 minute of 1080p video at 30fps, uncompressed

```
Resolution: 1920 × 1080 pixels
Frame rate: 30 fps
Color: 4:2:0, 8-bit (12 bits per pixel average)
Time: 60 seconds

Calculation:
1920 × 1080 = 2,073,600 pixels per frame
2,073,600 × 1.5 bytes (12 bits) = 3,110,400 bytes per frame
3,110,400 × 30 fps = 93,312,000 bytes per second
93,312,000 × 60 seconds = 5,598,720,000 bytes
= ~5.6 GB per minute! 😱
```

**This is why we need compression!**

## Video Compression - Why?

Raw video is HUGE. Compression reduces file size while maintaining acceptable quality.

**Compression Ratio Examples:**
- Uncompressed 1080p: ~5.6 GB/min
- H.264 High Quality: ~100 MB/min (56× smaller)
- H.264 Streaming: ~20 MB/min (280× smaller)

## Lossy vs Lossless

**Lossless Compression**
- Perfect reconstruction
- Modest compression (2-4×)
- Example: FFV1, FLAC
- Use: Archival, mastering

**Lossy Compression**
- Discards information (human perception-based)
- High compression (20-200×)
- Example: H.264, H.265, VP9
- Use: Streaming, delivery, storage

## Codec vs Container

### Codec (Coder-Decoder)
The algorithm that compresses/decompresses video
- H.264 (AVC)
- H.265 (HEVC)
- VP9
- AV1

### Container (Format)
The file format that wraps encoded video + audio + metadata
- MP4 (MPEG-4 Part 14)
- WebM
- MKV (Matroska)
- MOV (QuickTime)

Example: `.mp4` file with `H.264` video and `AAC` audio

## Bitrate

**Bitrate** = How much data per second of video

Units:
- kbps (kilobits per second)
- Mbps (megabits per second)

Examples:
- YouTube 1080p: ~8 Mbps
- YouTube 720p: ~5 Mbps
- YouTube 480p: ~2.5 Mbps
- Netflix 4K: ~25 Mbps
- Blu-ray: ~40 Mbps

**Variable Bitrate (VBR)** = Adjusts based on complexity
- Complex scenes → Higher bitrate
- Simple scenes → Lower bitrate
- More efficient than CBR

**Constant Bitrate (CBR)** = Fixed bitrate throughout
- Predictable file size
- Less efficient
- Used in streaming (predictable bandwidth)

## Quality Metrics

How do we measure video quality?

**PSNR** (Peak Signal-to-Noise Ratio)
- Mathematical comparison to source
- Doesn't match human perception well
- Fast to compute

**SSIM** (Structural Similarity Index)
- Better matches human perception
- Considers structure/patterns

**VMAF** (Video Multimethod Assessment Fusion)
- Developed by Netflix
- Machine learning-based
- Best correlation with human perception
- Industry standard

## Key Concepts for Encoding

**Rate-Distortion Optimization**
- Trade-off between file size (rate) and quality (distortion)
- Goal: Best quality for target bitrate

**Encoding Presets**
- Fast encoding (less compression efficiency)
- Slow encoding (better compression, higher quality)
- Trade-off: Time vs quality

**Constant Rate Factor (CRF)**
- Quality-based encoding
- Lower CRF = Higher quality (18 = visually lossless, 23 = default, 28 = lower quality)

## Next Steps
- [[Video Codecs Overview]] - Learn about H.264, H.265, VP9, AV1
- [[Codec Internals - How Compression Works]] - Deep dive into compression algorithms
- [[Streaming Formats]] - HLS, DASH, and delivery

---

**Related:** [[Just-In-Time Video Encoding - Deep Dive]]
