# Codec Internals - How Video Compression Works

**Created:** 2026-01-01
**Tags:** #codec-internals #compression #h264 #hevc #algorithms #deep-dive
**Level:** Advanced - Textbook Level

## Table of Contents
1. [The Compression Problem](#the-compression-problem)
2. [Spatial Redundancy vs Temporal Redundancy](#spatial-vs-temporal-redundancy)
3. [Block-Based Hybrid Coding](#block-based-hybrid-coding)
4. [Transform Coding (DCT)](#transform-coding)
5. [Quantization](#quantization)
6. [Motion Estimation & Compensation](#motion-estimation)
7. [Entropy Coding](#entropy-coding)
8. [Rate-Distortion Optimization](#rate-distortion-optimization)

---

## The Compression Problem

### Why Video is Huge

Consider 1 second of 1080p video at 30fps:

```
Frame size: 1920 × 1080 = 2,073,600 pixels
Color format: YUV 4:2:0 (1.5 bytes per pixel average)
Per frame: 2,073,600 × 1.5 = 3,110,400 bytes ≈ 3 MB

Per second: 3 MB × 30 fps = 90 MB/second
Per minute: 90 MB × 60 = 5.4 GB/minute
Per hour: 5.4 GB × 60 = 324 GB/hour
```

**A 2-hour movie would be 648 GB uncompressed!**

A Blu-ray disc holds ~50 GB. We need **13× compression** just to fit, and **100-200× compression** for streaming.

### The Two Types of Redundancy

Video compression exploits two fundamental types of redundancy:

#### 1. Spatial Redundancy (Within a Frame)

Adjacent pixels are usually similar in color/brightness.

**Example:** Blue sky region
```
Pixel values in a row:
[135, 137, 136, 135, 138, 136, 137, 135, ...]

Instead of storing each value:
Store: Base value = 136
Differences: [-1, +1, 0, -1, +2, 0, +1, -1, ...]
```

Even better: Most natural images have smooth regions. We can represent them mathematically using **frequency domain transforms** (DCT).

#### 2. Temporal Redundancy (Between Frames)

Most frames are very similar to the previous frame. At 30fps, only ~3% of pixels change between frames in typical video.

**Example:** Person talking (head-and-shoulders shot)
- Background: 100% identical across frames
- Person's body: 99% identical
- Face/mouth: 10-20% changes
- **Total change: ~3% of frame**

Instead of encoding entire frame, encode only the **differences** (motion vectors + residual).

---

## Block-Based Hybrid Coding

All modern video codecs (H.264, H.265, VP9, AV1) use **block-based hybrid coding**.

### The Fundamental Architecture

```
Input Frame
    ↓
[Divide into blocks] (4×4, 8×8, 16×16, etc.)
    ↓
For each block, choose:
    ├─> INTRA (spatial prediction within frame)
    │       ↓
    │   [Predict from neighboring blocks]
    │       ↓
    │   [Compute residual = original - prediction]
    │       ↓
    │   [Transform (DCT)]
    │       ↓
    │   [Quantize]
    │       ↓
    │   [Entropy code]
    │
    └─> INTER (temporal prediction from previous frames)
            ↓
        [Motion estimation - find matching block in reference frame]
            ↓
        [Compute motion vector]
            ↓
        [Compute residual = original - predicted]
            ↓
        [Transform (DCT)]
            ↓
        [Quantize]
            ↓
        [Entropy code]
            ↓
Bitstream: [Motion vectors] + [Quantized transform coefficients] + [Mode decisions]
```

### Why Blocks?

**Problem:** Processing entire frame at once is computationally infeasible.

**Solution:** Divide frame into small blocks (macroblocks).

**H.264 blocks:**
- 16×16 macroblock (basic unit)
- Can be subdivided: 16×16, 16×8, 8×16, 8×8, 8×4, 4×8, 4×4

**H.265 blocks:**
- Coding Tree Units (CTU): up to 64×64
- Can be recursively subdivided (quad-tree structure)
- More flexible = better compression

### Frame Types

#### I-Frame (Intra Frame)
- **Fully self-contained** - encoded without reference to other frames
- Uses only **spatial prediction** (intra prediction)
- Largest file size (~10-15× larger than P/B frames)
- Required for:
  - Stream start
  - Seeking/random access
  - Recovery from errors
  - Scene changes

#### P-Frame (Predicted Frame)
- **Predicted from previous frames** (forward prediction)
- Uses **motion estimation** from past I or P frames
- Much smaller than I-frames (~3-5× smaller)
- Most frames in a video are P-frames

#### B-Frame (Bi-directional Predicted Frame)
- **Predicted from both past AND future frames**
- Best compression (~5-10× smaller than I-frames)
- Requires frame reordering (encode future frame first)
- Used heavily in stored video (not live streaming)

**Example GOP (Group of Pictures) structure:**
```
Display order: I  B  B  P  B  B  P  B  B  I
Encode order:  I  P  B  B  P  B  B  P  B  I
               ↑     ↖  ↖     ↖  ↖
            Reference  Uses I and P
```

---

## Transform Coding (DCT)

### The Problem with Spatial Domain

Storing pixel values directly is inefficient because:
1. High correlation between adjacent pixels
2. Difficult to separate important vs. unimportant information

### The Solution: Frequency Domain

**Key insight:** Natural images contain mostly **low frequencies** (smooth gradients) and few **high frequencies** (sharp edges).

Transform pixel values into **frequency coefficients**, then throw away high frequencies (which human eyes barely notice).

### Discrete Cosine Transform (DCT)

The DCT converts spatial pixel values into frequency components.

**For an 8×8 block of pixels:**

```
Original 8×8 pixel block (spatial domain):
┌─────────────────────────┐
│ 52 55 61 66 70 61 64 73 │
│ 63 59 55 90 109 85 69 72│
│ 62 59 68 113 144 104 66 73│
│ 63 58 71 122 154 106 70 69│
│ 67 61 68 104 126 88 68 70│
│ 79 65 60 70 77 68 58 75│
│ 85 71 64 59 55 61 65 83│
│ 87 79 69 68 65 76 78 94│
└─────────────────────────┘

After DCT (frequency domain):
┌─────────────────────────────────────┐
│ 415  -30  -61   27   56  -20  -2   0│  ← DC (average)
│  4   -22  -61   10   13  -7   -9   5│  ↓
│ -47   7    77  -25  -29   10   2  -2│  Low freq
│ -49   12   34  -15  -10    6   6   1│  ↓
│  12   -7   -13   -4   -1    2   2   0│  Mid freq
│  -8    3     2    5    1   -1   0   0│  ↓
│  -1    0     0    2    0    0   0   0│  High freq
│   0    0    -1    0    0    0   0   0│  (barely visible)
└─────────────────────────────────────┘
```

**Key observations:**
1. **Top-left (DC coefficient):** 415 = average brightness
2. **Low frequencies (top-left region):** Large values
3. **High frequencies (bottom-right):** Small values, many zeros

### The DCT Formula

For an N×N block, the 2D DCT is:

```
F(u,v) = C(u)C(v)/4 × Σ Σ f(x,y) × cos[(2x+1)uπ/16] × cos[(2y+1)vπ/16]
                      x=0 y=0

Where:
- f(x,y) = pixel value at position (x,y)
- F(u,v) = frequency coefficient at (u,v)
- C(u) = 1/√2 if u=0, else 1
- u,v = frequency indices (0-7 for 8×8)
```

**Inverse DCT (IDCT):** Reverses the process to get pixels back.

### Why DCT Works

**Human visual system properties:**
1. More sensitive to low frequencies (smooth regions)
2. Less sensitive to high frequencies (fine details)
3. Brightness (luma) more important than color (chroma)

By transforming to frequency domain, we can:
1. Identify which coefficients matter (low freq = important)
2. Discard high frequencies with minimal visual impact
3. Compress efficiently (many zeros after quantization)

### Integer Transform (H.264/H.265)

Modern codecs use **integer approximations** of DCT:
- Exact DCT requires floating-point (slow, imprecise)
- Integer DCT uses only integer arithmetic (fast, exact)
- Mathematically different but perceptually identical

**H.264 uses 4×4 integer transform:**
```
More accurate for small details
Less ringing artifacts around edges
Better for high-quality encoding
```

**H.265 supports variable sizes:**
- 4×4, 8×8, 16×16, 32×32 transforms
- Larger blocks = better for smooth regions
- Smaller blocks = better for detailed regions

---

## Quantization

### The Lossy Step

**Quantization is where we actually LOSE information.** Everything before is lossless.

### What is Quantization?

**Divide transform coefficients by quantization parameter (QP), then round.**

```
Original coefficient: 47
Quantization step (QP=16): 47 / 16 = 2.9375
Quantized value: round(2.9375) = 3

During decoding:
Reconstructed: 3 × 16 = 48  (lost precision!)
```

### Example: Quantizing an 8×8 DCT Block

**Original DCT coefficients:**
```
┌─────────────────────────────────────┐
│ 415  -30  -61   27   56  -20  -2   0│
│  4   -22  -61   10   13  -7   -9   5│
│ -47   7    77  -25  -29   10   2  -2│
│ -49   12   34  -15  -10    6   6   1│
│  12   -7   -13   -4   -1    2   2   0│
│  -8    3     2    5    1   -1   0   0│
│  -1    0     0    2    0    0   0   0│
│   0    0    -1    0    0    0   0   0│
└─────────────────────────────────────┘

After quantization (QP=16):
┌─────────────────────────────────────┐
│  26  -2   -4    2    4   -1   0   0│
│   0  -1   -4    1    1    0   0   0│
│  -3   0    5   -2   -2    1   0   0│
│  -3   1    2   -1   -1    0   0   0│
│   1   0   -1    0    0    0   0   0│
│   0   0    0    0    0    0   0   0│
│   0   0    0    0    0    0   0   0│
│   0   0    0    0    0    0   0   0│
└─────────────────────────────────────┘
```

**Result:** Many coefficients become zero (especially high frequencies)!

### Quantization Parameter (QP)

Controls quality vs. file size trade-off.

**H.264 QP range: 0-51**
- **QP = 0:** Lossless (no quantization)
- **QP = 18:** Visually lossless
- **QP = 23:** High quality (default)
- **QP = 28:** Medium quality
- **QP = 35:** Low quality
- **QP = 51:** Lowest quality

**Each +6 QP doubles file size (halves bitrate):**
```
QP=17: ~10 Mbps
QP=23: ~5 Mbps   (default)
QP=29: ~2.5 Mbps
QP=35: ~1.25 Mbps
```

### Quantization Matrix

Not all frequencies are equally important! Use different quantization steps for different coefficients.

**JPEG quantization matrix example:**
```
Low freq → High freq
┌─────────────────────────────────────┐
│  16  11  10  16  24  40  51  61 │  ← Less quantization (preserve)
│  12  12  14  19  26  58  60  55 │
│  14  13  16  24  40  57  69  56 │
│  14  17  22  29  51  87  80  62 │
│  18  22  37  56  68 109 103  77 │
│  24  35  55  64  81 104 113  92 │
│  49  64  78  87 103 121 120 101 │
│  72  92  95  98 112 100 103  99 │  ← More quantization (discard)
└─────────────────────────────────────┘
```

**Human vision:** Sensitive to low frequencies (top-left), insensitive to high frequencies (bottom-right).

### The Quantization Formula

**Forward quantization:**
```
Qcoeff = round(Coeff / Qstep)

Where Qstep = quantization step size (function of QP)
```

**Inverse quantization (decoding):**
```
Reconstructed = Qcoeff × Qstep
```

### Rate-Distortion Trade-off

**Smaller QP:**
- ✅ Higher quality (less distortion)
- ❌ Larger file size (higher bitrate)

**Larger QP:**
- ✅ Smaller file size (lower bitrate)
- ❌ Lower quality (more distortion)

**Encoder's job:** Choose optimal QP for each block to hit target bitrate while maximizing quality.

---

## Motion Estimation & Compensation

### The Core Idea

**Most video frames are 95%+ identical to previous frames.**

Instead of encoding entire frame:
1. **Motion Estimation:** Find where each block moved from
2. **Motion Vector:** Encode direction + distance of movement
3. **Residual:** Encode small differences

### Motion Vector Example

```
Previous Frame (Reference):          Current Frame:
┌─────────────────────┐              ┌─────────────────────┐
│          ┌───┐      │              │               ┌───┐ │
│          │ 😀│      │              │               │ 😀│ │
│          └───┘      │              │               └───┘ │
│                     │              │                     │
└─────────────────────┘              └─────────────────────┘

Face moved right by 5 pixels, down by 2 pixels
Motion vector: (5, 2)

Instead of encoding entire face block:
Encode: MV=(5,2) + small residual for lighting changes
Compression: 100 bytes → 10 bytes (10× compression!)
```

### Block Matching Algorithm

**Exhaustive search (slow but accurate):**

```
For each block in current frame:
    For each candidate position in reference frame:
        Calculate SAD (Sum of Absolute Differences)
    Choose position with minimum SAD
    That's the motion vector!
```

**Sum of Absolute Differences (SAD):**
```
SAD = Σ |current_block(x,y) - reference_block(x+dx, y+dy)|

Where (dx, dy) is the candidate motion vector
```

### Search Pattern Example

Search for 16×16 block within ±16 pixel range:

```
┌─────────────────────────────────┐
│  Search Window (33×33 pixels)   │
│    ┌─────────────────┐          │
│    │                 │          │
│    │  ┌──────────┐   │          │
│    │  │          │   │          │
│    │  │ Current  │   │          │
│    │  │  Block   │   │          │
│    │  │          │   │          │
│    │  └──────────┘   │          │
│    │                 │          │
│    └─────────────────┘          │
│                                 │
└─────────────────────────────────┘

Test 33×33 = 1,089 positions
Compute SAD for each
Choose best match
```

**Computational cost:**
- 16×16 block = 256 pixels
- 1,089 positions × 256 pixels = 279,424 comparisons **per block**
- 1080p frame ≈ 8,100 blocks
- **2.26 billion comparisons per frame!**

### Fast Motion Estimation

**Problem:** Exhaustive search is too slow.

**Solutions:**

#### 1. Three-Step Search
```
Step 1: Test center + 8 points at distance ±4
Step 2: Test around best match at distance ±2
Step 3: Test around best match at distance ±1

Reduces comparisons from 1,089 to 25 (44× faster!)
```

#### 2. Diamond Search
```
Start at center, search diamond pattern
Move to best point, repeat
Refine with small diamond

Adapts to motion direction
```

#### 3. Hierarchical Search
```
Build image pyramid (downsampled versions)
Search at coarse level first
Refine at finer levels

Much faster for large motions
```

### Sub-Pixel Motion Estimation

**Problem:** Optimal match might be between pixels!

**Solution:** Interpolate sub-pixel positions (quarter-pixel, half-pixel precision).

```
Original pixels:     Interpolated (half-pixel):
┌───┬───┬───┐       ┌─┬─┬─┬─┬─┬─┐
│ 50│ 60│ 70│  →    │50│55│60│65│70│75│
└───┴───┴───┘       └─┴─┴─┴─┴─┴─┘
```

**H.264:** Quarter-pixel precision (0.25, 0.5, 0.75 pixels)
**H.265:** Same, with better interpolation filters

**Benefit:** 10-20% better compression (more accurate motion vectors)

### Multi-Reference Frames

Don't just use previous frame - use multiple past frames!

**H.264:** Up to 16 reference frames
**H.265:** Up to 16 reference frames

**Use case:**
```
Frame 1: Person's face (clear)
Frame 2: Hand passes in front (occlusion)
Frame 3: Hand gone, face visible again

Frame 3 can reference Frame 1 (skip occluded Frame 2)
Result: Better compression!
```

### Bi-Directional Prediction (B-Frames)

Use BOTH past and future frames:

```
          B-Frame
           ↙   ↘
    Past Frame  Future Frame

Prediction = weighted average of past + future
```

**Why it works:**
- Scene transitions: Blend between scenes
- Occlusions: Use frame before or after occlusion
- Better compression: 20-30% smaller than P-frames

---

## Entropy Coding

After quantization, we have:
- Motion vectors
- Quantized DCT coefficients (lots of zeros!)
- Mode decisions

**Entropy coding:** Lossless compression to pack this into bits efficiently.

### Why Entropy Coding?

**Quantized coefficients are not random - they have patterns:**

```
DCT coefficient distribution:
Value:     0    ±1   ±2   ±3   ±4   >5
Frequency: 60%  25%  10%  3%   1%   1%

Zeros are super common!
Small values more common than large
```

### Run-Length Encoding (RLE)

Encode sequences of zeros efficiently.

**Example:**
```
Coefficients: [26, -2, 0, 0, 0, 5, -1, 0, 0, 0, 0, 0, 1, 0, 0, ...]

Instead of: 26, -2, 0, 0, 0, 5, -1, 0, 0, 0, 0, 0, 1, 0, 0, ...
Encode as:  (26), (-2), (3 zeros), (5), (-1), (5 zeros), (1), (END)

Or more compactly:
(0, 26), (0, -2), (3, 5), (0, -1), (5, 1), (EOB)
        ↑         ↑
    (run, value) pairs
```

### Zig-Zag Scan Order

**Problem:** DCT coefficients in 2D block

**Solution:** Scan in zig-zag order (groups zeros together)

```
8×8 DCT block scan order:
┌──→──→──┐
│        ↓
↑  ┌──→──┘
│  ↓
↑  ↓  ┌──→
│  ↓  ↓
↑  ↓  ↓  ┌─
│  ↓  ↓  ↓
└──┴──┴──↓

Numbers show order: 0,1,2,3,...,63
Groups low frequencies together (top-left)
Then high frequencies (bottom-right, mostly zeros)
```

### Huffman Coding / Arithmetic Coding

**Assign shorter codes to common values, longer codes to rare values.**

**Example:**
```
Value:  0    1    2    3    4    5
Freq:   60%  25%  10%  3%   1%   1%
Code:   0    10   110  1110 11110 11111

Average bits per symbol:
(60% × 1 bit) + (25% × 2 bits) + (10% × 3 bits) + ...
= 1.56 bits/symbol (vs 3 bits fixed-length)

Compression: 1.56 / 3 = 52% size!
```

**H.264 uses:**
- **CAVLC** (Context-Adaptive Variable Length Coding)
- **CABAC** (Context-Adaptive Binary Arithmetic Coding) - better but slower

**CABAC benefits:**
- 10-15% better compression than CAVLC
- Context-adaptive: Adjusts probabilities based on neighboring blocks
- Arithmetic coding: More efficient than Huffman

---

## Rate-Distortion Optimization

### The Fundamental Trade-off

**For every encoding decision, balance:**
- **Rate (R):** How many bits does this choice cost?
- **Distortion (D):** How much quality do we lose?

**Goal:** Minimize D for given R (or minimize R for given D)

### Lagrangian Optimization

**Encoder chooses mode that minimizes:**

```
J = D + λ × R

Where:
J = Cost
D = Distortion (MSE, SAD, SATD)
R = Rate (bits required)
λ = Lagrange multiplier (depends on QP)

Lower J = better choice
```

### Example: Mode Decision

For a macroblock, encoder tests:

```
Mode 1: Intra 16×16
  D = 245 (distortion)
  R = 80 bits
  J = 245 + (0.5 × 80) = 285

Mode 2: Inter 16×16 (motion vector)
  D = 180
  R = 30 bits
  J = 180 + (0.5 × 30) = 195  ← WINNER!

Mode 3: Inter 8×8 (4 motion vectors)
  D = 150
  R = 100 bits
  J = 150 + (0.5 × 100) = 200

Choose Mode 2: Best rate-distortion trade-off
```

### Distortion Metrics

**MSE (Mean Squared Error):**
```
MSE = (1/N) × Σ (original - reconstructed)²
```

**PSNR (Peak Signal-to-Noise Ratio):**
```
PSNR = 10 × log₁₀(255² / MSE) dB

Typical values:
> 40 dB: Excellent quality
30-40 dB: Good quality
< 30 dB: Poor quality
```

**SSIM (Structural Similarity):**
- Better matches human perception
- Considers structure, not just pixel differences

### Multi-Pass Encoding

**First pass:** Analyze video complexity
**Second pass:** Allocate bits optimally

**Benefits:**
- 10-20% better quality at same bitrate
- Optimal bit allocation across frames
- Avoids wasting bits on easy frames

---

## Putting It All Together

### Complete H.264 Encoding Pipeline

```
Input Frame
    ↓
1. Block Partitioning (16×16, 8×8, 4×4)
    ↓
2. Mode Decision (Intra vs Inter)
    ↓
3. Prediction
    ├─> Intra: Predict from neighboring blocks
    └─> Inter: Motion estimation → motion vectors
    ↓
4. Residual = Original - Prediction
    ↓
5. Transform (4×4 Integer DCT)
    ↓
6. Quantization (QP-based)
    ↓
7. Entropy Coding (CABAC/CAVLC)
    ↓
Bitstream: [Headers] + [Motion Vectors] + [Quantized Coefficients]

Reconstruction Loop (for reference frames):
8. Inverse Quantization
    ↓
9. Inverse Transform
    ↓
10. Add Prediction → Reconstructed Block
    ↓
11. Deblocking Filter (remove block artifacts)
    ↓
Reference Frame Buffer (for future predictions)
```

### Bitrate Breakdown

Typical H.264 stream at 2 Mbps:

```
Motion vectors:        15% (300 kbps)
DCT coefficients:      70% (1400 kbps)
Headers/mode info:     10% (200 kbps)
Other syntax:          5%  (100 kbps)
```

### Why It Works

1. **Temporal redundancy:** Motion vectors (tiny!)
2. **Spatial redundancy:** DCT + quantization
3. **Perceptual optimization:** Throw away what humans can't see
4. **Statistical redundancy:** Entropy coding
5. **Smart decisions:** RDO chooses best encoding modes

**Result:** 100-200× compression with acceptable quality!

---

## Next Steps

- [[Transform Coding Mathematics]] - DCT derivation and theory
- [[Motion Estimation Algorithms]] - Advanced search techniques
- [[H.264 Standard Deep Dive]] - Complete spec analysis
- [[H.265 Improvements]] - What HEVC does better
- [[Perceptual Quality Metrics]] - VMAF, SSIM explained

---

**Related:** [[Just-In-Time Video Encoding - Deep Dive]] | [[Video Fundamentals]] | [[FFmpeg Deep Dive]]
