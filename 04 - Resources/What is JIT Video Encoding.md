# What is JIT Video Encoding?

**Created:** 2026-01-01
**Tags:** #jit #video-encoding #concept #foundation

## Core Concept

**Just-In-Time (JIT) Video Encoding** = Encoding video on-demand when a user requests it, rather than pre-encoding all possible formats ahead of time.

## The Problem JIT Solves

### Traditional Approach (Pre-Encoding)
- Upload one master video
- Immediately encode to ALL possible formats:
  - Multiple resolutions (4K, 1080p, 720p, 480p, 360p, 240p)
  - Multiple bitrates for each resolution
  - Multiple codecs (H.264 for compatibility, H.265 for efficiency, VP9 for web)
  - Multiple container formats
- **Result:** 20-50+ versions of each video stored
- **Cost:** Massive storage requirements
- **Waste:** Most versions never watched (long-tail problem)

### JIT Approach
- Upload one master video
- Encode formats **only when requested** by users
- Cache popular formats, delete rarely-used ones
- **Result:** Store only what's actually needed
- **Cost:** Less storage, more compute
- **Efficiency:** Optimized for actual usage patterns

## When Does JIT Make Sense?

### Good Fit for JIT
- **Large catalogs** with long-tail content (millions of videos, most rarely viewed)
- **User-generated content** platforms (YouTube, Vimeo)
- **Niche content** where viewing patterns are unpredictable
- **Cost-sensitive** applications (storage is expensive at scale)
- **Fast upload-to-playback** requirements

### Bad Fit for JIT
- **High-traffic live streams** (everyone watching same thing = pre-encode)
- **Guaranteed popular content** (Netflix new releases = pre-encode)
- **Low-latency requirements** (can't wait for encoding)
- **Limited compute** resources

## How JIT Encoding Works

```
User Request Flow:
1. User clicks play on video
2. Client requests specific format (e.g., 720p H.264)
3. Server checks cache - is this format available?
   YES → Serve from cache immediately
   NO  → Trigger encoding job
4. Encoder transcodes on-demand from master
5. Stream segments as they're encoded (or wait for completion)
6. Cache result for future requests
7. Evict cache based on usage (LRU, TTL, popularity)
```

## Key Components

### 1. Master Storage
- High-quality source video (uncompressed or mezzanine format)
- Single source of truth

### 2. Encoding Service
- On-demand transcoding workers
- Scalable (spin up/down based on demand)
- Fast encoding presets vs quality trade-offs

### 3. Cache Layer
- Temporary storage for popular formats
- Cache policies (what to keep, what to evict)
- Geographic distribution (CDN edge caching)

### 4. Request Router
- Decides: serve cache vs trigger encode
- Queues encoding jobs
- Handles concurrent requests for same format

## Trade-offs

| Aspect | Pre-Encoding | JIT Encoding |
|--------|--------------|--------------|
| Storage Cost | Very High | Low |
| Compute Cost | Upfront (one-time) | Ongoing (per-request) |
| First-Play Latency | Instant | Potentially delayed |
| Quality | Best (can use slow, high-quality presets) | Faster presets needed |
| Complexity | Simple | Complex (caching, queuing, scaling) |
| Scalability | Storage-bound | Compute-bound |

## Hybrid Approaches

Many platforms use **both**:
- Pre-encode popular formats (720p H.264) for instant playback
- JIT encode rare formats (4K VP9) on-demand
- Pre-encode new releases, JIT encode catalog content
- Predictive encoding (encode based on likely demand)

## Real-World Examples

### YouTube
- Uploads → JIT encode initially for fast upload-to-publish
- Popular videos → Gradually pre-encode more formats
- Rare videos → Keep only frequently-requested formats

### Netflix
- New releases → Pre-encode everything (guaranteed popular)
- Catalog content → Hybrid approach
- Per-title encoding optimization

### User-Generated Platforms
- Heavy JIT usage (can't pre-encode billions of videos)
- Smart caching based on view patterns

## To Explore Further
- [[JIT vs Pre-Encoding Trade-offs]]
- [[On-Demand Transcoding Architecture]]
- [[Caching Strategies for JIT]]
- [[Cost Analysis - Storage vs Compute]]

---

**Related:** [[Just-In-Time Video Encoding - Deep Dive]] | [[Video Codecs Overview]]
