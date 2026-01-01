# Building a JIT Encoding Service - Production Architecture

**Created:** 2026-01-01
**Tags:** #jit #architecture #system-design #production #implementation
**Level:** Advanced - Implementation Guide

## Table of Contents
1. [System Architecture Overview](#system-architecture)
2. [Request Flow](#request-flow)
3. [Components Deep Dive](#components)
4. [Caching Strategy](#caching-strategy)
5. [Scaling Considerations](#scaling)
6. [Implementation Examples](#implementation)
7. [Performance Optimization](#performance)
8. [Cost Analysis](#cost-analysis)

---

## System Architecture Overview

### The Complete System

```
┌──────────────────────────────────────────────────────────────┐
│                        CDN Edge Nodes                        │
│  (Geographic distribution, cache HLS segments)               │
└────────────────┬─────────────────────────────────────────────┘
                 │ Cache miss
                 ↓
┌──────────────────────────────────────────────────────────────┐
│                   Load Balancer / API Gateway                │
└────────────────┬─────────────────────────────────────────────┘
                 │
    ┌────────────┼────────────┐
    ↓            ↓            ↓
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Request │  │ Request │  │ Request │  Request Handler
│ Handler │  │ Handler │  │ Handler │  (Stateless)
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┼────────────┘
                  ↓
     ┌────────────────────────┐
     │   Cache Layer (Redis)   │
     │  - Segment cache        │
     │  - Playlist cache       │
     │  - Job status           │
     └────────────┬────────────┘
                  │ Cache miss
                  ↓
     ┌────────────────────────┐
     │   Job Queue (RabbitMQ) │
     │  - Encoding jobs        │
     │  - Priority queues      │
     └────────────┬────────────┘
                  │
    ┌─────────────┼─────────────┐
    ↓             ↓             ↓
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Encoder │  │ Encoder │  │ Encoder │  Encoding Workers
│ Worker  │  │ Worker  │  │ Worker  │  (Horizontally scalable)
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┼────────────┘
                  ↓
     ┌────────────────────────┐
     │   Object Storage (S3)  │
     │  - Master videos        │
     │  - Encoded segments     │
     │  - Metadata             │
     └────────────────────────┘
```

### Key Design Principles

1. **Stateless request handlers** - Easy horizontal scaling
2. **Centralized cache** - Redis for fast access
3. **Async encoding** - Queue-based job processing
4. **Storage separation** - S3 for permanent storage
5. **CDN integration** - Edge caching for global delivery

---

## Request Flow

### Scenario 1: Cache Hit (Fast Path)

```
User requests: /video/abc123/720p/playlist.m3u8

1. CDN checks cache → HIT ✓
2. Return cached playlist (< 10ms)

User requests: /video/abc123/720p/segment_005.ts

1. CDN checks cache → HIT ✓
2. Return cached segment (< 50ms)
```

**Total latency:** ~60ms (CDN cache hit)

### Scenario 2: Cache Miss - Segment Exists (Medium Path)

```
User requests: /video/abc123/1080p/segment_010.ts

1. CDN checks cache → MISS
2. Request hits load balancer
3. Request handler checks Redis → MISS
4. Request handler checks S3 → EXISTS ✓
5. Fetch from S3 (50-200ms)
6. Store in Redis cache
7. Store in CDN edge cache
8. Return to user

Total: 300-500ms (first request)
Subsequent: < 50ms (cached)
```

### Scenario 3: Cache Miss - Needs Encoding (Slow Path)

```
User requests: /video/abc123/480p/playlist.m3u8 (never requested before)

1. CDN → MISS
2. Load balancer → Request Handler
3. Redis cache → MISS
4. S3 check → DOES NOT EXIST

Request handler:
5. Check if encoding job already in progress (Redis lock)
   - If yes: Poll job status, wait for completion
   - If no: Create new encoding job

6. Enqueue job in RabbitMQ:
   {
     job_id: "job_xyz789",
     video_id: "abc123",
     quality: "480p",
     priority: "high",  // User is waiting!
     created_at: timestamp
   }

7. Return HTTP 202 Accepted OR wait for job completion

Encoding worker:
8. Pick up job from queue
9. Download master from S3
10. Transcode to 480p with FFmpeg
11. Segment into HLS chunks
12. Upload segments to S3
13. Generate playlist
14. Update Redis cache
15. Mark job complete

16. Request handler gets notification → returns to user

Total: 5-60 seconds (depending on video length and encoding preset)
```

### Scenario 4: Concurrent Requests for Same Variant

```
100 users simultaneously request: /video/abc123/360p/playlist.m3u8

Problem: Without coordination, spawn 100 duplicate encoding jobs!

Solution: Distributed lock (Redis)

Request Handler pseudocode:
```python
async def handle_request(video_id, quality):
    # Check cache
    if segment := cache.get(f"{video_id}:{quality}:playlist"):
        return segment

    # Try to acquire lock for this video+quality
    lock_key = f"encode_lock:{video_id}:{quality}"
    job_key = f"encode_job:{video_id}:{quality}"

    if redis.set(lock_key, "locked", nx=True, ex=300):  # 5 min TTL
        # We got the lock - we're responsible for encoding
        job_id = create_encoding_job(video_id, quality)
        redis.set(job_key, job_id, ex=3600)

        # Wait for encoding or return 202
        return await wait_for_job(job_id, timeout=60)
    else:
        # Someone else is encoding - wait for their job
        job_id = redis.get(job_key)
        if job_id:
            return await wait_for_job(job_id, timeout=60)
        else:
            # Lock exists but no job (race condition recovery)
            time.sleep(1)
            return handle_request(video_id, quality)  # Retry
```

**Result:** Only 1 encoding job for 100 concurrent requests!

---

## Components Deep Dive

### 1. Request Handler (API Service)

**Technology:** Node.js / Go / Python FastAPI

**Responsibilities:**
- Accept HTTP requests for video segments/playlists
- Check multi-level cache (Redis → S3)
- Coordinate encoding jobs
- Return segments or defer to encoding

**Key endpoints:**

```javascript
// GET /video/:videoId/:quality/playlist.m3u8
app.get('/video/:videoId/:quality/playlist.m3u8', async (req, res) => {
    const { videoId, quality } = req.params;

    // Check Redis cache
    let playlist = await redis.get(`playlist:${videoId}:${quality}`);
    if (playlist) {
        res.set('Content-Type', 'application/vnd.apple.mpegurl');
        return res.send(playlist);
    }

    // Check S3
    try {
        playlist = await s3.getObject({
            Bucket: 'encoded-videos',
            Key: `${videoId}/${quality}/playlist.m3u8`
        });

        // Cache for future requests
        await redis.setex(`playlist:${videoId}:${quality}`, 3600, playlist);
        res.set('Content-Type', 'application/vnd.apple.mpegurl');
        return res.send(playlist);
    } catch (err) {
        // Not in S3 - need to encode
    }

    // Trigger encoding
    const jobId = await enqueueEncodingJob(videoId, quality, 'high');

    // Option 1: Wait for result (blocking)
    const result = await waitForJob(jobId, 60000);  // 60s timeout
    if (result.success) {
        return res.send(result.playlist);
    }

    // Option 2: Return 202 Accepted (async)
    res.status(202).json({
        message: 'Encoding in progress',
        jobId: jobId,
        statusUrl: `/jobs/${jobId}/status`,
        estimatedTime: 30  // seconds
    });
});

// GET /video/:videoId/:quality/segment_:num.ts
app.get('/video/:videoId/:quality/segment_:num.ts', async (req, res) => {
    const { videoId, quality, num } = req.params;
    const segmentKey = `${videoId}:${quality}:segment_${num}`;

    // Check Redis cache (segment data)
    let segment = await redis.getBuffer(segmentKey);
    if (segment) {
        res.set('Content-Type', 'video/mp2t');
        return res.send(segment);
    }

    // Check S3
    try {
        segment = await s3.getObject({
            Bucket: 'encoded-videos',
            Key: `${videoId}/${quality}/segment_${num}.ts`
        });

        // Cache segment (with shorter TTL than playlist)
        await redis.setex(segmentKey, 1800, segment);  // 30 min
        res.set('Content-Type', 'video/mp2t');
        return res.send(segment);
    } catch (err) {
        // Segment not found
        res.status(404).json({ error: 'Segment not found' });
    }
});
```

### 2. Job Queue (RabbitMQ / SQS / Redis Queue)

**Why a queue?**
- Decouple request handling from encoding
- Priority management
- Rate limiting (don't overwhelm encoders)
- Retry logic
- Job persistence

**Queue structure:**

```
Priority Queues:
┌──────────────────┐
│  Critical Queue  │  ← Live streams, urgent requests
├──────────────────┤
│   High Queue     │  ← User is actively waiting
├──────────────────┤
│  Normal Queue    │  ← Prefetch, predicted demand
├──────────────────┤
│   Low Queue      │  ← Background, catalog processing
└──────────────────┘
```

**Job payload:**

```json
{
  "job_id": "job_xyz789",
  "video_id": "abc123",
  "source_url": "s3://masters/abc123/master.mov",
  "output_quality": {
    "resolution": "1280x720",
    "bitrate": "2800k",
    "preset": "veryfast",
    "profile": "main"
  },
  "output_format": "hls",
  "segment_duration": 6,
  "output_bucket": "encoded-videos",
  "output_prefix": "abc123/720p/",
  "priority": "high",
  "created_at": "2026-01-01T10:30:00Z",
  "timeout": 300,
  "callback_url": "https://api.example.com/jobs/xyz789/complete"
}
```

### 3. Encoding Workers

**Technology:** Docker containers running FFmpeg

**Worker logic:**

```python
import boto3
import redis
import ffmpeg
import os
from worker_queue import JobQueue

s3 = boto3.client('s3')
cache = redis.Redis()
queue = JobQueue('rabbitmq://localhost')

class EncodingWorker:
    def __init__(self):
        self.temp_dir = '/tmp/encoding'
        os.makedirs(self.temp_dir, exist_ok=True)

    def process_job(self, job):
        """Process a single encoding job"""
        try:
            # Update job status
            self.update_status(job['job_id'], 'downloading')

            # Download master
            master_path = self.download_master(job['source_url'])

            # Update status
            self.update_status(job['job_id'], 'encoding', progress=0)

            # Encode
            output_files = self.encode_video(
                master_path,
                job['output_quality'],
                job['output_format'],
                job['segment_duration'],
                progress_callback=lambda p: self.update_status(
                    job['job_id'], 'encoding', progress=p
                )
            )

            # Upload results
            self.update_status(job['job_id'], 'uploading')
            self.upload_outputs(
                output_files,
                job['output_bucket'],
                job['output_prefix']
            )

            # Cache playlist and segments
            self.cache_outputs(output_files, job)

            # Cleanup
            self.cleanup(master_path, output_files)

            # Mark complete
            self.update_status(job['job_id'], 'complete')

            # Notify callback
            if job.get('callback_url'):
                self.notify_callback(job['callback_url'], job['job_id'], 'success')

            return True

        except Exception as e:
            self.update_status(job['job_id'], 'failed', error=str(e))
            self.notify_callback(job.get('callback_url'), job['job_id'], 'failed')
            return False

    def encode_video(self, input_path, quality, format, segment_duration, progress_callback):
        """Encode video using FFmpeg"""
        output_dir = f"{self.temp_dir}/output"
        os.makedirs(output_dir, exist_ok=True)

        if format == 'hls':
            # HLS encoding
            cmd = [
                'ffmpeg',
                '-i', input_path,
                '-c:v', 'libx264',
                '-preset', quality['preset'],
                '-b:v', quality['bitrate'],
                '-maxrate', quality['bitrate'],
                '-bufsize', str(int(quality['bitrate'].replace('k', '')) * 2) + 'k',
                '-vf', f"scale={quality['resolution']}",
                '-profile:v', quality['profile'],
                '-level', '4.0',
                '-c:a', 'aac',
                '-b:a', '128k',
                '-ar', '48000',
                '-ac', '2',
                '-flags', '+cgop',
                '-g', '48',
                '-keyint_min', '48',
                '-sc_threshold', '0',
                '-f', 'hls',
                '-hls_time', str(segment_duration),
                '-hls_list_size', '0',
                '-hls_segment_type', 'mpegts',
                '-hls_segment_filename', f"{output_dir}/segment_%03d.ts",
                '-hls_playlist_type', 'vod',
                f"{output_dir}/playlist.m3u8"
            ]

            # Execute FFmpeg with progress tracking
            process = ffmpeg.run_async(
                cmd,
                pipe_stderr=True
            )

            # Parse FFmpeg output for progress
            total_duration = self.get_video_duration(input_path)
            for line in process.stderr:
                # Parse: time=00:01:23.45
                if 'time=' in line:
                    time_str = line.split('time=')[1].split()[0]
                    current_time = self.parse_time(time_str)
                    progress = int((current_time / total_duration) * 100)
                    progress_callback(progress)

            # Return output files
            files = {
                'playlist': f"{output_dir}/playlist.m3u8",
                'segments': [
                    f"{output_dir}/segment_{i:03d}.ts"
                    for i in range(self.count_segments(output_dir))
                ]
            }
            return files

    def upload_outputs(self, files, bucket, prefix):
        """Upload encoded files to S3"""
        # Upload playlist
        s3.upload_file(
            files['playlist'],
            bucket,
            f"{prefix}playlist.m3u8",
            ExtraArgs={'ContentType': 'application/vnd.apple.mpegurl'}
        )

        # Upload segments
        for segment in files['segments']:
            s3.upload_file(
                segment,
                bucket,
                f"{prefix}{os.path.basename(segment)}",
                ExtraArgs={'ContentType': 'video/mp2t'}
            )

    def cache_outputs(self, files, job):
        """Cache outputs in Redis for fast access"""
        video_id = job['video_id']
        quality = job['output_quality']['resolution'].replace('x', 'p').split('p')[1] + 'p'

        # Cache playlist (1 hour)
        with open(files['playlist'], 'r') as f:
            cache.setex(
                f"playlist:{video_id}:{quality}",
                3600,
                f.read()
            )

        # Cache segments (30 minutes)
        for segment in files['segments']:
            with open(segment, 'rb') as f:
                segment_name = os.path.basename(segment)
                cache.setex(
                    f"{video_id}:{quality}:{segment_name}",
                    1800,
                    f.read()
                )

    def update_status(self, job_id, status, **kwargs):
        """Update job status in Redis"""
        status_data = {
            'status': status,
            'updated_at': datetime.now().isoformat(),
            **kwargs
        }
        cache.setex(
            f"job_status:{job_id}",
            3600,
            json.dumps(status_data)
        )

# Worker main loop
def main():
    worker = EncodingWorker()

    while True:
        # Fetch job from queue (blocking)
        job = queue.fetch_job(timeout=30)

        if job:
            print(f"Processing job {job['job_id']}")
            success = worker.process_job(job)

            if success:
                queue.ack_job(job)
            else:
                queue.nack_job(job, requeue=True)

if __name__ == '__main__':
    main()
```

### 4. Cache Layer (Redis)

**What to cache:**

```
Key Pattern                              Value                    TTL
────────────────────────────────────────────────────────────────────
playlist:{video_id}:{quality}           M3U8 playlist text        1 hour
{video_id}:{quality}:segment_{num}      Binary segment data       30 min
job_status:{job_id}                     Job status JSON           1 hour
encode_lock:{video_id}:{quality}        Lock marker               5 min
encode_job:{video_id}:{quality}         Job ID                    1 hour
video_metadata:{video_id}               Video metadata JSON       24 hours
```

**Cache eviction policy:** LRU (Least Recently Used)

**Cache sizing:**
```
Typical segment: 1-2 MB
100 concurrent videos × 3 qualities × 100 segments = 30,000 segments
Storage: 30,000 × 1.5 MB = 45 GB

Add 10 GB for playlists and metadata
Total Redis memory: ~60 GB (with overhead)
```

### 5. Object Storage (S3)

**Bucket structure:**

```
s3://master-videos/
  ├─ abc123/
  │   └─ master.mov                     (Original upload)
  ├─ def456/
  │   └─ master.mp4
  └─ ...

s3://encoded-videos/
  ├─ abc123/
  │   ├─ 1080p/
  │   │   ├─ playlist.m3u8
  │   │   ├─ segment_000.ts
  │   │   ├─ segment_001.ts
  │   │   └─ ...
  │   ├─ 720p/
  │   │   └─ ...
  │   ├─ 480p/
  │   │   └─ ...
  │   └─ master_playlist.m3u8           (Points to all qualities)
  └─ ...
```

**S3 lifecycle policies:**
```
- Delete encoded segments after 30 days (re-encode on demand if needed)
- Keep master videos forever
- Transition rarely-accessed segments to Glacier after 7 days
```

---

## Caching Strategy

### Multi-Level Cache Hierarchy

```
Level 1: CDN Edge (CloudFlare, Fastly)
  ↓ (miss, ~50ms)
Level 2: Redis Cache (centralized)
  ↓ (miss, ~200ms)
Level 3: S3 Object Storage
  ↓ (miss, ~30 seconds)
Level 4: On-Demand Encoding
```

### Cache Warming

**Problem:** First user for each quality suffers latency.

**Solution: Predictive pre-encoding**

```python
def predict_needed_variants(video_id):
    """Predict which qualities will be requested"""

    # Get video metadata
    metadata = get_video_metadata(video_id)

    # Always pre-encode these for any video:
    variants = ['720p', '480p']

    # If video is 4K source, add 1080p
    if metadata['source_resolution'] >= '3840x2160':
        variants.append('1080p')

    # If video is predicted popular (trending, new release):
    if metadata['predicted_views'] > 10000:
        variants.extend(['360p', '240p'])  # Mobile viewers

    # If source is HD, no need for low qualities
    if metadata['source_resolution'] < '1280x720':
        variants = ['480p', '360p']

    return variants

# On video upload:
def on_video_upload(video_id):
    # Store master
    store_master(video_id)

    # Trigger background pre-encoding
    variants = predict_needed_variants(video_id)
    for quality in variants:
        enqueue_encoding_job(video_id, quality, priority='low')
```

### Cache Invalidation

**When to invalidate:**
- Video re-uploaded (new version)
- Encoding settings changed
- Manual purge request

```python
def invalidate_video_cache(video_id):
    """Purge all cached variants of a video"""

    # Clear Redis
    pattern = f"*{video_id}*"
    for key in redis.scan_iter(pattern):
        redis.delete(key)

    # Purge CDN cache
    cdn.purge(f"/video/{video_id}/*")

    # Delete from S3 (optional - or mark as stale)
    for quality in ['1080p', '720p', '480p', '360p', '240p']:
        s3.delete_objects(
            Bucket='encoded-videos',
            Delete={
                'Objects': [{'Key': f"{video_id}/{quality}/"}]
            }
        )
```

---

## Scaling Considerations

### Horizontal Scaling

**Request Handlers:**
```
Auto-scale based on:
- Request rate (> 1000 req/s → add instance)
- CPU utilization (> 70% → add instance)
- Response time (> 500ms p95 → add instance)

Configuration:
Min instances: 2
Max instances: 20
Scale-up threshold: 70% CPU
Scale-down threshold: 30% CPU
Cooldown period: 5 minutes
```

**Encoding Workers:**
```
Auto-scale based on:
- Queue depth (> 100 jobs → add worker)
- Worker utilization (> 80% → add worker)
- Job wait time (> 30s → add worker)

Configuration:
Min workers: 5
Max workers: 100
Instance type: c5.4xlarge (16 vCPU, 32GB RAM)
Spot instances: Yes (70% cost savings)
```

### Geographic Distribution

```
┌─────────────────────────────────────────────────────────────┐
│                        Global CDN                           │
│  (Edge caching in 200+ locations)                           │
└───────────┬────────────────┬────────────────┬───────────────┘
            │                │                │
     ┌──────▼──────┐  ┌─────▼──────┐  ┌──────▼──────┐
     │  US-EAST    │  │  EU-WEST   │  │  AP-SOUTH   │
     │  Region     │  │  Region    │  │  Region     │
     │             │  │            │  │             │
     │ - API       │  │ - API      │  │ - API       │
     │ - Encoders  │  │ - Encoders │  │ - Encoders  │
     │ - Redis     │  │ - Redis    │  │ - Redis     │
     └─────────────┘  └────────────┘  └─────────────┘
            │                │                │
            └────────────────┼────────────────┘
                             ↓
                   ┌─────────────────┐
                   │  Global S3      │
                   │  (Cross-region  │
                   │   replication)  │
                   └─────────────────┘
```

**Benefits:**
- Lower latency (geo-proximity)
- Regional failover
- Compliance (data residency)

---

## Performance Optimization

### Encoding Speed Optimizations

**1. Use hardware acceleration:**
```bash
# NVIDIA GPU encoding (5-10× faster)
ffmpeg -hwaccel cuda -i input.mp4 \
  -c:v h264_nvenc -preset fast output.mp4

# Apple VideoToolbox (macOS)
ffmpeg -i input.mp4 \
  -c:v h264_videotoolbox output.mp4
```

**Trade-off:** Hardware encoding produces 20-30% larger files than software encoding at same quality.

**2. Parallel segment encoding:**

```python
def encode_segments_parallel(input_file, segment_duration, num_workers=4):
    """Encode segments in parallel"""

    # Get total duration
    duration = get_duration(input_file)
    num_segments = int(duration / segment_duration)

    # Split into chunks for parallel processing
    chunk_size = num_segments // num_workers

    with ThreadPoolExecutor(max_workers=num_workers) as executor:
        futures = []

        for i in range(num_workers):
            start_segment = i * chunk_size
            end_segment = (i + 1) * chunk_size if i < num_workers - 1 else num_segments

            future = executor.submit(
                encode_segment_range,
                input_file,
                start_segment,
                end_segment,
                segment_duration
            )
            futures.append(future)

        # Wait for all to complete
        segments = []
        for future in futures:
            segments.extend(future.result())

    return segments

# Speedup: 2-3× on multi-core machines
```

**3. Preset optimization:**

```
For JIT encoding, use fastest presets:

ultrafast: ~0.5× realtime (10 min video → 5 min encode)
veryfast:  ~1× realtime   (10 min video → 10 min encode)
fast:      ~2× realtime   (10 min video → 20 min encode)
medium:    ~4× realtime   (10 min video → 40 min encode)

Use 'ultrafast' or 'veryfast' for JIT
Use 'slow' for pre-encoding
```

**4. Segment-level encoding:**

Don't wait for entire video - encode segments as generated:

```python
def streaming_encode(input_url, output_prefix):
    """Encode and upload segments as they're created"""

    ffmpeg_process = start_ffmpeg_streaming(input_url)

    segment_index = 0
    while True:
        # Wait for next segment to be created
        segment_file = wait_for_segment(segment_index)

        if segment_file is None:
            break  # Encoding complete

        # Immediately upload to S3 (don't wait for all segments)
        upload_segment_async(segment_file, f"{output_prefix}/segment_{segment_index:03d}.ts")

        # Cache in Redis
        cache_segment(segment_file)

        segment_index += 1

    # Generate and upload playlist
    generate_playlist(segment_index, output_prefix)
```

### Latency Reduction

**Technique 1: Immediate response for cached content**
```
Target: < 100ms for cache hit
Measure: p95 latency
Optimize: Redis connection pooling, binary protocol
```

**Technique 2: Streaming response for encoding**
```python
async def stream_encoding_progress(job_id):
    """Stream segments as they're encoded"""

    # Return playlist immediately (with dynamic segments)
    playlist_header = generate_dynamic_playlist_header()
    yield playlist_header

    # Stream segment references as they're encoded
    while not job_complete(job_id):
        new_segments = get_newly_encoded_segments(job_id)
        for segment in new_segments:
            yield f"#EXTINF:6.0\nsegment_{segment}.ts\n"
        await asyncio.sleep(1)

    # Finalize playlist
    yield "#EXT-X-ENDLIST\n"
```

**Technique 3: Speculative pre-fetching**
```javascript
// Client-side: Prefetch next segment before needed
function prefetchNextSegment(currentSegment) {
    const nextSegment = currentSegment + 1;
    const url = `/video/${videoId}/${quality}/segment_${nextSegment}.ts`;

    // Fetch in background
    fetch(url, { priority: 'low' }).then(response => {
        cacheSegment(nextSegment, response);
    });
}
```

---

## Cost Analysis

### Cost Breakdown (Example: 1M videos, 10M views/month)

**Storage costs:**
```
Master videos:
- 1M videos × 2 GB average = 2 PB
- S3 Standard: 2,000,000 GB × $0.023/GB = $46,000/month

Encoded variants (with lazy encoding):
- 10% of catalog actively watched = 100k videos
- 100k × 5 qualities × 1 GB = 500 TB
- S3 Standard: 500,000 GB × $0.023/GB = $11,500/month

Total storage: $57,500/month
```

**Compute costs (encoding):**
```
New uploads: 10k videos/day × 5 qualities × 2 min encode × c5.4xlarge
- 10k × 5 × 2 = 100,000 minutes = 1,667 hours
- c5.4xlarge: $0.68/hour
- Daily: 1,667 × $0.68 = $1,133
- Monthly: $34,000

JIT encoding (cache misses): 5% miss rate on 10M views
- 500k encodes/month × 1 min average × $0.68/hour
- 500,000 / 60 × $0.68 = $5,666

Total compute: $39,666/month
```

**Data transfer (egress):**
```
10M views × 500 MB average = 5 PB transfer
CloudFlare/CDN: ~$0.01/GB = $51,200/month
```

**Total monthly cost: ~$148,000**

### Cost Optimization Strategies

**1. Use spot instances for encoders:**
```
Savings: 70% on compute
New compute cost: $39,666 × 0.3 = $11,900/month
Savings: $27,766/month
```

**2. S3 lifecycle policies:**
```
Move cold segments to Glacier after 30 days:
- 80% of encoded videos rarely accessed
- 400 TB → Glacier: $0.004/GB
- Savings: 400,000 × ($0.023 - $0.004) = $7,600/month
```

**3. Aggressive cache eviction:**
```
Only keep 1-day cache (vs 7-day)
Redis memory: 60 GB → 10 GB
EC2 instance: r6g.xlarge → r6g.large
Savings: ~$200/month
```

**4. Regional encoding:**
```
Encode in cheapest AWS region (us-east-1)
Savings: ~15% on compute = $5,950/month
```

**Total optimized cost: ~$106,000/month (28% savings)**

---

## Next Steps

- [[HLS Protocol Deep Dive]] - Streaming format details
- [[FFmpeg Deep Dive]] - Encoding implementation
- [[Monitoring and Observability]] - Production monitoring
- [[Error Handling and Recovery]] - Resilience patterns

---

**Related:** [[Just-In-Time Video Encoding - Deep Dive]] | [[System Design Patterns]]
