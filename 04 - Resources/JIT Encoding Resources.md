# JIT Encoding Resources

**Tags:** #resources #video-encoding #references

## Essential Reading

### Video Encoding Fundamentals
- [ ] "Digital Video Introduction" - xiph.org
- [ ] H.264/AVC specification (ITU-T Rec. H.264)
- [ ] "The H.264 Advanced Video Compression Standard" by Iain Richardson
- [ ] FFmpeg documentation and wiki

### JIT & Streaming Architecture
- [ ] "Video Encoding at Scale" - YouTube Engineering Blog
- [ ] "Per-Title Encoding Optimization" - Netflix Tech Blog
- [ ] "Adaptive Streaming" - Apple HLS specification
- [ ] DASH (Dynamic Adaptive Streaming over HTTP) spec

### Academic Papers
- Research papers on rate-distortion optimization
- Papers on perceptual quality metrics (VMAF, SSIM, PSNR)
- Content-aware encoding research

## Tools & Libraries

### Encoders & Frameworks
- **FFmpeg** (`/websites/ffmpeg_ffmpeg-all`)
  - Complete multimedia framework - encode, decode, transcode, stream
  - 991+ code snippets in Context7 documentation
  - Use for: HLS/DASH generation, adaptive bitrate encoding, format conversion
  - See: [[FFmpeg Deep Dive]] for implementation details

- **x264** - H.264/AVC encoder (reference implementation)
  - Industry standard for H.264 encoding
  - Used by YouTube, Netflix, and most streaming platforms

- **x265** (`/videolan/x265`)
  - HEVC/H.265 encoder - 50% better compression than H.264
  - 553 code snippets available
  - Supports CRF, ABR, CQP rate control modes
  - See: [[x265 Encoding Guide]] for examples

- **libvpx** - VP8/VP9 encoder (Google)
- **SVT-AV1** - Scalable Video Technology for AV1 (next-gen codec)
- **libav.js** (`/yahweasel/libav.js`)
  - WebAssembly FFmpeg for browser-based encoding
  - 147 code examples for transcoding pipelines

### Multimedia Frameworks
- **GStreamer** (`/gstreamer/gstreamer`)
  - Pipeline-based multimedia framework
  - 2215+ code snippets
  - Great for: complex transcoding pipelines, live streaming
  - Thread-safe, modular architecture

- **FFmpeg libavcodec/libavformat**
  - Low-level libraries for custom video tools
  - Direct codec access, format handling

### Analysis Tools
- **ffprobe** - Media file analysis (metadata, streams, codecs)
- **MediaInfo** - Detailed codec information
- **VLC** - Playback and stream analysis
- **VMAF** - Netflix's perceptual quality metric

## Online Resources
- FFmpeg wiki and documentation
- Doom9 forums (video encoding community)
- VideoLAN documentation
- Streaming video alliance
- Stack Overflow video tag

## YouTube Channels / Videos
- Channels explaining video compression
- Conference talks on streaming infrastructure

## Repositories to Study
- **FFmpeg** (github.com/FFmpeg/FFmpeg)
  - Core encoding/decoding implementations
  - libavcodec - codec implementations
  - libavformat - container format handling

- **x264** (code.videolan.org/videolan/x264)
  - Reference H.264 encoder implementation
  - Rate-distortion optimization algorithms

- **x265** (`/videolan/x265`)
  - HEVC encoder with extensive documentation
  - 553 code examples available

- **OBS Studio** (github.com/obsproject/obs-studio)
  - Real-time streaming and recording
  - JIT encoding for live streams

- **Shaka Player** (github.com/shaka-project/shaka-player)
  - Client-side DASH/HLS playback
  - Adaptive bitrate logic

- **video.js/http-streaming** (`/videojs/http-streaming`)
  - HLS/DASH player implementation
  - 150 code snippets for streaming playback

- **libav.js** (`/yahweasel/libav.js`)
  - Browser-based transcoding
  - Complete transcode pipeline examples

## Documentation to Bookmark

### Official Specs
- **HLS Specification** (`/websites/developer_apple_http-live-streaming`)
  - Apple's HTTP Live Streaming protocol
  - 243 code examples for playlists, segments, adaptive streaming
  - Master/variant playlist structures

- **DASH Spec** (MPEG-DASH ISO/IEC 23009-1:2014)
  - Dynamic Adaptive Streaming over HTTP
  - FFmpeg DASH muxer documentation

- **FFmpeg Documentation** (`/websites/ffmpeg_ffmpeg-all`)
  - Complete command-line reference
  - 991 code snippets for all operations

### Encoder Documentation
- x265 CLI options and presets
- x264 encoding guide
- VP9 encoding guide (Google)
- AV1 encoding guide (AOMedia)

### Streaming Protocols
- Apple HLS authoring specification
- CMAF (Common Media Application Format)
- SRT (Secure Reliable Transport) for low-latency

## Experiments to Try
- Encode same video with different codecs, compare
- Build ABR ladder, test at different network speeds
- Profile encoding performance (CPU, GPU, latency)
- Implement segment caching strategy

## Questions to Answer
- When does JIT encoding make sense vs pre-encoding?
- How do Netflix/YouTube decide encoding parameters?
- What's the optimal segment duration for HLS/DASH?
- How to balance quality, bitrate, and encoding speed?
- GPU vs CPU encoding trade-offs?

---

**Related:** [[Just-In-Time Video Encoding - Deep Dive]]
